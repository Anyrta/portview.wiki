PortView follows the *Single Responsibility Principle* so each file stays concise, readable, and easy to maintain or test.

```text
portview/
├── cmd/
│   └── portview/
│       └── main.go          # Thin entry point (~15 lines)
├── internal/
│   ├── cli/
│   │   ├── args.go          # Options struct, reorderArgs(), flag parsing & validation
│   │   └── runner.go        # Workflow orchestration: input -> scan -> Ctrl+C -> output
│   ├── target/
│   │   ├── target.go        # CollectRawTargets(), ExpandTargets(), CIDR, ExcludePorts()
│   │   └── ports.go         # TopPorts & ParsePorts()
│   ├── scanner/
│   │   ├── types.go         # Config, TargetResult, OpenPortResult, probeTask structs
│   │   ├── scanner.go       # Goroutine worker pool & channel coordination (ScanTarget)
│   │   ├── tcp.go           # probeTCP() & grabBanner() (including HTTP/HTTPS TLS)
│   │   ├── udp.go           # probeUDP()
│   │   └── services.go      # commonServices map & guessService()
│   ├── output/
│   │   └── writer.go        # Result exporters for .json, .csv, and .txt
│   └── logger/
│       └── logger.go        # ASCII banner, [INF]/[OPEN]/[DBG]/[WRN]/[ERR] logs, progress bar
├── go.mod
├── README.md
└── LICENSE
```

### Execution Flow
1. **`cmd/portview/main.go`** calls `cli.ParseArgs()` to parse and validate CLI flags, then invokes `cli.Run()`.
2. **`internal/target`** gathers raw targets (CLI args, `-l` file, `stdin`), expands CIDR notation, and parses port lists/ranges.
3. **`internal/scanner`** dispatches `probeTask` items to a goroutine worker pool over `taskCh`, executes `probeTCP` or `probeUDP` with optional banner grabbing, and sends results through `outCh`.
4. **`internal/logger`** prints real-time output safely across goroutines using `sync.Mutex` (or clean `host:port` lines when `--silent` is enabled).
5. **`internal/output`** saves results to disk when `-o` is specified, including graceful saving on `Ctrl+C` (`SIGINT`/`SIGTERM`).
