# loadcap

**A local queue for builds and tests across coding agents and terminals.**

Put `loadcap run --` before a build or test command. Jobs can run together when their CPU and RAM
requests fit. When the machine is busy, the next command waits and tells you why.

[![CI](https://github.com/Ibrahem-al/loadcap/actions/workflows/ci.yml/badge.svg)](https://github.com/Ibrahem-al/loadcap/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

## Install

On macOS, install with Homebrew.

```bash
brew install ibrahem-al/tap/loadcap
```

The examples below use 0.5.0 or newer. Check with `loadcap --version`.
[Other installs and upgrades](#other-installs-and-upgrades) · macOS, Linux and [experimental Windows support](docs/faq.md#does-it-run-on-windows)

## Quickstart

Try the queue in a regular terminal before installing a login service or changing any agent files.

```bash
loadcap start
loadcap doctor
```

On an idle queue, the first job sleeps and the second waits. Look for `the second job runs` and
an `ok` line for the queue. If it’s busy, `loadcap status` shows what’s running.
[What doctor checks](docs/agent-integration.md#check-that-it-works) ·
[Troubleshooting](docs/faq.md#it-does-not-start-or-loadcap-run-says-coordinator-unavailable)

Keep the coordinator running for the examples below. To end the trial, run `loadcap shutdown`.

A cmux shortcut can run a wrapped command. In Goose, loadcap’s [`would_fit`](#an-mcp-server) tool checks capacity without reserving it.
The [Gemini CLI extension](#gemini-cli) can wrap recognized commands automatically. [Set up your agents](#how-agents-use-it).

### Watch a build wait for just enough room

On a Mac with a fresh queue, try this in a project where you already run `npm run build`.
Two placeholders each ask for half the cores, then sleep. The last line runs your real build.
Adjust the 3 GB estimate to match its peak memory use.

```bash
half=$(( $(getconf _NPROCESSORS_ONLN) / 2 ))
loadcap run --strict --cpu "$half" --ram 0.1 --label api -- sleep 6 &
loadcap run --strict --cpu "$half" --ram 0.1 --label ui -- sleep 10 &
sleep 1
loadcap status
loadcap run --strict --cpu 2 --ram 3 --label web -- npm run build
```

Look for `api` and `ui` running together, then `queued` and `waiting for CPU cores` from the build.
Once `api` finishes, `web` can start while `ui` is still running if enough cores and memory are free.
This works across separate terminals too.

![A terminal session: a capped job queues until the first one ends](docs/assets/demo.svg)
<sub>Recorded with `scripts/terminal_demo.sh` on a temporary instance.</sub>

### Size a job and set limits

`--cpu` and `--ram` are estimates. A job can exceed them and the machine can still swap.
[Measurements and limits](docs/benchmark.md). With `--cpu N`, loadcap also asks
[some tools](docs/agent-integration.md#workers-inside-a-command) to use N workers.

Without estimates, `loadcap run -- pytest` uses earlier measurements, then the
[usual size](docs/agent-integration.md#usual-sizes) of a known command, then 2 cores and 2 GB.

| Option | What it does |
|---|---|
| `--strict` | [Requires the queue](docs/agent-integration.md#never-without-the-queue---strict). By default a command can run directly if the coordinator is unavailable. |
| `--max-wait 90` | Gives up after 90 seconds in line and [keeps your place](docs/agent-integration.md#giving-up-after-a-while---max-wait) for 10 minutes. |
| `--max-ram 8` | Ends a command and its children if they use [more than 8 GB together](docs/agent-integration.md#a-hard-memory-limit), even without the coordinator. macOS and Linux only. |

Press Ctrl-C to leave the queue. If you ask for more than the machine or your caps allow, loadcap exits with code 1.
Once the command starts, loadcap forwards Ctrl-C and returns its [exit code](docs/agent-integration.md#how-a-run-can-end).

### Keep it running

`loadcap init` installs a login service (launchd on macOS, systemd on Linux, a startup entry on Windows).
On macOS, sleep handling and fan controls need two helpers. `loadcap init` builds them if the Xcode Command Line Tools are available.
On Linux they use systemd and the kernel's sensors ([what works there](docs/faq.md#does-it-run-on-linux)).
Without a service, `loadcap run` can start the coordinator from a regular terminal.
Start it before using a sandbox or hook.

Find a job ID with `loadcap status`, then use `loadcap pause <job_id>`, `loadcap resume <job_id>`,
`loadcap stop <job_id>` or `loadcap cancel <job_id>`.

![The loadcap dashboard with demo jobs](docs/assets/dashboard.png)
<sub>The dashboard, with five clearly labelled demo jobs (each one a real `loadcap run` wrapping `sleep`)
and a cap of 8 cores, so two run and three wait. Made with `scripts/demo_instance.py`.</sub>

## Other installs and upgrades

Use pipx or uv with Python 3.9 or newer on any supported platform.
If your shell can’t find `loadcap`, run `pipx ensurepath` or `uv tool update-shell` and open a new terminal.
[uv](https://docs.astral.sh/uv/getting-started/installation/) can also fetch Python.

```bash
pipx install git+https://github.com/Ibrahem-al/loadcap
# or: uv tool install git+https://github.com/Ibrahem-al/loadcap
```

<details>
<summary>Install from a clone</summary>

```bash
git clone https://github.com/Ibrahem-al/loadcap && cd loadcap
python3 -m venv .venv && .venv/bin/pip install --upgrade pip
.venv/bin/pip install -e .
source .venv/bin/activate
```

The built dashboard is committed in `loadcap/dashboard`. To change it, run `cd web && npm ci && npm run build`.

</details>

**Upgrade** with `brew update` then `brew upgrade loadcap`, `pipx upgrade loadcap` or `uv tool upgrade loadcap`.
If the tap still has an older version, check the [latest release](https://github.com/Ibrahem-al/loadcap/releases/latest).
Run `loadcap init` again if you installed the service. Otherwise restart with `loadcap shutdown` and `loadcap start`.

### Uninstall

1. Remove Codex, Claude Code and Gemini rules and hooks with `loadcap agents uninstall --all`.
   For Cursor, run `loadcap agents uninstall --cursor .` in each project where you added the rule.
2. Run `loadcap uninstall` to remove the service. Add `--purge` to delete local data too.
3. Use `brew uninstall loadcap`, `pipx uninstall loadcap` or `uv tool uninstall loadcap`.
   For a clone, run `pip uninstall loadcap` in the venv.

## How agents use it

On macOS and Linux, `loadcap init` can offer to [set up your agents](docs/agent-integration.md#what-loadcap-agents-changes).
It names the files first. Enter declines. To choose an agent yourself, run its line below, then open a new session.

```bash
loadcap agents install --codex          # ~/.codex/AGENTS.md
loadcap agents install --claude         # ~/.claude/CLAUDE.md and the skill in ~/.claude/skills/loadcap
loadcap agents install --gemini         # ~/.gemini/GEMINI.md
loadcap agents install --cursor .       # .cursor/rules/loadcap.mdc in this project
```

The installer respects `CODEX_HOME` and `CLAUDE_CONFIG_DIR`, backs up existing files and prints
what changed. The [rules](loadcap/agents/rules.md) cover jobs that use more than 2 cores or 2 GB,
need a GPU or take over a minute. Agents are asked to pass them on to subagents. [Remove the rules](#uninstall).

You can also [wrap a Make target or npm script](docs/agent-integration.md#shell-scripts-makefiles-and-npm-scripts).

### A hook that wraps commands for the agent

On macOS and Linux, the [Codex CLI and Claude Code hook](docs/agent-integration.md#the-hook-wrapping-heavy-commands-automatically)
wraps commands such as `next build`, `cargo test` and `pytest -n 8`. Use `loadcap run` explicitly for commands it skips.

```bash
loadcap agents install --codex --claude --hooks
```

- If the coordinator is down, the hook leaves commands unchanged.
- In [Codex’s default sandbox](docs/agent-integration.md#codex-and-its-sandbox), `loadcap run` can queue
  if the coordinator is already running. Use a regular terminal for `loadcap status` and other controls.
- Review and trust the hook when Codex next starts.
- Time spent in the queue counts toward the agent's own command timeout.

Alternatively, install the hook and skill as a plugin. Choose the line for your agent.

```bash
codex plugin marketplace add Ibrahem-al/loadcap && codex plugin add loadcap@loadcap
claude plugin marketplace add Ibrahem-al/loadcap && claude plugin install loadcap@loadcap
```

### Gemini CLI

On macOS and Linux, the [extension](docs/agent-integration.md#gemini-clis-extension) includes the rules,
hook and MCP server. Install it in a trusted folder, then restart Gemini CLI.

```bash
gemini extensions install https://github.com/Ibrahem-al/loadcap
```

### An MCP server

`loadcap mcp` is a stdio MCP server with tools to read the machine's load, ask whether a job would fit, list,
pause, resume or stop jobs, and set the CPU cap.

```bash
codex mcp add loadcap -- loadcap mcp
claude mcp add --scope user loadcap -- loadcap mcp
```

See the [MCP setup guide](docs/agent-integration.md#mcp-server) and [HTTP API](docs/API.md).

### What agents left running

On macOS and Linux, `loadcap leftovers` lists dev servers, headless browsers, tests, type checkers and MCP servers
that an agent may have left running. It shows [the evidence](docs/architecture.md#leftovers) without changing anything.
`loadcap leftovers --stop` asks first and skips uncertain matches unless you select them by ID. Neither needs the coordinator.

## Features

- **Queue.** Jobs ask for cores, RAM and GPU. The coordinator checks your [caps](docs/configuration.md#settings)
  and allows for 15% RAM headroom by default (between 1.5 and 8 GB). A job that needs that headroom can start
  alone after 30 seconds if no other loadcap job is running. Priority 1 goes before 3.
- **Memory pressure.** The guard can refuse new jobs and stop a low-priority job. On macOS and Linux
  it monitors swap growth too. [How the guard works](docs/architecture.md#the-swapram-guard).
- **Live CPU cap and fan limit.** `loadcap cap 40` keeps loadcap jobs near 40% of the machine. Undo with `loadcap cap off`.
  `loadcap fan quiet` slows jobs and can pause them until the fans quiet down. Undo with `loadcap fan full`.
- **Sleep and wake.** On macOS, and on Linux with systemd, training jobs can checkpoint before the machine sleeps.
  Jobs paused for sleep resume when it wakes.
- **Training client.** `loadcap/client.py` (standard library only) checkpoints by compute time (at most
  15 minutes of work at risk), restores exact state including RNG and data order, and honours pause, stop
  and cancel. Works on the Mac, and on Colab and Kaggle through an optional self-hosted relay.
  [Training client guide](docs/training-client.md)
- **Dashboard.** A React page served by the coordinator, live over Server-Sent Events: running and queued
  jobs, the guard, caps, history and per-job controls.

## How it works and the safety model

```
agent / shell ──loadcap run──▶ coordinator (127.0.0.1:7777, SQLite in ~/.loadcap)
                                  │  leases, queue, guard, throttle, sleep/wake
                                  ▼
                         your command, in its own process group
```

- **Local only.** The coordinator binds `127.0.0.1`. Requests whose `Host` or `Origin` is not local are
  refused, so a web page in your browser cannot drive it (DNS rebinding, cross-site requests).
- **No root.** It runs as you and only signals your own processes.
- **It signals only what it started.** The coordinator's signals go out from two functions only (`_signal_job` and
  `_throttle_signal`, enforced by a test that walks the source). A target must be a process group the
  coordinator launched, or a pid or process group a job reported as its own (`self_pid` / `self_pgid`:
  the training client and `loadcap run` do this), and is bound to its exact start time, so a reused pid
  is never hit. If the coordinator dies while something is frozen, a tiny watchdog process continues it.
  The one exception is yours to ask for: `loadcap leftovers --stop` ends processes loadcap did not start, after a question.
- **What that does and does not protect against.** The API has no authentication: any program running as
  you can call it, and the pid binding is a safety invariant against mistakes (a stale pid, a reused pid,
  a job that ended), not proof of who is calling. A local process that lies in a report can get loadcap to
  signal a process of yours, which it could also signal itself.
- **Relaunching is off by default.** Pressing Resume on a job whose process has exited could have the
  coordinator run the job's `resume_cmd`, a shell command that arrived over the API, outside any sandbox
  your agent runs in. That is off unless you turn it on outside the API (`LOADCAP_ALLOW_RELAUNCH=1` in the
  service's environment, or `"allow_relaunch": true` in `~/.loadcap/config.json`, then restart);
  `PUT /settings` cannot change it. While it is off, Resume of such a job asks the agent session that owns
  it to start it again. If you run agents in a sandbox, also see [SECURITY.md](SECURITY.md).
- **No telemetry, no account, no cloud.** Nothing leaves the machine unless you deploy the optional relay
  ([docs/relay.md](docs/relay.md)) and press Publish.
- **Scope.** Only jobs using `loadcap run`, the HTTP API or the client enter the queue.
  [Background priority on macOS](#faq) can also affect unwrapped agent commands.

Details: [docs/architecture.md](docs/architecture.md). The invariants above are pinned by regression
checks that run against isolated instances in CI; the classes of issue they cover are listed in
[docs/SECURITY_REVIEW.md](docs/SECURITY_REVIEW.md).

## Compared with

Use a loop for a known list of jobs, or a shared lock file to run one at a time. loadcap helps when
jobs arrive independently and you want to check both CPU and RAM before starting them.

- [heavy](https://github.com/mokevnin/heavy) for a fixed number of slots, or
  [Agent Task Queue](https://github.com/block/agent-task-queue) for named queues under a shared limit.
- [loadmaster](https://github.com/ktanaka101/loadmaster) for weighted project tasks that keep
  their place after a `--max-wait` timeout.
- [Robosled](https://github.com/robosled/robosled) for memory estimates without a service, or
  [Menisk](https://github.com/MaximeCornaton/menisk) for separate lanes for small and large jobs.

[Versions and hands-on results](docs/comparison.md) from 26 December 2026 cover interrupted jobs,
wrapper crashes and Codex sandbox behavior on macOS.

## Benchmark

**When the jobs need more memory than the machine has.** In four runs per workload on Linux (4 cores, 16 GB RAM,
3 GB swap, loadcap commit `7269cdf` before 0.2.0), the kernel killed 21 of 88 jobs started all at once.
It killed none of the 88 run through loadcap.

| Median time until every job had succeeded | All at once | Through `loadcap run`, sizes declared |
|---|---|---|
| 4 VS Code type-checks | 219 s (8 of 16 jobs killed) | 120 s (0 killed) |
| 6 Grafana builds | 191 s (5 of 24 killed) | 175 s (0 killed) |
| 6 synthetic jobs, 24 GB together | 62 s (8 of 24 killed) | 71 s (0 killed) |
| 6 synthetic jobs, 16.5 GB together | 47 s (0 killed) | 66 s (0 killed) |

The times include starting the killed jobs again. The real builds finished sooner through loadcap, the synthetic
jobs usually later. With sizes declared, one real build ran at a time, so a plain loop over them should take about as
long: what loadcap adds is that separate agents don't have to arrange that. Without sizes, two type-checks together
came within 0.2 GB of running out, so give `--ram` for anything big.
[Method, every run and limits](docs/benchmark.md).

**On a small Mac** (a cloud M1 with 3 cores and 7 GB) it is slowness, not kills: four Excalidraw builds started at once
were not done after 5 minutes in any of four runs. Through loadcap 0.2.1 they took 2.4 to 3.2 minutes; a plain loop would do
about as well. See the [benchmark results and limits](docs/benchmark.md#on-a-mac), including two memory problems fixed in 0.4.0 (#45, #46).

**When the jobs would have fit anyway**, waiting only costs time. `bench/bench.py` starts N synthetic jobs (each holds some RAM and keeps some cores busy) all at once, then
the same jobs through `loadcap run` against an isolated instance, and records wall time, peak RAM in use,
peak swap growth, the highest 1-minute load average and the most jobs running at once.

Measured on an Apple M5 Pro (18 cores, 64 GB, macOS), Python 3.9, on 2026-12-13, with 6 jobs of
1.5 GB and 2 busy cores each for 20 s, and a loadcap cap of 6 cores
([raw result](bench/results/20261213-012039.json)). The machine was not idle: other work was running in
both runs, which is why system CPU and total RAM in use are high in both.

| | All at once | Through `loadcap run` (cap 6 cores) |
|---|---|---|
| Wall time until all 6 finished | 22.8 s | 42.4 s |
| Most jobs running at once | 6 | 3 |
| Peak RAM growth over the start | 6.68 GB | 3.11 GB |
| Peak / mean system CPU (sampled every 0.5 s) | 93.4 % / 78.4 % | 62.5 % / 50.8 % |
| Highest 1-minute load average | 9.85 | 11.38 |
| Peak swap growth | 0 MB | 0 MB |
| Exit codes | all 0 | all 0 |

What this shows: loadcap trades wall time for headroom. Under the cap, half as many jobs ran at once,
the peak extra memory roughly halved, and the machine kept about a third of its CPU free, at the cost
of the batch taking about twice as long. The 1-minute load average is a slow-moving number that this
20-second test doesn't capture well (it is also affected by the other work on the machine). Neither run
swapped, because the test was deliberately kept far below the machine's RAM.

To reproduce: `python bench/bench.py --jobs 6 --ram-gb 1.5 --cpus 2 --seconds 20 --cap-cores 6`.
The script refuses to start if the jobs would need more than half of the RAM available at that moment.

## FAQ

**Can it slow down commands I didn’t wrap?** On macOS, while a CPU cap or fan limit slows jobs,
loadcap can lower the priority of busy child processes of known coding agents.
[What this affects and how to turn it off](docs/faq.md#does-loadcap-throttle-applications-it-did-not-launch).

**What happens if the coordinator crashes?** Running jobs continue. If the coordinator doesn’t restart,
run `loadcap start`. [Check jobs that finished during the outage](docs/faq.md#what-happens-if-the-coordinator-crashes).

**Where is the dashboard?** `loadcap start` prints its URL. If the default port is taken,
[change the port and data folder together](docs/configuration.md#another-port) in your shell profile so your agents see both.

[FAQ](docs/faq.md) · [Configuration](docs/configuration.md) · [Website and guides](https://ibrahem-al.github.io/loadcap/) ·
[Diagnose a slow Mac](https://ibrahem-al.github.io/loadcap/mac-slow-parallel-coding-agents/) ·
[Limit CPU](https://ibrahem-al.github.io/loadcap/limit-cpu-of-a-build-macos/) ·
[Limit memory](https://ibrahem-al.github.io/loadcap/limit-memory-of-a-process-macos/)

## Roadmap

cgroup v2 limits on Linux, GPU monitoring off macOS,
editor status-bar integrations, the rest of Windows. The list, with the issues that track it:
[docs/ROADMAP.md](docs/ROADMAP.md).

## Contributing

Do you use loadcap? [Tell us what you run through it](https://github.com/Ibrahem-al/loadcap/discussions/103), and
[open an issue](https://github.com/Ibrahem-al/loadcap/issues/new/choose) when something gets in your way.

To change something yourself, start with [your first pull request](CONTRIBUTING.md#your-first-pull-request) and a
[good first issue](https://github.com/Ibrahem-al/loadcap/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
Thanks to [everyone who has](https://github.com/Ibrahem-al/loadcap/graphs/contributors).
There is a [Code of Conduct](CODE_OF_CONDUCT.md), and vulnerabilities go through [SECURITY.md](SECURITY.md).

## License

Apache-2.0. Copyright the loadcap authors.
