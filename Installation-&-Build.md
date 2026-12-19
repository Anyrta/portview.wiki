### Option A: `go install` (Recommended)
Ensure Go (1.22+) is installed and `$(go env GOPATH)/bin` is in your `PATH`.

```bash
go install github.com/Anyrta/portview/cmd/portview@latest
```

To install a specific release (e.g., `v1.0.0`):

```bash
go install github.com/Anyrta/portview/cmd/portview@v1.0.0
```

### Option B: Build from Source

```bash
git clone https://github.com/Anyrta/portview.git
cd portview
go build -o portview ./cmd/portview
```

Run the binary:

```bash
./portview --top-ports 127.0.0.1
```