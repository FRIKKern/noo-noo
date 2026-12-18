# noo-noo — v0.7.0

[![CI](https://github.com/FRIKKern/noo-noo/actions/workflows/ci.yml/badge.svg)](https://github.com/FRIKKern/noo-noo/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/FRIKKern/noo-noo)](https://github.com/FRIKKern/noo-noo/releases)
[![Brew Tap](https://img.shields.io/badge/brew-FRIKKern%2Ftap%2Fnoo--noo-orange)](https://github.com/FRIKKern/homebrew-tap)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Smart cleanup for Mac developers. Universal Mach-O binaries (amd64 + arm64), menubar app + CLI, installable in one line:

```sh
brew install --cask FRIKKern/tap/noo-noo
```

The latest release is [v0.7.0](https://github.com/FRIKKern/noo-noo/releases/tag/v0.7.0).
See [CHANGELOG.md](CHANGELOG.md) for everything that shipped in 0.6 and 0.7
(truth-sized measurement, leak signatures, offload, `status`/`trends`, memory
posture, orphaned app data, finished-worktree sweeper).

> Inspired by [Noo-Noo](https://teletubbies.fandom.com/wiki/Noo-Noo), the Teletubbies vacuum cleaner. `noo-noo` watches your Mac for the sneaky stuff that piles up while you work — abandoned `node_modules`, runaway caches, idle iOS simulators, dead launchd agents — and quietly suggests cleanups when (and only when) the data says you'll get something back. Nothing destructive runs without your explicit approval.

## What's new in 0.5

- **Pressure-triggered scans.** `noo-nood` now watches memory + free-disk
  pressure in real time and fires an out-of-band scan when the machine
  starts to fill up — instead of waiting for the daily 03:00 tick.
- **Opt-in auto-clean.** With your explicit consent, the daemon can delete
  qualifying assets on its own. Default-off, multi-gate safety design,
  audited. See [the section below](#auto-clean-opt-in-default-off).
- **`noo-noo auto-clean`** CLI subcommand: `enable | disable | status | history`.
- **`[pressure]` and `[auto_clean]`** new TOML config sections with safe defaults.

## Pressure-triggered scans (new in 0.5)

`noo-noo` watches memory and free-disk pressure in real time. When sustained-high
pressure is detected (default: 60 s above the threshold), the daemon fires an
out-of-band scan instead of waiting for the daily tick. Configure via
`[pressure]` in `~/.config/noo-noo/config.toml`:

```toml
[pressure]
sample_interval_seconds = 15
debounce_seconds = 60
mem_high_ratio = 0.85
disk_low_gb = 10
```

## Auto-clean (opt-in, default off)

`noo-noo` can delete qualifying assets on its own — but only after you opt
in with a deliberate friction step:

```sh
noo-noo auto-clean enable --i-understand-the-risks
```

By default, auto-clean is **off**. When enabled, it only acts on
suggestions that meet **all** of these gates:

- module is in `auto_clean.modules_allowed` (default `["dev"]` — node_modules etc.)
- repo is >= `auto_clean.min_idle_days` days idle (default 90)
- target size is >= `auto_clean.min_size_mb` MB (default 1024)
- per-tick budget remaining (default cap: 10 GB/tick)
- safety guard at delete-time (path resolves under configured roots; not a symlink out)
- only on the daily tick — pressure-triggered scans never auto-clean

Every auto-clean attempt is logged. View history:

```sh
noo-noo auto-clean history
```

Disable at any time (kill switch, takes effect within 60 s):

```sh
noo-noo auto-clean disable
```

See the 0.5.0 entry in [CHANGELOG.md](CHANGELOG.md) for the full list of
safety gates.

## What's new in 0.4

- **`brew install` works.** GitHub Actions builds and ships universal binaries on every tag push; the [Homebrew tap](https://github.com/FRIKKern/homebrew-tap) at `FRIKKern/homebrew-tap` picks up the new version automatically.
- **`Noo-Noo-vX.Y.Z.dmg`** — drag-install disk image attached to every GitHub Release, ad-hoc signed (right-click → Open on first launch).
- **`CHANGELOG.md`** — per-version history in keep-a-changelog format, used as the release-notes source.
- **`scripts/release.sh --dry-run`** — local smoke test of the release pipeline without pushing anything.

`noo-noo` watches your Mac for the sneaky stuff that piles up while you work — abandoned `node_modules`, runaway caches, idle iOS simulators, dead launchd agents — and quietly suggests cleanups when (and only when) the data says you'll get something back. Nothing destructive runs without your explicit approval.

## Status

**v0.7.0 is the latest release.** The sections below describe the menubar app
and daemon as they first shipped in 0.2 and 0.3; both are still current.

**v0.3 — Menubar app shipped.** `Noo-Noo.app` (Wails v3 + Svelte 5) lives in the macOS menubar with a live open-suggestion badge, a top-3 suggestions submenu, an on-demand "Run Scan Now" trigger, and a Settings window for the daily scan hour, heuristic toggles & thresholds, and notification preferences. The Phase 0.2 daemon is unchanged; the app is a thin frontend over the existing JSON-RPC IPC. See [docs/plans/](docs/plans/) for the roadmap.

What's new in v0.3:

- **`Noo-Noo.app`** — macOS menubar app (LSUIElement, no dock icon).
- **Status badge** showing the open-suggestion count (with singular/plural handling).
- **Suggestions submenu** with the top three open suggestions inline + a "See all…" trailer.
- **Run Scan Now** — on-demand scan via the new `Daemon.TriggerScan` IPC.
- **Settings window** (Svelte 5) for the daily scan hour, heuristic toggles & thresholds, and notifications. Atomic write-then-rename to `~/.config/noo-noo/config.toml`.

What ships in v0.2 (still current):

- `noo-nood` daemon supervised by `launchd` (LaunchAgent, no `sudo`).
- Persistent SQLite store at `~/Library/Application Support/noo-noo/store.db`.
- JSON-RPC over a Unix socket (Daemon.Status, Report.Full, Suggestions.List, Suggestions.Dismiss, Clean.Execute, Daemon.TriggerScan).
- Two heuristic engines: idle repos (low risk) and cache velocity (medium risk).
- macOS notifications via `osascript`, gated by a configurable severity threshold.

## Not shipped yet (as of 0.7.0)

- **Notarization & Apple Developer ID signing.** The `.app` is ad-hoc signed; first launch needs a Right-click > Open to bypass Gatekeeper.
- **Hot-reloadable config.** Today, the daemon picks up `config.toml` changes on next restart.

## Why

If you're a developer on a Mac, you probably have:

- Dozens of `node_modules` folders eating GBs in repos you haven't touched in months
- A `pnpm` / `yarn` / `go-build` cache that grew past 10 GB without you noticing
- iOS simulators from runtimes you've since uninstalled
- LaunchAgents from apps you forgot you had

Existing cleanup tools brute-force this with cron jobs that delete everything, then break your "I just need to run that one project from six months ago" moment. `noo-noo` instead **watches** activity, **scores** what's safe to clean, and **asks** before removing anything.

## How it works

```
┌─────────────────────────────────────┐
│ noo-nood — pure Go daemon (~12 MB)  │
│   • Lightweight daily scan          │
│   • System pressure watcher         │
│   • SQLite state log                │
│   • Sends macOS notifications       │
└────────────────┬────────────────────┘
                 │ Unix socket (JSON-RPC)
        ┌────────┴────────┐
        ▼                 ▼
┌──────────────┐  ┌────────────────────┐
│ noo-noo CLI  │  │ Noo-Noo.app        │
│ (Go binary)  │  │ (Wails v3 menubar  │
│              │  │  + Svelte UI)      │
└──────────────┘  └────────────────────┘
```

The daemon is the brain. It runs as a `launchd` agent, samples system metrics on a long interval (sub-millisecond reads, no measurable impact), and writes time-series data to a small SQLite file in `~/Library/Application Support/noo-noo/`. Once a day it runs a deeper scan (still light — just `du`, mtime, and `git log`). The CLI and menubar app are thin frontends that query the daemon over a Unix socket.

## Safety philosophy

We treat your filesystem as production data. The defaults reflect that:

- **Diagnose by default. Clean on request.** The daemon never deletes without confirmation.
- **Auto-clean is opt-in and clearly framed as risky.** Enabling it requires a multi-step toggle, only applies to assets we have very high confidence are safe (e.g. `node_modules` in repos with no commits in 90+ days), and writes a complete audit log to `~/Library/Logs/noo-noo/`.
- **Reversible where physically possible.** `launchctl disable` is reversible; `rm -rf node_modules` is not, but `pnpm install` regenerates it.
- **Suggestions cite their evidence.** Every suggestion shows the signal that produced it: "5.2 GB. Last commit 127 days ago. Last `package.json` mtime 89 days ago."
- **No telemetry. No phone-home. No silent updates.**
- **Not in the App Store.** Sandboxing would make most of the useful checks impossible, so we ship outside the App Store and rely on notarization for trust.

## Roadmap

| Version | What ships | Status |
|---|---|---|
| **0.1** | CLI MVP; the three cleanup modes (startup, caches, dev artifacts) from the bash prototype | shipped |
| **0.2** | `noo-nood` daemon under launchd; SQLite store; JSON-RPC IPC; idle-repo + cache-velocity heuristics; first "smart suggestion" notification | shipped |
| **0.3** | `Noo-Noo.app` — Wails v3 menubar with status badge, suggestions submenu, Run Scan Now, Settings window | shipped |
| **0.4** | Homebrew tap (`FRIKKern/homebrew-tap`), release pipeline with universal binaries + DMG, CHANGELOG | shipped |
| **0.5** | System-pressure-triggered scans, opt-in auto-clean | shipped |
| **0.6** | Truth-sized (APFS-aware) measurement, leak signatures, offload to external volumes, `status` and `trends` | shipped |
| **0.7** | Memory posture, temp-family leaks, orphaned app data (`apps`), finished-worktree sweeper | shipped |
| — | Notarized release (Apple Developer ID), docs site, hot-reloadable config | planned |

## Install

### Quick install (recommended)

```sh
brew install --cask FRIKKern/tap/noo-noo
open -a Noo-Noo
```

The cask installs `Noo-Noo.app` (in `/Applications`) and links the
`noo-noo` + `noo-nood` CLI binaries into Homebrew's `bin`. Its
postflight hook registers the LaunchAgent so the daemon runs in the
background.

Use `--cask`: the tap ships both a cask and a formula named `noo-noo`,
and a plain `brew install noo-noo` resolves to the **formula**, which
installs the CLI only (see below).

**Gatekeeper note:** noo-noo is currently ad-hoc signed (Apple
Developer ID signing and notarization are not available yet). The first time you launch
`Noo-Noo.app`, macOS will block it. To allow it: right-click
`/Applications/Noo-Noo.app`, choose "Open", and click "Open" in the
confirmation dialog. macOS will remember this choice.

### Headless install (CLI only, e.g. CI Mac mini)

```sh
brew install --formula FRIKKern/tap/noo-noo
brew services start noo-noo
```

### Build from source

```sh
git clone https://github.com/FRIKKern/noo-noo.git
cd noo-noo
make app-package
cp -R build/Noo-Noo.app /Applications/
open /Applications/Noo-Noo.app
```

### Direct download

Pre-built artifacts are attached to every
[GitHub Release](https://github.com/FRIKKern/noo-noo/releases):

- `Noo-Noo-vX.Y.Z.dmg` — drag-install disk image
- `Noo-Noo.app.zip` — bare app bundle
- `noo-noo`, `noo-nood` — universal Mach-O CLI binaries
- `noo-noo-vX.Y.Z-darwin.tar.gz` — both CLIs in a tarball
- `checksums.txt` — SHA-256 manifest, verify with `shasum -c`

## Usage

One-shot CLI (Phase 0.1, unchanged):

```sh
noo-noo report           # full diagnosis
noo-noo dev list         # scan ~/Documents/GitHub for build artifacts
noo-noo caches clean     # wipe known cache directories
noo-noo startup disable  # disable known launchd auto-start bloat
```

Daemon-driven workflow (new in v0.2):

```sh
noo-noo daemon status         # is noo-nood running? for how long?
noo-noo daemon start          # launchctl bootstrap (one-shot)
noo-noo daemon stop           # launchctl bootout

noo-noo suggestions list      # what has the daemon flagged?
noo-noo suggestions dismiss 17  # mark suggestion #17 as handled
```

All destructive commands prompt for confirmation; pass `-y` to skip. `--dry-run` shows what would happen.

## Develop

```sh
git clone https://github.com/FRIKKern/noo-noo.git
cd noo-noo
go test ./...

# Menubar app dev loop (v0.3+):
make app-dev      # vite dev server + go run ./cmd/noo-noo-app
make app-package  # full bundle + ad-hoc sign for local installs
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for project values and code style.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security issues: see [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).

## Maintainer notes

### Homebrew tap

The tap lives in a separate repo,
[`FRIKKern/homebrew-tap`](https://github.com/FRIKKern/homebrew-tap), and
ships both `Casks/noo-noo.rb` (app + CLI) and `Formula/noo-noo.rb` (CLI
only). It is already set up; no bootstrap is needed.

Every `git push origin v*.*.*` from this repo triggers `release.yml`,
which builds the artifacts, creates a GitHub Release, renders the Brew
templates, and pushes them to `FRIKKern/homebrew-tap` using the
`TAP_TOKEN` repository secret (a fine-grained token with Contents
read/write on the tap repo only).
