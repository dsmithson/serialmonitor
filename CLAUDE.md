# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Go web service that monitors multiple serial ports (e.g. USB serial adapters on a Raspberry Pi / k8s node) and streams their output to a browser UI over WebSockets. Logs also go to stdout as structured JSON (slog) for Loki scraping. Single static binary with the web UI embedded.

## Build and test

**This project is Linux-only** — `internal/server/ports_linux.go` is the sole implementation of `listAvailablePorts` (build tag `//go:build linux`), so `go build ./...` fails on Windows/macOS with `undefined: listAvailablePorts`. This environment is Linux (WSL2), so native builds work; from a non-Linux host, cross-compile with `GOOS=linux CGO_ENABLED=0 go build ./...`.

- `make build` — `CGO_ENABLED=0 go build -ldflags="-s -w" -o serialmonitor ./cmd/serialmonitor`
- `make run` — build and run with `--config config.yaml`
- `make test` / `go test ./...` — run tests (none exist yet); single package: `go test ./internal/broadcast/`
- `make helm-lint` (or `helm lint helm/serialmonitor`) — lint the chart
- `make docker-build` — multi-arch buildx image (needs `IMAGE`/`TAG` set; default `IMAGE` is a placeholder)

CGO must stay disabled — the serial library (`go.bug.st/serial`) is pure Go, and the multi-arch Docker build relies on it (QEMU-only cross-builds, no C toolchain).

## CI / Release

- PRs to `main` run `.github/workflows/ci.yml`: `go build`, `go test`, amd64-only Docker build (no push).
- Pushing a `vX.Y.Z` tag runs `release.yml`: linux amd64+arm64 binaries, multi-arch Docker image pushed to `dsmithson/serialmonitor`, GitHub release with auto-generated notes.

## Architecture

Data flows: serial device → `internal/serial` → `internal/broadcast` hub → WebSocket clients.

- **`cmd/serialmonitor/main.go`** — wires everything together. `config.Manager` is created first (hub buffer size comes from config), then `broadcast.Hub`, then `serial.Manager`, then the HTTP server. SIGHUP reloads config; SIGINT/SIGTERM shut down gracefully.

- **`internal/config`** — `Manager` owns `config.yaml` (load/save/reload under a mutex) and fires an `onChange` callback after every mutation. The web UI edits config through the REST API, which writes back to the YAML file — config is bidirectional, not read-only. `UpsertPort`/`DeletePort` hold the mutex across the full read-modify-write to prevent concurrent saves clobbering each other. Ports without a `color` get one auto-assigned from a fixed palette.

- **`internal/serial`** — `Manager.Sync(cfg)` is the reconciliation entry point: it diffs desired (enabled ports in config) against running goroutines, stopping removed ports and restarting ones whose settings changed (`configChanged`). Each `Port.run` loops forever, reconnecting every 5s on error. A port produces two output streams: line-buffered messages published to the hub (and logged to stdout), and raw bytes fanned out to `TermConn` subscribers for the xterm.js terminal.

- **`internal/broadcast`** — fan-out hub with a ring-buffer history (`buffer_size` config, default 300 lines) replayed to new subscribers via `SubscribeWithHistory`. Slow subscribers get messages dropped (non-blocking send), never block the publisher.

- **`internal/server`** — chi router. WebSocket endpoints: `/ws/stream` (JSON line messages, all ports) and `/ws/port/{name}` (raw binary terminal tunnel, bidirectional). REST API under `/api/` manages port configs (list, upsert, delete, enable/disable, `send`, plus whole-config get/save) and `/api/ports/available` (calls `listAvailablePorts`); every config mutation calls `serial.Sync` afterward. Note the routing split: mutation routes that take a **device path** use a chi wildcard (`/api/ports/*`, handler re-adds the leading `/` chi strips, since paths contain slashes), while `enable`/`disable`/`send` are keyed by **name** (`/api/ports/{name}/...`).

- **`web/`** — static UI (vanilla JS + xterm.js) embedded via `go:embed`, served at `/`. No build step.

Key invariant: ports are keyed by **device path** in config and `serial.Manager.active`, but addressed by **name** in the API/WebSocket routes and hub messages.

## Deployment

- `helm/serialmonitor` — chart for k8s. Serial devices are node-bound, so values pin the pod via `nodeName`/`nodeSelector` and mount host device paths (or all of `/dev` with `hostDev: true` + `privileged: true`). Config persists on a PVC so UI edits survive restarts.
- `config.remote.yaml` is a real-world example config (4 USB ports); `docs/loki-alloy-example.yaml` shows scraping the stdout JSON logs into Loki.
