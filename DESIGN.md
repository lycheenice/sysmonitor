# sysmonitor v0.1 Design

## 1. Architecture Overview

`sysmonitor` v0.1 is a single-process Python CLI that periodically collects metrics from Linux kernel/user-space interfaces and emits snapshots in text or JSON.

High-level flow:

1. CLI parses runtime config (modules, interval, output mode).
2. Collector loop executes enabled monitor modules.
3. Each module returns a typed metric payload + status metadata.
4. Aggregator assembles one snapshot with common timestamp.
5. Renderer prints snapshot (`text` or `json`).
6. Loop repeats until interrupted (or exits immediately with `--once`).

### Core design goals

- Low overhead for 1-second polling on production hosts
- Graceful degradation when some subsystems are unavailable
- Stable output schema for automation
- Clean module boundaries for future service/Web UI reuse

### Suggested repository layout

```text
sysmonitor/
  pyproject.toml
  README.md
  DESIGN.md
  sysmonitor/
    __init__.py
    cli.py
    config.py
    collector.py
    models.py
    renderers/
      text_renderer.py
      json_renderer.py
    monitors/
      cpu_monitor.py
      mem_monitor.py
      rdma_monitor.py
      qpi_monitor.py
      net_monitor.py
    utils/
      procfs.py
      sysfs.py
      perf.py
      time.py
```

## 2. Module Design

All monitors expose a common interface.

```python
class Monitor:
    name: str
    def collect(self, now_ns: int, interval_sec: float) -> dict: ...
    def capabilities(self) -> dict: ...
```

Each module should be independently enable/disable-able and must never crash the full process on data-source errors.

### 2.1 `cpu_monitor`

Purpose:

- Compute CPU utilization percentages and load averages.

Primary data sources:

- `/proc/stat` (jiffies by mode, per-CPU and aggregate)
- `/proc/loadavg`

Method:

- Read previous and current jiffy totals.
- Derive deltas for total, idle, user, system, iowait, irq, softirq, steal.
- Compute percentages over interval.

Notes:

- First sample may be marked `warmup=true` if a delta baseline is required.

### 2.2 `mem_monitor`

Purpose:

- Provide memory and swap capacity/usage.

Primary data sources:

- `/proc/meminfo`

Method:

- Parse key fields: `MemTotal`, `MemFree`, `MemAvailable`, `Buffers`, `Cached`, `SwapTotal`, `SwapFree`.
- Compute used memory conservatively:
  - `used = MemTotal - MemAvailable`
- Compute swap used:
  - `swap_used = SwapTotal - SwapFree`

### 2.3 `rdma_monitor`

Purpose:

- Capture RDMA traffic and error counters for IB/RoCE devices.

Primary data sources:

- `/sys/class/infiniband/<dev>/ports/<port>/counters/*`
- Optional: `/sys/class/infiniband/<dev>/ports/<port>/hw_counters/*`

Method:

- Enumerate devices/ports.
- Read counters if present (e.g., `port_xmit_data`, `port_rcv_data`, `symbol_error`, `link_error_recovery`).
- Convert vendor-specific units where needed (document conversion logic in code).
- Keep raw values and derived per-second rates (if prior sample exists).

Failure behavior:

- If no RDMA devices exist, return `status="unavailable"` not exception.

### 2.4 `qpi_monitor`

Purpose:

- Expose socket interconnect activity (Intel QPI/UPI style links).

Primary data sources:

- `perf_event_open` via `perf stat`/library wrappers for uncore events
- `/sys/devices/uncore_*` event descriptors (platform dependent)
- Optional topology data from `/sys/devices/system/node/`

Method:

- Detect whether uncore events for interconnect traffic are present.
- Configure event set by CPU model mapping.
- Read counter deltas over interval and estimate bandwidth/utilization.

Constraints:

- Highly platform-specific event names/units.
- May require elevated privilege or adjusted `kernel.perf_event_paranoid`.

Failure behavior:

- If unsupported/permission denied, return `status="unsupported"` with reason.

### 2.5 `net_monitor`

Purpose:

- Monitor per-interface network throughput and reliability counters.

Primary data sources:

- `/proc/net/dev`
- Optional enrichment: `/sys/class/net/<iface>/speed`, `/sys/class/net/<iface>/operstate`

Method:

- Parse cumulative RX/TX counters (bytes, packets, errors, drops).
- Compute per-second rates from deltas.
- Filter interfaces via `--net-ifaces` when provided.
- Skip loopback by default unless explicitly requested.

## 3. Data Collection Methods

## 3.1 `/proc` reads

Used for CPU/memory/network baseline metrics.

Advantages:

- Minimal overhead
- Stable Linux interface
- No extra dependencies

Operational details:

- Open/read files in one pass per module cycle.
- Use robust parsers tolerant to field-order changes.

## 3.2 `sysfs` reads

Used primarily for RDMA and optional NIC metadata.

Advantages:

- Device-scoped counters and capabilities
- Direct visibility into kernel-exported telemetry

Operational details:

- Directory existence checks before scans
- Best-effort reads (missing files are common across drivers)

## 3.3 Perf/uncore counters

Used for QPI/UPI where available.

Advantages:

- Access to interconnect counters not exposed in `/proc`

Tradeoffs:

- Platform-specific event names
- Permission and kernel config complexity
- Potentially higher overhead than simple file reads

Implementation strategy for v0.1:

- Keep QPI module optional and explicitly marked experimental.
- Isolate perf logic in `utils/perf.py` with strict timeout/error handling.

## 4. CLI Design

v0.1 should use **`argparse`** to keep dependencies minimal.

Command shape:

```bash
sysmonitor [options]
```

Core arguments:

- `--interval FLOAT` (default `1.0`)
- `--once`
- `--format {text,json}`
- `--modules cpu,mem,rdma,qpi,net`
- `--net-ifaces CSV`
- `--rdma-devices CSV`
- `--qpi-sockets CSV`
- `--verbose`
- `--no-color`

CLI behavior:

- Validate module names and mutually compatible options.
- Print startup capability summary when `--verbose` is enabled.
- Exit code `0` for successful run (even with partial module unavailability).
- Exit non-zero only for invalid arguments or fatal runtime errors.

## 5. Output Formats

## 5.1 Text output

Design:

- Human-readable snapshot blocks per interval.
- Compact single-line summaries per module.
- Optional color accents for warning/error states.

Text contract:

- Always include ISO-8601 UTC timestamp.
- Include module status indicators for unavailable data.

Example status markers:

- `OK`
- `UNAVAILABLE`
- `UNSUPPORTED`
- `PERMISSION_DENIED`

## 5.2 JSON output

Design:

- JSON object per sample (JSON Lines for stream mode).
- Stable top-level keys: `timestamp`, `interval_sec`, `modules` or explicit module keys.
- Numeric fields are machine-readable units (bytes, bps, percent).

Schema guidance:

- Keep field names explicit (`rx_bytes_per_sec` over `rx`).
- Preserve raw counters where possible for downstream recalculation.
- Include per-module `status` and optional `error` string.

## 6. Performance Considerations

- Use a monotonic clock for interval calculations.
- Reuse parser objects and avoid repeated regex compilation in hot path.
- Avoid shelling out each cycle unless required (especially for perf).
- Bound QPI/perf collection time with strict timeout to prevent loop stalls.
- Keep memory footprint small by defaulting to stateless streaming.
- For high-frequency polling (<1s), disable expensive modules unless needed.

Expected overhead target (guideline for v0.1):

- CPU overhead under 1-2% on typical server host at 1s interval with `cpu,mem,net`.

## 7. Reliability and Error Handling

- Each monitor returns structured errors; collector aggregates without global crash.
- Distinguish `unsupported` vs `transient_error` vs `permission_denied`.
- Log warnings to stderr only in verbose mode; keep stdout reserved for metrics output.
- Handle `SIGINT`/`SIGTERM` for clean shutdown.

## 8. Testing Strategy (v0.1)

- Parser unit tests for `/proc/stat`, `/proc/meminfo`, `/proc/net/dev` fixtures.
- Sysfs fixture tests for RDMA counter discovery.
- QPI capability detection tests with mocked `/sys/devices/uncore_*`.
- CLI tests for argument validation and output mode behavior.
- Golden-output tests for text and JSON renderers.

## 9. Extension Points for Future Web UI

Design decisions in v0.1 should enable an easy transition to service mode.

Planned extension points:

- Keep collectors independent from CLI renderer.
- Define `Snapshot` model that can be serialized both to stdout and HTTP JSON.
- Add optional in-memory ring buffer for recent samples.
- Introduce a `Publisher` abstraction:
  - `StdoutPublisher` (v0.1)
  - `HttpPublisher` / `WebSocketPublisher` (future)
- Keep module API stable so Web UI and CLI share the same backend collectors.

Future web stack direction (post-v0.1):

- FastAPI service exposing `/api/v1/snapshots` and `/api/v1/capabilities`
- Lightweight frontend (React/Vue/Svelte) polling or streaming metrics
- Multi-host support via agent + central dashboard architecture

## 10. v0.1 Non-Goals

- No persistent TSDB integration (Prometheus/Influx) yet
- No eBPF-based deep tracing in v0.1
- No alerting engine
- No RBAC/auth system (CLI-only release)
