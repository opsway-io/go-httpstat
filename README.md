# go-httpstat

A zero-dependency Go library for tracing and measuring per-phase HTTP request latency (`DNSLookup`, `TCPConnection`, `TLSHandshake`, `ServerProcessing`, `ContentTransfer`, and `Total`) using `net/http/httptrace`.

Forked from [`tcnksm/go-httpstat`](https://github.com/tcnksm/go-httpstat) for use in [`opsway-io/backend`](https://github.com/opsway-io/backend) (`internal/probes/http/service.go`), where per-phase HTTP timings are stored in ClickHouse and fed into [`opsway-io/forecaster`](https://github.com/opsway-io/forecaster).

## Differences from Upstream

- Module path updated to `github.com/opsway-io/go-httpstat` (`go 1.18`).
- Zero external dependencies (pure Go standard library).
- Exports `Result` duration fields directly (`DNSLookup`, `TCPConnection`, `TLSHandshake`, `ServerProcessing`, `ContentTransfer`, `NameLookup`, `Connect`, `Pretransfer`, `StartTransfer`, `Total`) alongside helper methods `GetContentTransfer(t)` and `GetTotal(t)`.

## Installation

```bash
go get github.com/opsway-io/go-httpstat
```

## Usage

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"time"

	"github.com/opsway-io/go-httpstat"
)

func main() {
	req, err := http.NewRequest(http.MethodGet, "https://opsway.eu", nil)
	if err != nil {
		panic(err)
	}

	var result httpstat.Result
	ctx := httpstat.WithHTTPStat(req.Context(), &result)
	req = req.WithContext(ctx)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()

	_, _ = io.Copy(io.Discard, resp.Body)
	result.End(time.Now())

	fmt.Printf("DNS: %v, TCP: %v, TLS: %v, Server: %v, Transfer: %v, Total: %v\n",
		result.DNSLookup,
		result.TCPConnection,
		result.TLSHandshake,
		result.ServerProcessing,
		result.ContentTransfer,
		result.Total,
	)
}
```

## Testing

```bash
go test -v ./...
```
