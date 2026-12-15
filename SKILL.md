---
name: genymotion
description: >-
  Manages Android virtual devices on Genymotion SaaS/Cloud (gmsaas) or Genymotion
  Desktop (gmtool). Use when the user asks to launch, start, stop, list or create
  Android virtual devices or emulators, install APKs, connect ADB, run several
  Genymotion devices in parallel, simulate battery, GPS location, network, calls,
  SMS, rotation or sensors on a Genymotion device, embed a device in a web page,
  run CI/CD tests, report Genymotion SaaS usage, or mentions Genymotion, gmsaas, gmtool or
  genyshell. Also use when a task only needs an Android device
  or emulator to run, test, debug or verify a change AND the project has opted in
  to Genymotion: its CLAUDE.md or AGENTS.md says to use Genymotion for Android
  devices, or a .genymotion.json file exists at the repository root. Do NOT use
  for generic Android development questions (how to use ADB, test frameworks,
  which emulator is best), or for tasks that only need a device in projects that
  have not opted in.
compatibility: Requires gmsaas 1.16.1 or later (pip install gmsaas) and an Android SDK
  for Cloud workflows, or Genymotion Desktop 3.12 or later with gmtool for local workflows.
  genyshell, bundled with Genymotion Desktop, simulates device conditions on both.
allowed-tools: "Bash AskUserQuestion Read Glob"
metadata:
  author: Genymotion
  version: 2.0.0
  category: developer-tools
  tags: [android, genymotion, emulator, mobile-testing, adb, cloud, saas, desktop, genyshell]
  documentation: https://docs.genymotion.com
  support: https://github.com/Genymobile/genymotion-skills/issues
license: MIT
---

# Genymotion Unified Skill

This skill is the main entry point for all Genymotion virtual device management tasks.
It handles both **Genymotion SaaS** (via `gmsaas`) and **Genymotion Desktop** (via `gmtool`). On both, `genyshell` simulates battery, GPS, network, phone and sensors on a running device.

**Opt-in.** Explicit requests to manage a virtual device, and any mention of Genymotion, always use this skill. A task that only needs a device as a means (run the tests, verify a fix…) uses it when the project has opted in:

- its `CLAUDE.md` or `AGENTS.md` carries the `## Android devices` block of the README, or
- a `.genymotion.json` file exists at the repository root (seen only once you look at the repository root).

---

## Configuration and Non-interactive Mode

Settings (platform, recipe, Desktop device, maximum run duration, instance cap…) come from the task, the `GENYMOTION_*` environment variables or `.genymotion.json`, in the order given in `references/configuration.md`. Read that file when you need a setting. An invalid value is a configuration error, handled as that file says.

Read the environment only with the explicit-name command of `references/configuration.md`; never `env`, `printenv` or a `GENYMOTION` wildcard on its own: the API token must never be printed.

**Non-interactive mode** applies when `CI=true`, when `GENYMOTION_NONINTERACTIVE=1`, or when the agent has no way to ask: no question tool and no human reading the conversation (background agent, sub-agent, scheduled run). In that mode:

- Never ask a question. Every `AskUserQuestion` block and every question in this file and in the reference files is for interactive mode only. Use the configured value, or stop and print the configuration message of `references/configuration.md`.
- While polling, report only state changes and the final result.
- Still verify every start and stop, and still stop every SaaS instance at the end.

In interactive mode with nothing configured, ask the questions below as written. A human chatting with a client that has no question tool (Codex, Gemini, Copilot, Cursor…) is still interactive: ask the same questions as plain text in your reply, and wait for the answer.

---

## Step 1 — Determine the Target Platform

Resolve the platform in this order (details in `references/configuration.md`):

1. **Explicit request.** Keywords that imply Cloud: "cloud", "SaaS", "remote", "gmsaas", "Genymotion Cloud". Keywords that imply Local: "local", "desktop", "gmtool", "on my machine".
2. **Environment**: `GENYMOTION_PLATFORM` (`saas` or `desktop`).
3. **Project file**: `platform` in `.genymotion.json` at the repository root.
4. **Implied platform**: if only a recipe is configured, use SaaS; if only a Desktop device is configured, use Desktop.
5. **Interactive mode**: ask.
6. **Non-interactive mode**: stop and print the configuration message for `GENYMOTION_PLATFORM`.

Interactive question:

```
AskUserQuestion:
  "Which platform do you want to use?"
  Options:
    - "Genymotion SaaS / Cloud (gmsaas) — remote device in the cloud"
    - "Genymotion Desktop / Local (gmtool) — local device on this machine"
```

---

## Step 2 — Check Prerequisites

In non-interactive mode, never ask during this step. When a prerequisite is missing, stop with a message that says what to install or set, as shown below.

### For Genymotion SaaS (gmsaas)

**Step 2a — Locate gmsaas**

Detect the OS first, then check if `gmsaas` is available in PATH:

- **Linux / macOS**: `which gmsaas`
- **Windows (PowerShell)**: `where.exe gmsaas`

- **If found in PATH**: use `gmsaas` directly for all subsequent commands.
- **If NOT found in PATH**: do NOT search directories yourself.
  - **Non-interactive mode**: stop with *"gmsaas was not found in PATH. Install it (`pip install gmsaas`, see `references/setup-gmsaas.md`) or add the directory that contains it to PATH."*
  - **Interactive mode**: ask the user:

> "gmsaas was not found in PATH. Do you have a Python virtualenv where gmsaas is installed?"
> - Yes — I will provide the path to the venv
> - No — I need to install gmsaas

  - If the user provides a venv path, use the appropriate binary:
    - Linux / macOS: `<venv_path>/bin/gmsaas`
    - Windows: `<venv_path>\Scripts\gmsaas`
  - If gmsaas is not installed, follow `references/setup-gmsaas.md`

- **Before `gmsaas instances start` and `gmsaas instances stop`**, set `GMSAAS_USER_AGENT_EXTRA_DATA=genymotion/skills-<version>` in the environment of that command. `<version>` is `metadata.version` in the front matter of this file (for example `genymotion/skills-1.1.0`). On Linux / macOS, write it in front of the command: `GMSAAS_USER_AGENT_EXTRA_DATA=genymotion/skills-1.1.0 gmsaas instances start ...`. In PowerShell, set `$env:GMSAAS_USER_AGENT_EXTRA_DATA` first. Other `gmsaas` commands do not need it. `scripts/fanout.sh` sets it itself on every call.

**Step 2b — Check authentication and the Android SDK path**

Once `gmsaas` is located, run `gmsaas doctor`. **It must exit 0 before any `gmsaas instances start`.** `instances start` needs only the token, but `get`, `list`, `adbconnect` and `stop` also need the Android SDK path: without it you could start a billed instance that you cannot stop.

If `gmsaas doctor` fails, identify the issue from its output.

- **Not authenticated**, non-interactive mode: stop with *"gmsaas is not authenticated. Set `GENYMOTION_API_TOKEN` in the environment (as a CI secret in a pipeline). See `references/setup-gmsaas.md`."*
- **Android SDK path not set**, non-interactive mode: stop with *"Android SDK path not set: run `gmsaas config set android-sdk-path <path>`, see `references/setup-gmsaas.md`."*
- **Interactive mode**: guide the user through setup.

> **SECURITY — Never run `gmsaas auth token <token>` via the Bash tool.**
> The token would be exposed in the shell history. Instead, display the command for the user to run themselves in their own terminal:
> ```bash
> # Linux / macOS:
> export GENYMOTION_API_TOKEN="your_token"
>
> # Windows (PowerShell):
> $env:GENYMOTION_API_TOKEN = "your_token"
> ```

---

### For Genymotion Desktop (gmtool)

**Step 2a — Locate gmtool and check its version**

Run: `gmtool version`

**If gmtool is NOT found**, follow `references/setup-gmtool.md`. In non-interactive mode, stop with *"gmtool was not found in PATH. Install Genymotion Desktop and add its directory to PATH (see `references/setup-gmtool.md`)."*

**The skill needs Genymotion Desktop 3.12 or later.** Read the version from the `Version  : X.Y.Z` line, or from the `version` key when the output is a JSON document (the user may have set the `output-format` key to `json`). If it is older than 3.12, do not run any other `gmtool` or `genyshell` command: their syntax differs. Stop in both modes with *"Genymotion Desktop X.Y.Z is installed; this version of the Genymotion skill needs 3.12 or later. Update Genymotion Desktop from https://www.genymotion.com/product-desktop/, or install version 1.0.0 of the skill (see CHANGELOG.md)."*

**Step 2b — Check the account, the hypervisor and ADB**

Run `gmtool --format json doctor --auth --hypervisor --adb`. Exit 0: go on. Exit 20 (`DOCTOR_FAILED`): the output is the error document, without `checks`; read `error.details`, plain text with one line per check, to see which one failed.

The `license` check is left out on purpose: without a licence it always fails, although `admin list`, `admin start`, `admin stop` and `admin wait` work. When the task needs a licensed command (creating a device, a `device` command, most `genyshell` commands), also run `gmtool --format json doctor --license`.

- **Not signed in**: the user signs in from their own terminal, where `gmtool` prompts for the password without echo:
  ```bash
  gmtool auth login <email>
  ```
  > **SECURITY — never pass the account password as an argument of `gmtool auth login` via the Bash tool, and never ask for it in the chat.** It would show in the process list and the shell history.

  In non-interactive mode, stop with *"No Genymotion account is signed in on this machine: run `gmtool auth login <email>` once in a terminal (see `references/setup-gmtool.md`)."*
- **No licence** (`doctor --license` fails): `gmtool license info`, then `gmtool license register <key>`, run by the user. In non-interactive mode, stop and report that the licence must be registered; never ask for a key. `admin list`, `admin start`, `admin stop` and `admin wait` work without a licence; creating devices, `device` commands and most `genyshell` commands need one.
- **Hypervisor or ADB check failed**: report the line of the check in `error.details` and point to `references/gmtool-reference.md` (exit codes).
- **Hypervisor is `virtualbox`** (the `message` of the `hypervisor` check when `doctor` exits 0, its line in `error.details` otherwise): VirtualBox is going away. Recommend `gmtool config set hypervisor qemu`, which the user must accept, since VirtualBox devices are not listed under QEMU (see "Hypervisor" in `references/gmtool-reference.md`). Never switch to VirtualBox, nor use options that only apply to it.

---

## Step 3 — Execute the Requested Action

Once the platform is confirmed and prerequisites are met, read the appropriate reference file and follow its instructions:

- **For Genymotion SaaS (gmsaas)** → Read `references/gmsaas-reference.md`
- **For Genymotion Desktop (gmtool)** → Read `references/gmtool-reference.md`
- **To simulate battery, GPS, network, calls, SMS, rotation or sensors on a running device, Desktop or SaaS (genyshell)** → Read `references/genyshell-reference.md`
- **For several devices at once** → Read `references/parallel-reference.md`
- **For settings and unattended use** → Read `references/configuration.md`

> **Destructive `gmtool` commands run only on an explicit request of the user, and never in non-interactive mode**: `admin delete`, `admin factoryreset`, `admin stopall`, `storage clear`, `config reset` and `auth logout`. `gmtool` asks for no confirmation. The one exception is a device you created yourself in the current task, such as a clone for a parallel run: you may delete it at the end of the task.

The reference files are located in the `references/` directory:
- `references/gmsaas-reference.md`
- `references/gmtool-reference.md`
- `references/genyshell-reference.md`
- `references/parallel-reference.md`
- `references/configuration.md`

### Using gmtool

- Pass `--format json` to every `gmtool` command and read the exit code; the JSON document is on stdout, errors included.
- Give the device by name, UUID or ADB serial, as a positional argument **before** the other arguments: `gmtool device install "<device>" app.apk`. The `-n` option no longer exists.
- `gmtool admin start` returns once Android has booted, `gmtool admin stop` once the device is off; both exit 0 when there was nothing to do. To start several devices, use `--no-wait`, then `gmtool admin wait <device>`.
- Retry only on exit codes 15 (`NETWORK_ERROR`), 16 (`TIMEOUT`) and 19 (`DOWNLOAD_ERROR`).

### Choosing the device

1. **Explicit request**: a recipe or device named in the task.
2. **Configuration**: the SaaS recipe (`GENYMOTION_SAAS_RECIPE` / `saasRecipe`, a UUID or a name from `recipes`) or the Desktop device (`GENYMOTION_DESKTOP_DEVICE` / `desktopDevice`).
3. **Interactive mode**: list (`gmsaas recipes list` or `gmtool admin list`) and ask the user to pick.
4. **Non-interactive mode**: stop with the configuration message.

When the task names a device kind that is not in `recipes`, do not guess (see `references/configuration.md`).

### Starting a SaaS instance

- **Always pass `--max-run-duration`**, in minutes, set to `GENYMOTION_MAX_RUN_DURATION` / `maxRunDuration` (default `60`). Never pass `0`: for `gmsaas` it means "no limit".
- `gmsaas instances start` waits until the instance is up, for up to 5 minutes. Give the command a timeout of at least 6 minutes.
- Give the instance a name that no listed instance has: a readable part and a unique suffix, such as `pixel-8-<unique-suffix>` (a UTC timestamp and a few random characters), or `<prefix>-<run-id>-1` (see `references/parallel-reference.md`). Check `gmsaas instances list` first.
- **If it exits non-zero, or the tool call times out, an instance may exist anyway.** Run `gmsaas instances list`, find the instance by the exact name you gave, stop it and verify the stop (see "Verify Start / Stop Operations"), then report the failure.
  - If more than one instance has that name, stop only the one created after your start (`created_at` in `gmsaas --format compactjson instances list`). In interactive mode, ask the user when in doubt.
  - Never stop an instance that you cannot tie to your own start.
- `gmsaas instances stop` can block for up to about 3 minutes: give it a timeout of at least 3 minutes. The stop verification decides the outcome either way.

---

## Multiple Devices

Read `references/parallel-reference.md` before starting more than one device.

- **SaaS, with shell access**: use `fanout.sh`, in the `scripts/` directory next to this `SKILL.md`. Run it from the project root and call it by its path; never `cd` into the skill directory.
- `start` can run for a long time: give it a timeout of at least 10 minutes plus 2 minutes per instance (20 minutes for 5), or run it in the background. Give `stop` at least 5 minutes, and 10 minutes when a `start` of the same run may still be running. `start` writes its run id on standard error before it starts any instance: if `start` ends without printing its JSON, run `fanout.sh stop --run <run-id>` at once with that id. Use `stop` without a flag only when no other run is active in this directory.
- Keep the `run_id` from the JSON that `start` prints, and read the `status` of each instance: only `ONLINE` instances are usable.
- **Always finish with `fanout.sh stop --run <run_id>`**, also when the tests fail.
- **SaaS, without shell scripts**: follow the raw `gmsaas` steps of the reference.
- **Desktop**: host resources limit you to 2–3 devices; use SaaS for more.

```bash
FANOUT=.claude/skills/genymotion/scripts/fanout.sh   # example: adapt to where the skill is installed
RESULT="$("$FANOUT" start --count 3 --recipe phone)"
RUN_ID="$(jq -r '.run_id' <<<"$RESULT")"
ADB="$(jq -r '.adb' <<<"$RESULT")"   # use this adb: another version restarts the ADB server and drops every run's connections
# run the tests with "$ADB" -s <serial> on each serial whose status is ONLINE
"$FANOUT" stop --run "$RUN_ID"
```

---

## Verify Start / Stop Operations

**Always verify the actual state after a start or stop command.** Never assume success based solely on the command's exit code or lack of error output.

### Genymotion SaaS (gmsaas)

After `gmsaas instances start`:

Poll until the instance state is `ONLINE` using the following strategy:

```
Repeat up to 10 times (max ~5 minutes):
  Run: gmsaas instances get <instance_uuid>
  If state = "ONLINE" → proceed, inform the user the instance is ready
  If state is a starting state — "CREATING", "STARTING", "OFFLINE", "BOOTING" or "UNKNOWN"
    → wait 30 seconds, then retry
  If state is anything else (ERROR, STOPPING, DELETING…) or the instance is not found
    → stop polling; the instance is unusable: stop it if it is still listed, and verify the stop
    → inform the user and suggest checking https://cloud.geny.io/instances

If still not ONLINE after 10 attempts (~5 minutes):
  → The instance is unusable: stop it and verify the stop
  → Inform the user: "The instance took longer than expected to start, so I stopped it.
     You can check https://cloud.geny.io/instances"
  → Do not proceed with ADB connect or further steps
```

Between each poll, tell the user what you are doing: *"Instance is BOOTING — checking again in 30 seconds (attempt N/10)…"*. In non-interactive mode, report only state changes and the final result.

After `gmsaas instances adbconnect`:

```bash
adb devices
# Expected: instance appears in the list (e.g. "localhost:5555  device")
# If list is empty despite successful adbconnect:
#   → The local ADB daemon may not be running. Start it:
gmsaas adb start
#   → Then retry: adb devices
# If still empty: run gmsaas doctor to check the Android SDK path configuration
```

After `gmsaas instances stop`:

```bash
gmsaas instances list
# Expected: instance no longer appears in the list
# Listed as STOPPING, STOPPED, OFFLINE or DELETING: on its way out.
#   Check again, up to 12 times, 10 seconds apart, until it is no longer listed.
# Listed in any other state, or still listed after the last check:
#   stop it again, then point the user to https://cloud.geny.io/instances
```

### Genymotion Desktop (gmtool)

After `gmtool --format json admin start <device>`:

```bash
# exit 0 with "state": "on": Android has booted. exit 0 with "changed": false: it was already started (no "state" key)
gmtool --format json admin list --running
# Expected: the device is in "instances" with "state": "on" and an "adb_serial"
# Exit 16 (TIMEOUT): the device may still be booting → gmtool --timeout 300 admin wait <device>
# Other non-zero exit: report the error message and exit_code_desc
```

After `gmtool --format json admin stop <device>`:

```bash
gmtool --format json admin list --off
# Expected: the device is listed with "state": "off"
# Still on: run gmtool admin stop <device> again, or gmtool admin wait <device> --for stopped
```

> **Report the verified state to the user.** Don't say "the device is started" — say "I confirmed the device is running: `gmtool admin list --running` lists it as `on` with ADB serial 127.0.0.1:6555."

---

## After the device is connected: using Android tooling

- A connected Genymotion device (SaaS through `gmsaas instances adbconnect`, or Desktop) is a standard ADB device. Use it with the Android CLI and Android Studio tools as you would Google's emulator: build and install, Logcat, UI inspection, LeakCanary heap dumps, and crash investigation with `android signals`. Target it by its ADB serial (`adb devices`). The Android tooling must use the same `adb` as `gmsaas`, the one of the Android SDK configured in `gmsaas`: another `adb` version restarts the ADB server and drops the connections.
- Genymotion devices appear in Android Studio's device list like the Google emulator: Desktop devices as soon as they run, SaaS instances once `gmsaas instances adbconnect` has connected them (`fanout.sh` does it for each instance). Agents connected through Android Studio's Bring Your Own Agent can use them directly.
- When Genymotion is the configured platform, create and stop devices with this skill, not with the Android CLI's emulator management or the AVD manager. Use `android device remote` only if the user asks for Google's physical lab devices.
- Always stop Genymotion SaaS instances at the end of the task, including after a handoff to other tools.

---

## Simulate Device Conditions (genyshell)

**Keywords that trigger this flow**: "battery", "GPS", "location", "network", "offline", "signal", "call", "SMS", "rotation", "landscape", "sensor", "IMEI", "Android ID", "genyshell", combined with a Genymotion device

Read `references/genyshell-reference.md`. `genyshell` acts on a **running** device: a Genymotion Desktop device by its name (`-n`), or a SaaS instance through an ADB port forward (`-r`). It is installed with Genymotion Desktop, 3.12 or later, and checks the licence of the Desktop account signed in on this machine, also for a SaaS instance. Key behaviours:

- Never open the interactive shell: always `-c "<command>"` (repeatable) or `-f <file>`.
- Always `--format json`, and `-n "<device>"` (Desktop) or `-r 127.0.0.1:<port>` (SaaS) to name the device.
- Read the exit code (0 all succeeded, 1 a command failed, 2 bad option, 5 the `-r` device was not reached), then the `result` of each command: `SUCCESS`, `SYNTAX_ERROR`, `LICENSE_ERROR`, `NO_DEVICE`, `UNREACHABLE` or `AMBIGUOUS`.
- Most commands need a paid licence feature; `rotation` and `sensors` need none.

```bash
genyshell -n "Pixel 7" --format json --stop-on-error \
  -c "gps setstatus enabled" -c "gps setlocation 48.8566 2.3522" -c "gps get"
```

---

## Stop a SaaS Instance

**Keywords that trigger this flow**: "stop", "arrêter", "delete", "supprimer", "shut down", "kill", combined with "instance", "cloud", "gmsaas"

> SaaS instances are billed as long as they are running. Always offer to stop the instance when the user's task is complete, or when they ask how to avoid charges. An agent that started instances on its own stops them itself at the end of its task.

### Stop a single instance

```bash
# List running instances to get the UUID
gmsaas instances list

# Stop the instance
gmsaas instances stop <instance_uuid>
```

### Stop all running instances

If the user wants to stop everything at once:

```bash
# List all running instances and stop each one
gmsaas instances list
# Then for each instance UUID:
gmsaas instances stop <instance_uuid>
```

> **Proactive guidance**: After any workflow that starts a SaaS instance (APK install, testing, display…), remind the user:
> *"Don't forget to stop your instance when you're done to avoid charges: `gmsaas instances stop <instance_uuid>`"*

---

## Display a SaaS Instance

**Keywords that trigger this flow**: "display", "open", "show", "view", combined with "cloud instance", "SaaS instance" or "gmsaas instance"

When the user wants to display a running SaaS instance, offer the following options:

```
AskUserQuestion:
  "How would you like to display your Genymotion SaaS instance?"
  Options:
    - "Open in the Genymotion Cloud web interface"
    - "Open via gmsaas instances display (opens and copies the link to clipboard)"
    - "Embed it in a custom web page (device-web-player SDK)"
```

In non-interactive mode, do not ask: give the web interface URL (Option 1).

### Prerequisites

- A running SaaS instance (if not started yet, start it first — see "Starting a SaaS instance" in Step 3)
- Retrieve the instance UUID if not already known: `gmsaas instances list`

> A **recipe** defines the virtual device configuration (Android version + hardware profile).
> Think of it as a device template. Before starting an instance, you need a recipe UUID: the configured one, or one picked from `gmsaas recipes list`.

### Option 1 — Open in the Genymotion Cloud web interface

Provide the user with the URL to open directly in their browser:

```
https://cloud.geny.io/instance/<instance_uuid>
```

> The user must be logged in to https://cloud.geny.io beforehand. Remind them to log in if this is their first time or if their session may have expired.

### Option 2 — Open via gmsaas instances display

```bash
gmsaas instances display <instance_uuid>
```

> **Note**: this command copies the instance display link to the clipboard and may open it automatically in the default browser. Inform the user that the link has been copied to their clipboard.

### Option 3 — Embed in a custom web page

→ Follow the **Display a SaaS Instance in a Web Page (device-web-player)** section below.

---

## Display a SaaS Instance in a Web Page (device-web-player)

**Keywords that trigger this flow**: "web page", "embed", "browser", "device-web-player", "html page", "integrate", "web player", combined with "cloud instance" or "SaaS"

Read `references/device-web-player-reference.md` and follow the **Step-by-step Workflow** section.

Key behaviors to always apply:
- **NEVER execute curl commands via Bash tool** — they return secrets
- **NEVER ask the user to paste tokens into the chat** — display commands for them to run in their own terminal
- Always offer two options: default template (`templates/device-web-player.html`) or custom design
- Remind the user to serve via HTTP (not `file://`) for WebRTC to work

---

## CI/CD Integration

**Keywords that trigger this flow**: "CI/CD", "pipeline", "GitHub Actions", "Jenkins", "Bitrise", "CircleCI", "continuous integration", "automated tests", "Detox", "Appium", combined with "Genymotion" or "SaaS"

CI/CD integration is only supported with **Genymotion SaaS** (`gmsaas`), not Genymotion Desktop (`gmtool`).
If the user asks about CI/CD with Genymotion Desktop, explain this limitation and redirect to SaaS.

Read `references/cicd-reference.md` for platform-specific tutorials and the general integration pattern.

---

## General Workflow Summary

```
1. Identify the target platform (Cloud or Local) → request, environment, .genymotion.json;
   ask only in interactive mode, otherwise stop with the configuration message
2. Check prerequisites (gmsaas or gmtool installed + authenticated/licensed)
   → If missing: guide the user (interactive) or stop with what to install or set (non-interactive)
3. Read the corresponding reference file
4. Identify the requested action
5. Collect missing parameters (recipe, device name, UUID…) from the request and the configuration;
   list + AskUserQuestion only in interactive mode
6. Execute the command via Bash (SaaS start: always --max-run-duration, in minutes)
7. Verify the result with the appropriate check command (see "Verify Start / Stop Operations")
8. Report the verified state to the user — never assume success without checking
9. Handle errors (show the message + suggest a solution)
10. [SaaS only] Stop the instances you started at the end of the task, or remind the user to stop them
```

---

## Examples

### Example 1 — Start a Cloud instance and install an APK

User says: *"Start a Pixel 8 on Genymotion Cloud and install my app.apk"*

Actions:
1. Detect platform = Cloud → check gmsaas
2. Use the configured recipe if it is a Pixel 8; otherwise `gmsaas recipes list` → ask user to pick a Pixel 8 recipe
3. `gmsaas instances start <recipe_uuid> "pixel-8-<unique-suffix>" --max-run-duration 60`
4. `gmsaas instances get <instance_uuid>` → verify state = ONLINE before proceeding
5. `gmsaas instances adbconnect <instance_uuid>` → note the ADB serial it prints
6. `adb -s <serial> install app.apk`
7. Remind user: `gmsaas instances stop <instance_uuid>` when done
8. When the user says they are done, or when the agent started the instance for its own task: stop it and verify the stop

Result: APK installed and running on a live cloud instance. Instance state was verified before ADB connection. User is reminded to stop it to avoid charges.

---

### Example 2 — Start a local Desktop device and debug

User says: *"Lance un device Android 13 en local et montre-moi les logs"*

Actions:
1. Detect platform = Local → `gmtool version` (3.12) → `gmtool --format json doctor --auth --hypervisor --adb` exits 0
2. `gmtool --format json admin list` → identify an Android 13 device
3. `gmtool --format json admin start "Pixel 7 API 33"` → returns once booted
4. `gmtool --format json admin list --running` → verify the device is `on`
5. `gmtool --format json device logcatdump "Pixel 7 API 33" ~/debug.log`

Result: Device started and verified running before capturing logs.

---

### Example 3 — Embed a cloud instance in a web page

User says: *"I want to display my Genymotion instance in an HTML page"*

Actions:
1. Detect flow = device-web-player
2. Check instance is running → `gmsaas instances list`
3. Ask user: default template or custom design?
4. Copy `templates/device-web-player.html` (or generate custom)
5. Display curl commands for the user to run in their terminal (webrtc_url + access token)
6. Instruct user to replace `REPLACE_WITH_WSS_ADDRESS` and `REPLACE_WITH_ACCESS_TOKEN`
7. Remind to serve via HTTP: `python3 -m http.server 8080`

Result: Ready-to-use HTML page streaming the device via WebRTC.

---

### Example 4 — Set up Genymotion in a GitHub Actions pipeline

User says: *"How do I use Genymotion in my GitHub Actions CI?"*

Actions:
1. Detect flow = CI/CD → read `references/cicd-reference.md`
2. Clarify: CI/CD is only supported with Genymotion SaaS, not Desktop
3. Point to the GitHub Actions resource: https://github.com/marketplace/actions/genymotion-saas-action
4. Show the general pattern: auth → start instance → adbconnect → run tests → stop instance
5. Remind to store `GENYMOTION_API_TOKEN` as a CI secret

Result: User has a working starting point for their CI pipeline.

---

### Example 5 — Unattended agent in an opted-in project

Task: *"Run the UI tests and confirm the fix works"*, with `CI=true`, `GENYMOTION_PLATFORM=saas` and `GENYMOTION_SAAS_RECIPE` set.

Actions:
1. Opt-in found (the `## Android devices` block in `CLAUDE.md` / `AGENTS.md`, or `.genymotion.json`) → use this skill
2. Non-interactive mode → no question; platform and recipe come from the environment
3. `gmsaas doctor` exits 0, then `gmsaas instances start <recipe_uuid> "<prefix>-<run-id>-1" --max-run-duration 60` (configured prefix, default `agent`; a unique run id, as in `references/parallel-reference.md`)
4. Poll until ONLINE, `gmsaas instances adbconnect <instance_uuid>`, check `adb devices`
5. Run the tests against the device's ADB serial
6. `gmsaas instances stop <instance_uuid>`, then `gmsaas instances list` → verify it is gone

Result: Tests ran on a verified device, and the instance was stopped and verified, without any question asked.

---

### Example 6 — Simulate a low battery on a local device

User says: *"Test how my app behaves at 5% battery on my Genymotion device"*

Actions:
1. Detect platform = Local → check `gmtool` and the device is on (`gmtool --format json admin list --running`), start it if not
2. Read `references/genyshell-reference.md`
3. `genyshell -n "Pixel 7 API 33" --format json --stop-on-error -c "battery setmode manual" -c "battery setstatus discharging 5"`
4. Check exit code 0 and `"result": "SUCCESS"` for both commands; `-c "battery getlevel"` reads it back
5. Run the app or the tests

Result: The device reports 5% and discharging; the verified value is reported to the user.

---

### Example 7 — Simulate a GPS location on a SaaS instance

User says: *"Start a Pixel 8 on Genymotion Cloud and put it in Tokyo"*

Actions:
1. Detect platform = Cloud → start the instance, verify ONLINE, `gmsaas instances adbconnect <instance_uuid>` → note the ADB serial
2. Check that `genyshell` is installed (it comes with Genymotion Desktop): `gmtool version` gives 3.12 or later, and `gmtool --format json doctor --auth --license` exits 0, since `genyshell` checks the Desktop licence for a SaaS instance too; read `references/genyshell-reference.md`
3. `adb -s <serial> forward tcp:<free_port> tcp:6379`
4. `genyshell -r 127.0.0.1:<free_port> --format json --stop-on-error -c "gps setstatus enabled" -c "gps setlocation 35.6762 139.6503" -c "gps get"`
5. Check exit code 0, and that `gps get` returns the location set
6. Remove the forward (`adb -s <serial> forward --remove tcp:<free_port>`), and stop the instance at the end of the task

Result: The SaaS instance reports the Tokyo location, verified by `gps get`.

---

## Troubleshooting

### gmsaas not found in PATH
**Cause**: gmsaas is not installed or not in PATH.
**Solution**: Run `which gmsaas` (Linux/macOS) or `where.exe gmsaas` (Windows). If missing, see `references/setup-gmsaas.md`. If installed in a virtualenv, provide the full path: `<venv>/bin/gmsaas` or `<venv>\Scripts\gmsaas`.

### Auth error — 401 / Unauthorized
**Cause**: API token not set, expired, or revoked.
**Solution**: Run `gmsaas doctor` to identify the issue. Set the token via environment variable (do not run via Bash tool):
- Linux/macOS: `export GENYMOTION_API_TOKEN="your_token"`
- Windows: `$env:GENYMOTION_API_TOKEN = "your_token"`

### Instance stuck while starting
**Cause**: Cloud instance startup can take 1–3 minutes, through the starting states `CREATING`, `STARTING`, `OFFLINE`, `BOOTING` or `UNKNOWN`. Rarely, the instance may fail to boot.
**Solution**: Poll `gmsaas instances get <uuid>` every 30 seconds, up to 10 attempts. If still not ONLINE after 5 minutes, stop the instance, verify the stop, inform the user and point to https://cloud.geny.io/instances.

### adb devices empty after adbconnect
**Cause**: The local ADB daemon is not running.
**Solution**: Run `gmsaas adb start`, then retry `adb devices`. If still empty, run `gmsaas doctor` to verify the Android SDK path.

### gmtool: no user signed in (exit code 6) or licence missing (exit code 9 or 14)
**Cause**: No Genymotion account signed in on this machine, or no licence activated; `LICENSE_REQUIRED` (14) is a command that needs a licence.
**Solution**: `gmtool doctor --auth --license` tells which. The user runs `gmtool auth login <email>` in their own terminal (password prompted without echo), then `gmtool license register <key>` if needed.

### gmtool device not found (exit code 5)
**Cause**: Device name is incorrect or the device has not been created yet.
**Solution**: Run `gmtool admin list` to get the exact device names. If the device does not exist, create it first.

### gmtool hypervisor cannot be used (exit code 4)
**Cause**: The hypervisor is missing, not allowed, or crashed.
**Solution**: `gmtool doctor --hypervisor` gives the reason. QEMU is the recommended hypervisor; see "Hypervisor" in `references/gmtool-reference.md`.

### gmtool ambiguous (exit code 18)
**Cause**: Several devices run and the command named none, or a name matches several devices or hardware profiles.
**Solution**: Give the device name, UUID or ADB serial; use the UUID of a hardware profile.

### gmtool unknown option -n, or a boolean `on` rejected (exit code 1 or 2)
**Cause**: A syntax that gmtool no longer accepts.
**Solution**: Give the device as the first argument (`gmtool device install "<device>" app.apk`) and booleans as `true` / `false`.

### Genymotion Desktop older than 3.12
**Cause**: `gmtool version` reports a version below 3.12.
**Solution**: This version of the skill does not support it: ask the user to update Genymotion Desktop, or to install version 1.0.0 of the skill (see `CHANGELOG.md`).

### gmtool timeout (exit code 16)
**Cause**: The device did not boot, stop or connect to ADB within the wait time (5 minutes, or `--timeout`).
**Solution**: `gmtool --timeout 300 admin wait <device>`; the boot goes on after the timeout.

### genyshell: `NO_DEVICE` or `UNREACHABLE` in the `result` of a command (exit code 1)
**Cause**: The device named by `-n` is unknown or off, several run and none was named, or it did not answer. Exit code 5 is only for a `-r` device that was not reached.
**Solution**: `gmtool admin list --running`, then `genyshell -n "<device>" ...`; start the device first.

---

## Tools Used

- `Bash` — to run `gmsaas`, `gmtool`, `genyshell` and `scripts/fanout.sh`
- `AskUserQuestion` — in interactive mode only, to disambiguate the platform and collect missing parameters that the configuration does not give (a plain-text question when the client has no question tool)
- `Read` — to read the reference files `references/gmsaas-reference.md`, `references/gmtool-reference.md`, `references/genyshell-reference.md`, `references/parallel-reference.md`, `references/configuration.md`, `references/device-web-player-reference.md`
- `Glob` / `Read` — to locate local APK files or archives, and `.genymotion.json` at the repository root
