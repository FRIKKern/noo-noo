# Contributing to noo-noo

Thanks for your interest. The project is still pre-1.0 (latest release: v0.7.0), so internals can change between minor versions.

Issues with ideas and bug reports are welcome. For anything larger than a small fix, please open an issue first so we can agree on the approach before you write a PR.

## Project values

- **No bloat.** Every dependency is profiled and justified.
- **Safety first.** Anything destructive is opt-in, reversible where possible, and audit-logged.
- **No telemetry. Ever.**
- **macOS-only by design.** We use Mac-specific APIs heavily.

## Code style

- Go: standard `gofmt` + `go vet`, plus `golangci-lint`. CI runs all three.
- Commit messages: [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:` …) so changelogs can be generated.
- Branch naming: `feat/<topic>`, `fix/<topic>`.

## Development setup

```sh
go test ./...
```

The menubar app (Wails v3 + Svelte 5, shipped in v0.3) lives in `cmd/noo-noo-app/`:

```sh
make app-dev      # vite dev server + go run ./cmd/noo-noo-app
make app-package  # full bundle + ad-hoc sign for local installs
```
