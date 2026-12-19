## Usage & CLI Flags

PortView includes `reorderArgs` logic, so you can place **flags before or after positional target arguments**.

```bash
portview [options] <targets...>
portview <targets...> [options]
```

### CLI Options Reference

| Flag | Alias | Default | Description |
| :--- | :--- | :--- | :--- |
| `-l` | `--list` | `""` | Read target list from a file (one target per line) |
| `-p` | `--ports` | `1-65535` | Port list or range (`all`, `top`, `22,80,443,8000-8080`) |
| `--top-ports` | — | `false` | Shortcut to scan the most common ports (`TopPorts`) |
| `--exclude-ports` | — | `""` | Comma-separated ports or ranges to skip (e.g., `9100,515`) |
| `-u` | `--udp` | `false` | Scan **UDP** ports only (default is TCP only) |
| `--both` | — | `false` | Scan both **TCP and UDP** ports simultaneously |
| `-t` | `--threads` | `150` | Maximum concurrent worker goroutines (`1–1000`) |
| `--timeout` | — | `0.5` | Connection/read timeout in seconds |
| `--banner-timeout` | — | `1.5` | Banner read timeout in seconds |
| `--retries` | — | `0` | Number of retries per port on timeout/error |
| `--delay` | — | `0.0` | Delay in seconds before each probe (rate limiting) |
| `--no-banner` | — | `false` | Disable banner grabbing for faster scanning |
| `-o` | `--output` | `""` | Save results to a file (`.json`, `.csv`, or `.txt`) |
| `-v` | `--verbose` | `false` | Show closed/filtered ports during scanning |
| `--silent` | — | `false` | Only print open `host:port` results (clean for piping) |

---

## Usage Examples

### Basic & Port Range Scanning

```bash
# Scan all TCP ports (1-65535)
portview 192.168.1.10

# Scan top ports across a CIDR subnet with 200 workers
portview 192.168.1.0/24 --top-ports -t 200

# Override ports per target
portview server1.local:22,80 server2.local:443,8000-8010

# Exclude specific ports
portview 192.168.1.10 -p 1-1000 --exclude-ports 515,9100
```

### UDP & Combined TCP+UDP Scanning

```bash
# Scan UDP ports only
portview 192.168.1.10 -u -p 53,123,161

# Scan both TCP and UDP, then export results to JSON
portview 192.168.1.10 --both -p 53,80,443,123 -o results.json
```

### Pipeline Integration & File Export

```bash
# Read targets from a file in silent mode
portview -l targets.txt --silent

# Pipe targets from stdin and forward open host:port results to another tool
cat targets.txt | portview --top-ports --silent | httpx
```

Output format is automatically detected from the file extension passed to `-o`:
- **`.json`** — Structured JSON array containing `target`, `ip`, `elapsed`, and open ports with `protocol`, `service`, and `banner`.
- **`.csv`** — Comma-separated table with columns `target,ip,port,protocol,service,banner`.
- **`.txt`** (or other extensions) — Plain `target:port` lines, one open port per line.