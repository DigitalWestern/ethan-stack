---
name: fleet
description: Use when the user mentions their fleet or fleet of machines, asks how forge, m6-fedora, and the MacBook relate, or wants to offload CPU work, delegate tasks, share previews, or move files across machines.
disable-model-invocation: false
---

# Fleet

Map of the three-machine coding fleet (`forge`, `m6-fedora`, and `ethan-air`) and how to route work, compute, previews, and files across them.

Discover live addresses, online status, and IDs from the environment (`t3_environment_links`, `tailscale status`, `~/.ssh/config`) instead of assuming cached values.

## Machines

| Machine | Hardware | Compute and storage | OS and arch | Role |
| --- | --- | --- | --- | --- |
| `forge` | Minisforum MS-A2 | AMD Ryzen 9 9955HX (16 cores / 32 threads), 30 GiB RAM (+ 8 GiB zram), 1 TB NVMe with thin-provisioned VDO `/home` | Fedora Linux, `x86_64` | Primary always-on compute server and T3 Code host. Default target for heavy builds, large test suites, Rust compilation, Docker/Podman, and long-running agents. |
| `m6-fedora` | GMKtec M6 Ultra | AMD Ryzen 5 7640HS (6 cores / 12 threads, Radeon 760M iGPU + NPU), 25 GiB RAM (+ 8 GiB zram), 512 GB NVMe with thin-provisioned VDO `/home` | Fedora Linux, `x86_64` | Secondary always-on T3 Code host, Syncthing hub, and scheduled-job box. Good overflow Linux target when `forge` is busy or for parallel jobs across both Linux hosts. |
| `ethan-air` (SSH alias `mac`) | MacBook Air (`Mac17,4`) | Apple M5 (10 cores, 4 Super + 6 Efficiency), 16 GB unified memory, 512 GB SSD (usually tight on free space) | macOS, `arm64` | Daily driver and browser preview machine. Runs T3 Code Desktop (with a local T3 server for Mac-local repos). Sleeps when closed. No Docker or Podman. |

Other tailnet nodes (iPhone, iPad Pro, and `muse`) are clients or peers, not compute hosts.

## How the machines connect

### T3 Code (preferred for agent work)

All three machines run a T3 Code server on port `3773` (`systemd --user` service `t3code.service` with linger on `forge` and `m6-fedora`, and T3 Code Desktop on `ethan-air`). They are linked as full-access T3 environments.

- Call `t3_environment_links` first to get each reachable machine's live `environmentId`. If a machine is missing or expired, call `t3_environment_link` with a short hint.
- Delegate an independent task to another machine's CPUs and workspace with `delegate_task` (`target.environmentId`).
- Move the current thread with uncommitted edits to another machine with `t3_thread_handoff` (`environmentId` and `continuationPrompt`).
- Read remote projects or threads by passing `environmentId` to `t3_project_list`, `t3_thread_list`, or `t3_thread_read`.
- Each server also maintains a T3 Connect Cloudflare tunnel (`t3 connect status --base-dir ~/.t3`) as backup remote access when Tailscale is unavailable.

### Tailscale and previews

All machines share one private Tailscale tailnet with direct peer-to-peer routing on the local network.

- Check live peers, online status, and MagicDNS domain with `tailscale status` (on macOS, `/Applications/Tailscale.app/Contents/MacOS/Tailscale status`).
- Each machine exposes its T3 server over tailnet-only HTTPS (`:443` -> `127.0.0.1:3773`) via Tailscale Serve. Inspect active routes with `tailscale serve status`.
- Previews are viewed on `ethan-air`. Serve web previews on the Linux host through Tailscale Serve and return one clickable `https://<host>.<tailnet>:<port>` link.

### SSH (full mesh)

Passwordless key-based SSH works in all six directions between `forge`, `m6-fedora`, and `ethan-air` (aliased as `mac` from Linux). Check `~/.ssh/config` for the exact alias and remote username before running commands.

### Rex (persistent terminal sessions)

Rex runs as a personal server on all three machines (`rex.service` listening on tailnet port `7297` on `forge` and `m6-fedora`, and Rex Server on `ethan-air`). Use `rex` for long-lived terminal sessions, file copy (`rex cp`), and port forwarding (`rex forward`).

### Syncthing (hub-and-spoke config sync)

Syncthing syncs `~/.agent-config/` (including global `AGENTS.md`, symlinked to `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`).

- Topology is hub-and-spoke through `m6-fedora` (`forge <-> m6-fedora <-> ethan-air`). `forge` and `ethan-air` do not sync directly.
- Edit `~/.agent-config/AGENTS.md` directly and keep the symlinks intact.
- Syncthing is for agent config only, never for git repos.

## File layout and toolchains

- Code lives in `~/code/<project>/<repo>` on every machine. Linux clones carry a machine suffix (`-forge` on `forge`, `-m6` on `m6-fedora`). Mac clones have no suffix.
- Adjacent notes and reference files go in the project wrapper folder (`~/code/<project>/`) next to the repo, never inside it. Throwaway scratch goes in `~/.cache`.
- Code is synced through Git (push/pull branches or pass `git diff --binary` patches), not file sync. Use `rsync` for scratch datasets or build inputs.
- Shared across all three machines: `bun`, `uv`, `node`, `python3`, `rustc`/`cargo`, `tmux`, `gh`, and agent CLIs (`claude`, `codex`, `opencode`, `muse`, `agy`).
- Linux-only (`forge` and `m6-fedora`): `docker`, `podman`, `sccache`, and `~/.local/bin/cc-mold` (fast `mold` linker for Rust dev builds, automatically bypassed for `--release` and gate builds).
- macOS-only (`ethan-air`): Apple Silicon `arm64` builds, Xcode/macOS SDKs, `go`, and the user's live desktop browser.

## Using compute across machines

Pick the target by workload, then verify live headroom before launching heavy jobs (`ssh <host> 'nproc; uptime; free -h; df -h /home'`, or `df -h /System/Volumes/Data` on `mac`).

| Workload | Best target | Why |
| --- | --- | --- |
| Heavy CPU, Rust builds, large test suites, batch jobs | `forge` | 32 threads, 30 GiB RAM, largest NVMe, always on. |
| Overflow Linux compute, parallel second worker, background timers/services | `m6-fedora` | 12 threads, 25 GiB RAM, always on, keeps `forge` clear or doubles throughput alongside it. |
| Docker or Podman containers | `forge` or `m6-fedora` | Container runtimes are installed only on Linux. |
| macOS builds, Apple Silicon tests, local browser checks | `ethan-air` | Only `arm64` macOS host and live desktop. |

### Four ways to offload work

1. **T3 Code remote delegation (default for agent tasks).** Call `t3_environment_links`, then `delegate_task` with `target.environmentId`. Fan out independent jobs across `forge` and `m6-fedora` in parallel (44 combined `x86_64` threads). Give remote reviewers a pushed commit or full `git diff --binary` patch if edits are local.
2. **T3 Code thread handoff (moving active work).** Call `t3_thread_handoff` to move the current thread and its uncommitted edits from `ethan-air` or `m6-fedora` onto `forge` (or the reverse).
3. **Direct SSH command offload (one-shot builds, scripts, benchmarks).** Sync the working tree via a git branch or `rsync -az --exclude .git --exclude target --exclude node_modules`, execute over `ssh forge '...'` or `ssh m6-fedora '...'`, and fetch outputs back with `rsync`.
4. **Unattended or long-running jobs.** Run on `forge` or `m6-fedora` inside `tmux`, `rex`, or `systemd-run --user` so work survives SSH disconnects and Mac sleep.

## Gotchas and guardrails

- **Architecture boundaries.** `forge` and `m6-fedora` are both Fedora `x86_64`, so Linux binaries and virtualenvs are compatible between them. `ethan-air` is macOS `arm64`. Never copy compiled binaries between macOS and Linux. Only transfer source, architecture-independent outputs, data, or explicitly cross-compiled artifacts.
- **VDO thin-provisioned disks on Linux.** On `forge` and `m6-fedora`, `df -h /home` reports logical capacity, not physical usage. `vdo-guard.timer` trims old worktree build directories automatically when physical usage climbs. Clean scratch files and merged worktrees promptly, and check `~/.cache/vdo-guard.log` if disk space looks tight.
- **Mac sleep and disk space.** `ethan-air` sleeps when closed and has tight free SSD space. Keep unattended runs, large caches, and heavy build trees on `forge` or `m6-fedora`.
- **T3 service ownership on Linux.** `t3code.service` owns port `3773`. Ask before restarting `t3code.service` while agent threads are active, and read `~/.t3/TRIAGE-NOTES.md` before troubleshooting T3 Code.
- **Secrets stay local.** Never read `~/.t3/userdata/secrets`, and never paste Tailscale tokens, SSH keys, or T3 pairing codes into chat, commits, or PRs.
