# Core Package

Shared Go helpers for services: structured logging, HTTP middleware, error types, response helpers, and context utilities.

## Install

```bash
go get gitlab.com/runvel/core
```

## Usage

```go
import (
	"net/http"

	"gitlab.com/runvel/core"
)

func main() {
	logger := core.NewLogger(core.LogConfig{
		Level:       core.LevelInfo,
		ServiceName: "control-plane-api",
		Environment: "production",
		Pretty:      false,
	})

	mux := http.NewServeMux()
	mux.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		core.OK(w, r, map[string]string{"status": "ok"})
	})

	handler := core.RecoveryMiddleware(logger)(
		core.ContextMiddleware()(
			core.LoggingMiddleware(logger)(mux),
		),
	)

	_ = http.ListenAndServe(":8080", handler)
}
```

## Errors

```go
if err := doSomething(); err != nil {
	core.RespondError(w, r, core.InternalServerError("internal error").WithError(err))
	return
}
```

## Context Helpers

```go
ctx := core.WithRequestID(r.Context(), "req_123")
logger.WithContext(ctx).Info("request started")
```
