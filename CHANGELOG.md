# Changelog

Every release of the Genymotion skill. The version follows [Semantic Versioning](https://semver.org/): a major version raises a requirement or changes a behaviour that callers rely on. It is the `metadata.version` of `SKILL.md` and the git tag of the release.

## Compatibility

| Skill | Genymotion Desktop | gmsaas |
|-------|--------------------|--------|
| 2.0.0 | 3.12 or later | 1.16.1 or later |
| 1.0.0 | before 3.12 | before 1.16.1 |

With Genymotion Desktop 3.11 or earlier, install the skill from the `1.0.0` tag. The skill needs gmsaas 1.16.1 rather than 1.16.0 for its fixes: the ADB Tunnel daemon no longer leaks memory with each ADB Tunnel command nor retries with invalid credentials, and the macOS wheel declares macOS 12 as its minimum.

## 2.0.0

### Breaking changes

- Genymotion Desktop 3.12 or later is required. The skill reads `gmtool version` and stops on an older version, without running any other `gmtool` or `genyshell` command.
- The `gmtool` commands follow the 3.12 command line: the device is a positional argument (no more `-n`), `config set <key> <value>` replaces `config --<key>`, booleans are `true` / `false`, `auth login` signs in and `storage clear` replaces `config clearcache`.
- `gmsaas doctor` must exit 0 before any SaaS start, also in interactive use: without the Android SDK path, `gmsaas` could start an instance that it then cannot stop.
- A SaaS start that fails or times out is followed by a stop of the instance it may have created, instead of leaving it running.

### Added — agents and Genymotion SaaS

- Opt-in: in a project whose `CLAUDE.md` or `AGENTS.md` has the `## Android devices` block, or that has a `.genymotion.json` at its root, the skill handles every task that needs an Android device (run the tests, verify a fix). Explicit requests and mentions of Genymotion trigger as before. The README gives the block for Claude Code, Codex and Gemini in Android Studio.
- Unattended use (`references/configuration.md`): settings come from the request, the `GENYMOTION_*` environment variables, then `.genymotion.json` — platform, SaaS recipe (a UUID or a name of the `recipes` map), Desktop device, maximum run duration, instance cap, instance prefix and first ADB port. Non-interactive mode (`CI=true`, `GENYMOTION_NONINTERACTIVE=1`, or no way to ask) never asks: it stops with a message that names the missing setting. A human in a client without a question tool is still asked, in plain text.
- Several SaaS devices in parallel (`references/parallel-reference.md`), with `scripts/fanout.sh` or raw `gmsaas` commands:
  - `fanout.sh start | status | stop` prints one JSON object (`run_id`, `adb`, `instances` with `name`, `uuid`, `serial`, `status`) and documented exit codes; it needs Bash 4.4 and `jq`;
  - each run is recorded in `.genymotion/runs/`, and `stop --run <run-id>` works after a killed `start`; `stop --all-mine` covers only the configured prefix;
  - `start` stops every instance it started when it is interrupted, crashes or loses its output;
  - an instance counts as stopped only when `gmsaas instances list` no longer shows it and `gmsaas instances get` reports it not found or deleted;
  - every `gmsaas` call has a time limit; ADB ports start at 15555;
  - callers use the `adb` that `start` returns, the one of the Android SDK configured in `gmsaas`.
- Handoff to Android Studio and Google's Android agent tooling: a connected Genymotion device is a standard ADB device, and shows in Android Studio's device list (Desktop devices once running, SaaS instances once `adbconnect` has run). Devices are still created and stopped by the skill.
- Codex install notes in the README.
- gmsaas 1.16: `gmsaas admin usage` for the usage report of the organization, `--cpu-count` and `--ram-size` for `hwprofiles create`, `instances adbdisconnect`, the `form_factors` of OS images, `--version` and `--completion`. The skill always gives the instance UUID to `adbconnect` and `adbdisconnect`, which act on every instance without one. gmsaas 1.16.1 needs Python 3.10 or later, and macOS 12 or later on a Mac.
- Tests: offline tests of `fanout.sh` against fake `gmsaas` and `adb` (`tests/fanout/`), a GitHub Actions workflow that runs them with ShellCheck, and `docs/INVARIANTS.md`, the facts several files rely on.

### Added — Genymotion Desktop 3.12

- `references/genyshell-reference.md`: simulate battery, GPS, network, calls, SMS, rotation, sensors, disk I/O and IDs with `genyshell`, in JSON, with its exit codes, on a Desktop device or on a SaaS instance through an ADB port forward.
- The skill triggers on genyshell and on device simulation requests.
- Desktop prerequisites: `gmtool doctor --auth --hypervisor --adb` before the first command, the licence check only for the commands that need a licence, sign-in with `gmtool auth login` without the password on the command line.
- The destructive `gmtool` commands (`admin delete`, `factoryreset`, `stopall`, `storage clear`, `config reset`, `auth logout`) run only on an explicit request of the user, never in non-interactive mode, except to delete a device the agent created in the same task.
- `gmtool` in JSON (`--format json`) for every command, its exit codes 0 to 20, and the rules for agents: name the device, retry only on network, timeout and download errors.
- `admin start --no-wait` and `admin wait` to start several Desktop devices at once.
- `gmtool storage` to free disk space.
- QEMU is the only hypervisor the skill uses: on a Desktop that still runs VirtualBox, it recommends switching to QEMU, and it no longer documents the VirtualBox-only options.

### Changed

- Desktop starts and stops are verified from the JSON of `gmtool admin list`.
- Instances are started under a unique name, checked against `gmsaas instances list`.

### Fixed

- `--max-run-duration` is in minutes: the examples passed `3600`, a 60-hour cap. Every SaaS start now passes `--max-run-duration`, `60` by default, never `0` (no limit), the web-player workflow included.
- Polling treats `CREATING`, `STARTING`, `OFFLINE`, `BOOTING` and `UNKNOWN` as still starting, instead of failing anything but `BOOTING`.
- `references/gmsaas-reference.md` no longer tells an agent to run `gmsaas auth token <token>` on an authentication error.

## 1.0.0 — 2026-03-17

First release: Genymotion SaaS with `gmsaas` and Genymotion Desktop with `gmtool`, the device web player template, and the CI/CD pointers.
