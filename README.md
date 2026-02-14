# sysmonitor

`sysmonitor` is a Python-based Linux CLI tool for live system performance monitoring.
Version `v0.1` focuses on terminal-first visibility into:

- CPU usage
- Memory usage
- RDMA device/port counters
- QPI/UPI interconnect activity
- Network throughput and packet rates

It is intended for operators, SREs, and developers who need lightweight diagnostics on bare metal or Linux VMs.

## Features (v0.1)

- **CPU monitoring**
  - Total and per-core utilization
  - User/system/idle/iowait breakdown
  - Load average
- **Memory monitoring**
  - Total/used/free memory
  - Buffers/cache/available
  - Swap usage
- **RDMA monitoring**
  - Per-device, per-port counter reads from InfiniBand/RoCE sysfs
  - Traffic and error counters (when exposed by hardware/driver)
- **QPI/UPI monitoring**
  - Inter-socket link metrics from uncore/perf counters where available
  - Graceful fallback when unsupported on current CPU/platform
- **Network monitoring**
  - Per-interface RX/TX bytes, packets, errors, drops
  - Rates computed over polling interval
- **CLI output modes**
  - Human-readable text tables
  - JSON for automation and pipelines

## Installation

### Requirements

- Linux kernel with `/proc` and `/sys` available
- Python `3.10+`
- Optional for richer counters:
  - `perf` userspace tools
  - permissions for uncore/perf events (often `root` or tuned `perf_event_paranoid`)

### Option 1: pip (recommended)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -e .
```

### Option 2: make helpers

```bash
make venv
make install
```

Typical `Makefile` targets for this project:

- `make venv` - create local virtualenv
- `make install` - editable install with development deps
- `make run` - run CLI with default sample flags
- `make test` - run unit tests

## Usage

### Basic usage

```bash
sysmonitor --interval 1 --modules cpu,mem,net
```

### One-shot sample (no continuous loop)

```bash
sysmonitor --once --modules cpu,mem,rdma,qpi,net
```

### JSON output for automation

```bash
sysmonitor --interval 2 --format json --modules cpu,net
```

### Watch specific interfaces and RDMA devices

```bash
sysmonitor --modules net,rdma --net-ifaces eth0,bond0 --rdma-devices mlx5_0,mlx5_1
```

### Disable unsupported modules explicitly

```bash
sysmonitor --modules cpu,mem,net
```

## CLI Flags (v0.1)

- `--interval <seconds>`: poll interval, default `1.0`
- `--once`: capture one sample then exit
- `--format <text|json>`: output format, default `text`
- `--modules <csv>`: choose modules from `cpu,mem,rdma,qpi,net`
- `--net-ifaces <csv>`: optional include list for network interfaces
- `--rdma-devices <csv>`: optional include list for RDMA devices
- `--qpi-sockets <csv>`: optional socket IDs for QPI/UPI reads
- `--no-color`: disable ANSI colors in text mode
- `--verbose`: print collection warnings (e.g., permission/unsupported)

## Output Format

### Text mode (`--format text`)

`sysmonitor` prints timestamped snapshots with one section per module.

Example:

```text
2026-02-14T16:20:01Z interval=1.0s
CPU: total=37.2% user=18.1% sys=12.4% iowait=1.3% load1=2.14 load5=1.77 load15=1.31
MEM: used=12.8GiB total=31.2GiB avail=16.9GiB swap_used=0.2GiB
RDMA[mlx5_0/1]: tx_bytes=11928312 rx_bytes=10122884 symbol_err=0
QPI[socket0->socket1]: bandwidth=21.4GB/s util=54%
NET[eth0]: rx=128.4MB/s tx=44.9MB/s rx_drop=0 tx_drop=0
```

### JSON mode (`--format json`)

Each sample is a JSON object written to stdout (JSON Lines style in streaming mode).

```json
{"timestamp":"2026-02-14T16:20:01Z","interval_sec":1.0,"cpu":{"total_pct":37.2,"user_pct":18.1,"system_pct":12.4,"iowait_pct":1.3,"load_avg":{"1m":2.14,"5m":1.77,"15m":1.31}},"memory":{"used_bytes":13743895347,"total_bytes":33500744908,"available_bytes":18146236825,"swap_used_bytes":214748364},"rdma":{"devices":[{"name":"mlx5_0","ports":[{"port":1,"tx_bytes":11928312,"rx_bytes":10122884,"symbol_err":0}]}]},"qpi":{"links":[{"src_socket":0,"dst_socket":1,"bandwidth_gbps":21.4,"util_pct":54}]},"net":{"ifaces":[{"name":"eth0","rx_bps":128400000,"tx_bps":44900000,"rx_drop":0,"tx_drop":0}]}}
```

## v0.1 Scope and Limitations

- Linux only (no macOS/Windows support in v0.1)
- CLI only; no web dashboard yet
- QPI/UPI visibility depends heavily on CPU model, kernel support, and permissions
- RDMA metrics depend on driver/hardware-exposed sysfs counters
- No historical storage backend; only live stream / one-shot snapshots
- No anomaly detection or alerting in v0.1

## Roadmap

### v0.2

- Better platform detection and capability probing
- Optional CSV output and improved filtering
- Unit normalization and richer error diagnostics

### v0.3

- Local persistence for short-term history (ring buffer / sqlite)
- Threshold-based warnings in CLI mode

### v1.0 (Web UI milestone)

- HTTP service mode exposing metrics API
- Web dashboard with live charts for CPU/MEM/RDMA/QPI/NET
- Multi-host view and basic authentication

## Contributing

1. Fork repository and create a feature branch.
2. Keep changes scoped and add tests for parsing/collector behavior.
3. Run formatting/lint/tests before opening a PR.
4. Submit PR with clear rationale, sample output, and any platform assumptions.

Suggested development checks:

```bash
make fmt
make lint
make test
```

## License

Proposed: MIT License for permissive internal and commercial use.

If you prefer Apache-2.0 or GPL-family licensing, set it before v1.0 to avoid downstream friction.
