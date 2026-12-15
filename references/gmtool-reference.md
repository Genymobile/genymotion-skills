# Genymotion Desktop — gmtool Reference

Reference for `gmtool`, the command-line tool of Genymotion Desktop, as of **Genymotion Desktop 3.12**. It creates, starts, stops and deletes local devices, installs apps, pushes files, and manages the configuration, the account and the licence.

To act on a running device itself (battery, GPS, network, sensors, rotation, phone calls and SMS), use `genyshell`: see `references/genyshell-reference.md`.

---

## Prerequisites

- Genymotion Desktop installed (Windows, macOS, or Linux)
- `gmtool` available in PATH (bundled with Genymotion Desktop)
- A Genymotion account signed in, and a licence for the commands that need one (see [Licence](#licence))

### Check the version first

```bash
gmtool version
# Version  : 3.12.0
# Revision : ...
```

When the user has set the `output-format` key to `json`, the output is `{"version": "3.12.0", "revision": ...}` instead: accept both forms.

This skill needs **Genymotion Desktop 3.12 or later**: 3.12 changed the command line, and older versions do not have the syntax of this file. With an older version, stop as `SKILL.md` Step 2a says.

### Add gmtool to PATH (if not found)

```bash
# Linux
export PATH="$PATH:/opt/genymobile/genymotion"

# macOS
export PATH="$PATH:/Applications/Genymotion.app/Contents/MacOS"

# Windows (PowerShell)
$env:PATH += ";C:\Program Files\Genymobile\Genymotion"
```

---

## Rules for agents

- **Ask for JSON.** Always pass `--format json` (or `compactjson`, one line). stdout then gets exactly one JSON document, errors included, and stderr stays empty. Never set the `output-format` key yourself: it is persistent and user-wide, so it changes the output of every other script on the machine.
- **Destructive commands only on an explicit request of the user, and never in non-interactive mode**: `admin delete`, `admin factoryreset`, `admin stopall`, `storage clear`, `config reset` and `auth logout`. `gmtool` asks for no confirmation. The one exception is a device you created yourself in the current task, such as a clone for a parallel run: you may delete it at the end of the task.
- **Read the exit code**, not the text: see [Exit codes](#exit-codes). Retry only on `NETWORK_ERROR` (15), `TIMEOUT` (16) and `DOWNLOAD_ERROR` (19); the other codes come from the arguments, the account or the state of the device, which a retry does not change.
- **Always name the device.** Without a device, a `device` verb uses the only running device and fails with `AMBIGUOUS` (18) when several run, instead of choosing one.
- **No special case for "already started" or "already stopped"**: both exit 0, with `"changed": false` and no `state` in JSON.
- **After `admin start --no-wait`, use `admin wait`**, never a second `admin start`.
- **Never put the account password on the command line**: see [Account](#account).
- **When a command or option is missing from this file**, run `gmtool help --format json`: it describes every command, with its arguments, its options and whether it needs a licence, and lists the exit codes. It is easier to read than the text help.

---

## Global options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| `--format` | `text`, `json`, `compactjson` | `text`, or the `output-format` key | Output format; wins over the `output-format` key |
| `-t`, `--timeout` | 0 to 3600 seconds | 60 | Not a limit on the whole command. It bounds each network request and, when given, all the device waits of the command together: boot, stop, ADB connection, `device --start`, `admin wait`. Without it, each device wait lasts at most 5 minutes. `0`: no limit |
| `-v`, `--verbose` | none | off | Adds the log warnings to stderr |
| `-h`, `--help` | none | off | Help of the command |

Put the global options before the command, e.g. `gmtool --format json --timeout 300 admin start "Pixel 7"`.

---

## Output

- **Text** (default): stdout gets the result only — the data (device list, details, a configuration value) or the confirmation of a command that has no data, e.g. `Virtual device deleted successfully`. Steps, progress, notices (`Device already stopped`) and errors go to stderr. A failed command writes nothing to stdout.
- **JSON** (`--format json|compactjson`, or the `output-format` key): one document on stdout.
  - Success: the data of the command, plus `"exit_code": 0` and `"exit_code_desc": "SUCCESS"`.
  - Failure: `{"error": {"message": ..., "details": ...}, "exit_code": ..., "exit_code_desc": ...}`; `details` holds more, such as the adb output or the failed `doctor` checks.
- The text help and `completion` stay plain text on stdout.

| Command | JSON data |
|---------|-----------|
| `version` | `version`, `revision` |
| `admin list` | `instances`: `name`, `uuid`, `state` (`on`, `off`…), `adb_serial`, `adb_serial_port`, `databus_address`, `recipe` |
| `admin details` | `instances`: `name`, `uuid`, `android_version`, `api_level`, `width`, `height`, `density`, `cpu_count`, `ram`, `navbar`, `virtual_keyboard`, `state`, `adb_serial`, `network`, `quickboot`, `root_access`, `clipboard_sharing`, `system_properties`… |
| `admin create`, `clone`, `edit` | the device, as in `admin list` |
| `admin start`, `stop` | `name`, `changed` (`false` when there was nothing to do), `state` (`on`, `off`; `starting`, `stopping` with `--no-wait`; absent when `changed` is `false`) |
| `admin wait` | `name`, `for` |
| `admin stopall` | `stopped`: the names of the devices stopped |
| `admin delete`, `factoryreset` | `name` |
| `admin logzip` | `name` (`null` for every device), `path` of the archive |
| `admin hwprofiles` | `hwprofiles`: `uuid`, `name`, `width`, `height`, `density`, `source` |
| `admin osimages` | `osimages`: `uuid`, `name`, `android_version`, `api_level`, `beta`, `architecture`, `source` |
| `device install`, `flash` | `devices`, `file` |
| `device push` | `devices`, `source`, `target` |
| `device pull` | `devices`, `source`, `destination` |
| `device logcatdump` | `logcats`: `name`, `file` |
| `device logcatclear`, `adbdisconnect` | `devices` |
| `device adbconnect` | `devices`: `name`, `adb_serial` |
| `config set`, `get` | `key`, `value` |
| `config list` | `config`: every key and its value |
| `auth login` | `email` |
| `license info` | `type`, `activated_workstations`, `license_server`, `expires_on` (ISO 8601, UTC) |
| `license count` | `activated_workstations` |
| `license validity` | `validity_days` |
| `storage info` | `storage`: size in bytes of each item |
| `storage clear` | `freed`: bytes freed per item cleared |
| `doctor` | `checks`: `name`, `ok`, `message`, when every check passes. A failed `doctor` gives the error document: the checks are plain text in `error.details` |

The other commands give the envelope alone.

---

## Commands

| Command | Verbs |
|---------|-------|
| `admin` | `list`, `create`, `start`, `stop`, `stopall`, `wait`, `delete`, `details`, `clone`, `hwprofiles`, `osimages`, `edit`, `factoryreset`, `logzip` |
| `device` | `install`, `flash`, `push`, `pull`, `logcatdump`, `logcatclear`, `adbconnect`, `adbdisconnect` |
| `config` | `set`, `get`, `list`, `reset` |
| `auth` | `login`, `logout` |
| `license` | `info`, `register`, `count`, `validity` |
| `storage` | `info`, `clear` |
| `doctor` | none; `--auth`, `--license`, `--hypervisor`, `--adb`, `--network` select checks, all of them without option |
| `completion` | `bash` or `zsh` |
| `version`, `help` | none |

`gmtool <command> --help` and `gmtool <command> <verb> --help` give the arguments and options of each verb.

### Licence

Every command needs a licence, **except** `version`, `help`, `doctor`, `completion`, `config`, `auth`, `storage`, `license`, `admin list`, `admin start`, `admin stop`, `admin wait` and `admin logzip`. Without one, a command fails with `LICENSE_REQUIRED` (14). `gmtool doctor --auth --license` tells whether the account or the licence is missing.

---

## Devices

A device is given by its **UUID**, its **ADB serial** (running devices only) or its **name**, matched in this order. A value that matches several devices fails with `AMBIGUOUS` (18).

The device is a **positional argument**. In the `device` verbs and `admin logzip` it is optional and comes **first**:

```bash
gmtool device install "Pixel 7" app.apk           # device, then the APK
gmtool device install app.apk                     # the only running device; AMBIGUOUS when several run
gmtool device install --all app.apk               # every running device
gmtool device install --start "Pixel 7" app.apk   # start the device first if it is off
```

---

## Commands — Admin (device management)

### List and inspect

```bash
gmtool admin list              # All devices
gmtool admin list --running    # Running devices only
gmtool admin list --off        # Stopped devices only
gmtool admin details           # Properties of every device
gmtool admin details <device>  # Properties of one device
```

### Start, stop and wait

```bash
gmtool admin start <device>             # Returns once Android has booted; retries once if the first boot times out
gmtool admin start <device> --coldboot  # Full boot instead of the saved state (QEMU quick boot)
gmtool admin start <device> --no-wait   # Returns once the device window is launched
gmtool admin stop <device>              # Returns once the device is off
gmtool admin stop <device> --no-wait    # Returns once the stop is requested
gmtool admin wait <device>              # Wait for the boot (default)
gmtool admin wait <device> --for adb    # Wait until it is connected to ADB
gmtool admin wait <device> --for stopped
gmtool admin stopall                    # Stops every running device, including ones not started by you
```

- `admin start` on a running device, and `admin stop` on a stopped one, exit 0 (`"changed": false`, without `state`).
- `admin wait` fails with `TIMEOUT` (16) when the wait time runs out; `--timeout` sets it (5 minutes otherwise).
- A `TIMEOUT` from `admin start` with a short `--timeout` does not stop the boot: wait for it with `admin wait`.

### Create a device

```bash
gmtool admin hwprofiles                  # Hardware profiles (add -f / --force-refresh to refresh the cache)
gmtool admin osimages                    # OS images (add -f / --force-refresh)
gmtool admin create <hwprofile> <osimage> <name> [OPTIONS]
```

`<hwprofile>` is a hardware profile UUID or name; `<osimage>` an OS image UUID, name or Android version. An ambiguous profile name fails with `AMBIGUOUS` (18): use the UUID. A name already in use fails with `ALREADY_EXISTS` (17). The OS image is downloaded on first use (`DOWNLOAD_ERROR` (19) on failure).

| Option | Values | Notes |
|--------|--------|-------|
| `--width`, `--height` | 1–10000 px | |
| `--density` | dpi, e.g. `420` | |
| `--nbcpu` | 1 to the host's CPU count | |
| `--ram` | MB | |
| `--navbar` | `true` \| `false` | |
| `--virtualkeyboard` | `true` \| `false` | off by default on creation |
| `--root-access` | `true` \| `false` | default `false` |
| `--clipboard-sharing` | `true` \| `false` | default `false` |
| `--quickboot` | `true` \| `false` | off by default on creation |
| `--sysprop` | `<PROPERTY>:<value>` | repeatable; `MODEL`, `PRODUCT`, `MANUFACTURER`, `BOARD`, `BRAND`, `DEVICE`, `DISPLAY`, `SERIAL`, `TYPE`, `FINGERPRINT`, `TAGS` |

### Edit, clone, reset, delete

```bash
gmtool admin edit <device> [OPTIONS]      # Same options as create
gmtool admin clone <device> <new_name>    # ALREADY_EXISTS (17) when <new_name> is taken
gmtool admin factoryreset <device>        # Erases the data of the device
gmtool admin delete <device>              # Deletes the device and its data
```

The device must be off for all four, the source of a clone included: `VM_NOT_STOPPED` (12) otherwise. `factoryreset` and `delete` ask for no confirmation: see the rule on destructive commands in [Rules for agents](#rules-for-agents).

### Logs

```bash
gmtool admin logzip <folder>              # Archive of the logs of every device
gmtool admin logzip <device> <folder>     # Logs of one device
```

The folder must exist; the archive is created inside it as `genymotion-logs-<timestamp>.zip`.

---

## Commands — Device (operations on a running device)

```bash
gmtool device install [device] <apk>                  # Install an APK
gmtool device flash [device] <archive>                # Flash a zip archive or an APK
gmtool device push [device] <local_source> <device_target>
gmtool device pull [device] <device_source> <local_destination>
gmtool device logcatdump [device] <file>              # Overwrites the file
gmtool device logcatclear [device]
gmtool device adbconnect [device]
gmtool device adbdisconnect [device]                  # Without device: every running device
```

Options of every `device` verb: `--all` (every running device; not with a device) and `--start` (start the device first when it is off).

> With Genymotion Desktop, ADB connects automatically when a device starts. `adbconnect` is only needed if the connection was lost.

---

## Commands — Configuration

```bash
gmtool config list                 # Every key, as KEY=VALUE
gmtool config get <key>
gmtool config set <key> <value>    # The value is checked; an empty value restores the default
gmtool config reset                # Every key back to its default; does not sign out
```

| Key | Values | Default |
|-----|--------|---------|
| `output-format` | `text`, `json`, `compactjson` | `text`; also the default format of `genyshell`. User-wide: set by the user only, never by an agent |
| `hypervisor` | `qemu` | empty: QEMU. See [Hypervisor](#hypervisor) |
| `virtual-device-path` | existing directory | `deployed` in the Genymotion folder |
| `use-custom-sdk` | `true`, `false` | `false` |
| `sdk-path` | existing directory | empty |
| `screen-capture-path` | existing directory | the home directory |
| `proxy` | `(http\|socks5)://[user[:password]@]host:port`; empty disables it | empty |
| `trusted-hosts` | hosts separated by commas | empty |
| `license-server` | `true`, `false` | `false` |
| `license-server-address` | URL | empty |
| `statistics` | `true`, `false` | `true` |

An unknown key fails with `BAD_PARAM_VALUE` (2) and lists the valid keys. Reading `proxy` shows its password as `***`.

The account is not a configuration key: use `auth`.

---

## Account

```bash
gmtool auth login <email>      # Reads the password from stdin
gmtool auth logout
```

> **SECURITY — never pass the password as an argument, and never ask the user to paste it into the chat.** An argument shows in the process list and the shell history. Without the password argument, `gmtool` reads it from stdin: with a hidden prompt on a terminal, or the first line otherwise. Let the user run the command in their own terminal, or, when they have set the variables themselves:
>
> ```bash
> printf '%s\n' "$GENYMOTION_PASSWORD" | gmtool auth login "$GENYMOTION_EMAIL"
> ```

| Case | Exit code |
|------|-----------|
| Wrong email or password: do not retry | `CANT_LOGIN` (6) |
| Server unreachable; credentials kept and checked later | `NETWORK_ERROR` (15) |
| No password given (empty stdin) | `MISSING_ARGUMENTS` (11) |

The session is saved: sign in once per machine. In Git Bash, mintty echoes the password: use `winpty gmtool auth login <email>` or pipe the password.

---

## Commands — Licence

```bash
gmtool license info                  # Type, activated workstations, expiry
gmtool license register <key>        # Register a licence key
gmtool license count                 # Number of activated workstations
gmtool license validity              # Days remaining
```

`license register` refuses to run while a licence server is enabled: `gmtool config set license-server false` first.

---

## Commands — Storage

```bash
gmtool storage info                              # Disk space used, per item
gmtool storage clear --temp --orphan-images      # Reclaim space, keep the downloaded OS images
gmtool storage clear --ova                       # Delete the downloaded OS images (downloaded again on next create)
gmtool storage clear --all                       # temp + ova + orphan-images
```

`--temp` covers the network cache, logs, profile and image lists, partial downloads and the genyshell history. `storage clear` replaces the former `config clearcache`.

---

## Hypervisor

Genymotion Desktop runs devices with **QEMU**, the default on every OS and on every fresh install. VirtualBox is still supported for installations upgraded from older versions, but it is going away: **never select VirtualBox, and never use options that only apply to it**.

`gmtool doctor` names the hypervisor in use in the `message` of its `hypervisor` check (in its line of `error.details` when `doctor` fails). When it is `virtualbox`, recommend switching to QEMU:

```bash
gmtool config set hypervisor qemu
```

Do not switch on your own: the devices created with VirtualBox are not listed under QEMU (`gmtool storage info` counts them as `other-hypervisor-devices`, `other_hypervisor_devices` in JSON), so the user would have to create them again. Ask in interactive mode; in non-interactive mode, report the recommendation and go on with VirtualBox.

---

## Commands — Doctor

```bash
gmtool doctor                       # Every check: auth, license, hypervisor, adb, network
gmtool doctor --auth --license      # Only these checks
gmtool doctor --auth --hypervisor --adb   # What an agent runs before the first device command
```

- Every check passes: exit 0, and each check has `name`, `ok` and `message` in the `checks` of the JSON document.
- A check fails: exit code 20 (`DOCTOR_FAILED`), and the JSON document is the error document, without `checks`. The lines of the checks are plain text in `error.details`.
- Without a licence the `license` check fails, so a plain `gmtool doctor` exits 20 although `admin list`, `admin start`, `admin stop` and `admin wait` work. Before the first device command of a task, run `gmtool doctor --auth --hypervisor --adb`, as `gmsaas doctor` for SaaS; add `--license` only when the task needs a licensed command (see [Licence](#licence)).

---

## Common Workflows

### Launch a device (start, or create then start)

**Always check whether the device exists before creating it.**

```bash
gmtool --format json admin list
```

- Listed → start it.
- Not listed → create it, then start it:

```bash
gmtool --format json admin hwprofiles    # pick the profile UUID
gmtool --format json admin osimages      # pick the OS image UUID
gmtool --format json admin create <hwprofile_uuid> <osimage_uuid> "<Device Name>"
gmtool --format json admin start "<Device Name>"
```

### Start a device and install an APK

```bash
gmtool --format json admin start "Pixel 7 API 33"          # exit 0 also when already on
gmtool --format json device install "Pixel 7 API 33" app.apk
```

### Start several devices without blocking

```bash
gmtool admin start --no-wait "Pixel 7"
gmtool admin start --no-wait "Pixel Tablet"
gmtool --timeout 300 admin wait "Pixel 7"
gmtool --timeout 300 admin wait "Pixel Tablet"
```

### Create a custom device

```bash
gmtool admin create <hwprofile_uuid> <osimage_uuid> "My Device" \
  --width 1080 --height 2400 --density 420 \
  --nbcpu 4 --ram 4096 --root-access true
```

### Clone and modify an existing device

```bash
gmtool admin clone "My Device" "My Device - Test"
gmtool admin edit "My Device - Test" --ram 8192 --nbcpu 8
```

### Debug with logs

```bash
gmtool device logcatdump "My Device" ~/debug.log
mkdir -p ~/genymotion-logs && gmtool admin logzip "My Device" ~/genymotion-logs
```

### Free disk space

```bash
gmtool storage info
gmtool storage clear --temp --orphan-images
```

---

## Exit codes

`gmtool --help` ends with this table. New codes are added at the end; the numbers do not change.

| Code | Name | Meaning | Action |
|------|------|---------|--------|
| 0 | `SUCCESS` | Succeeded, or nothing to do | |
| 1 | `NO_SUCH_ACTION` | Unknown command, action or option | Check the syntax; `gmtool help --format json` |
| 2 | `BAD_PARAM_VALUE` | Wrong argument or option value | Fix the value |
| 3 | `COMMAND_FAILED` | The command failed | Read the error; `gmtool admin logzip` |
| 4 | `VMENGINE_ERROR` | The hypervisor cannot be used | `gmtool doctor --hypervisor`; see [Hypervisor](#hypervisor) |
| 5 | `DEVICE_NOT_FOUND` | The device does not exist | `gmtool admin list` |
| 6 | `CANT_LOGIN` | Sign-in failed or no user signed in | `gmtool auth login <email>`, run by the user |
| 7 | `CANT_REGISTER_LICENSE` | Licence key could not be registered | Check the key |
| 8 | `CANT_ACTIVATE_LICENSE` | Licence could not be activated | `gmtool license info` |
| 9 | `NO_ACTIVATED_LICENSE` | No licence is activated | `gmtool license register <key>` |
| 10 | `INVALID_LICENSE` | The licence is not valid | Check the key |
| 11 | `MISSING_ARGUMENTS` | A required argument is missing | Fix the command |
| 12 | `VM_NOT_STOPPED` | The device must be stopped first | `gmtool admin stop <device>` |
| 13 | `VM_NOT_STARTED` | The device must be started first | `gmtool admin start <device>`, or `--start` |
| 14 | `LICENSE_REQUIRED` | The command needs a licence | `gmtool doctor --auth --license` |
| 15 | `NETWORK_ERROR` | Genymotion servers unreachable | Retry; check the `proxy` key |
| 16 | `TIMEOUT` | Device did not reach the state in time | `gmtool admin wait`, larger `--timeout` |
| 17 | `ALREADY_EXISTS` | A device with this name exists | Use it, or pick another name |
| 18 | `AMBIGUOUS` | Several matching profiles or images, or several running devices | Name the device; use a UUID |
| 19 | `DOWNLOAD_ERROR` | OS image download failed | Retry |
| 20 | `DOCTOR_FAILED` | A `gmtool doctor` check failed | Read the checks in `error.details` |

