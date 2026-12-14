# Genymotion Desktop — genyshell Reference

Reference for `genyshell`, the Genymotion Shell, as of **Genymotion Desktop 3.12**. It sends commands to a **running** device, a Genymotion Desktop device or a Genymotion SaaS instance, to simulate its hardware and environment: battery, GPS, network, phone calls and SMS, rotation, sensors, disk I/O, device and Android IDs.

Use `gmtool` (Desktop, `references/gmtool-reference.md`) or `gmsaas` (SaaS, `references/gmsaas-reference.md`) to start and stop the device, and `adb` to install apps and run tests. Use `genyshell` in between, to put the device in the state the test needs.

---

## Locate genyshell

`genyshell` is installed with Genymotion Desktop, next to `gmtool` on Linux and Windows and in its own application bundle on macOS, which the `PATH` entry of `gmtool` does not cover. Driving a SaaS instance needs it too:

| OS | Path |
|----|------|
| Linux | `/opt/genymobile/genymotion/genyshell` |
| macOS | `/Applications/Genymotion Shell.app/Contents/MacOS/genyshell` |
| Windows | `C:\Program Files\Genymobile\Genymotion\genyshell.exe` |

Check it with `genyshell --version`. Like `gmtool`, it must come with Genymotion Desktop 3.12 or later.

---

## Rules for agents

- **Never open the interactive shell**: always pass `-c` (one or more commands) or `-f` (a file, or `-` for stdin).
- **Ask for JSON**: `--format json` or `compactjson`. Without `--format`, genyshell uses the `output-format` key of `gmtool config`, or text.
- **Name the device** with `-n "<name>"`. Without `-n`, genyshell selects the only running device, and none when several run.
- **Batch several commands in one call**, with repeated `-c` or with `-f`, and add `--stop-on-error` when the next commands make no sense after a failure.
- **Read the exit code and the `result` of each command**, not the text.
- The device must be **on** before you call genyshell: `gmtool admin start "<name>"` returns once it has booted.

---

## Command line

```bash
genyshell -n "<device>" -c "<command>" [-c "<command>"...] [--format json|compactjson] [--stop-on-error] [--timeout <s>]
genyshell -n "<device>" -f <file> [...]       # commands of a file, one per line
printf '%s\n' "<cmd1>" "<cmd2>" | genyshell -n "<device>" -f - [...]   # commands on stdin
genyshell -r <host>[:<port>] -c "<command>"   # remote device, port 6379 by default
```

| Option | Description |
|--------|-------------|
| `-c <command>` | Run a command, then exit. Repeatable: the commands run in order |
| `-f <file>` | Run the commands of a file; `-` reads them from stdin. Blank lines and lines starting with `#` are ignored |
| `-n <name>` | Local device to use, by its name. When the device is unknown or stopped, each device command fails with `NO_DEVICE` |
| `-r <host>[:<port>]` | Connect to a device at this address (IPv4 or host name). Not with `-n` |
| `--format <f>` | `text`, `json` or `compactjson` (one line) |
| `--stop-on-error` | Stop at the first failed command; the next ones are reported as `SKIPPED` in JSON, except for commands read from stdin (`-f -`), where the document ends after the failed command |
| `--timeout <s>` | Maximum time to connect to the device (default 10 s). Once connected, a run is never stopped |
| `-h`, `--help` / `-v`, `--version` | Help / version, on stdout |

Quote each command as one argument: `-c "gps setlocation 48.8566 2.3522"`. A device name with spaces is quoted inside it: `-c "devices select \"Pixel 7\""`.

Ctrl+C (SIGINT) stops genyshell at once, with exit code 130 on Linux and macOS.

### A SaaS instance

genyshell reaches a Genymotion SaaS instance through an ADB port forward to its port 6379:

```bash
gmsaas instances adbconnect <instance_uuid>          # prints the ADB serial
adb -s <serial> forward tcp:<free_port> tcp:6379      # a local port that nothing uses
genyshell -r 127.0.0.1:<free_port> --format json -c "battery setlevel 15"
adb -s <serial> forward --remove tcp:<free_port>      # when done
```

Use the `adb` of the Android SDK configured in `gmsaas`. With `-r`, `devices select` and `devices refresh` are not available; `devices list`, `devices ping` and `devices status` work.

genyshell checks the Genymotion Desktop licence for a SaaS instance too: a licensed command such as `gps` or `battery` fails with `LICENSE_ERROR` unless a Genymotion account with a paid licence is signed in on this machine. Before the first command, check that `gmtool version` gives 3.12 or later and that `gmtool --format json doctor --auth --license` exits 0.

---

## Output

stdout gets only the result of each command; everything else goes to stderr, as with `gmtool`.

- **Text**: stdout gets what a successful command returns — its data, e.g. `Battery level: 42%`, or the confirmation of a setter, e.g. `Battery level set to: 42%`. Errors, `Did you mean` suggestions and steps go to stderr. A failed command prints nothing on stdout.
- **JSON**: one document on stdout for the whole run, nothing else:

```json
{
    "commands": [
        {"command": "battery getlevel", "result": "SUCCESS", "value": {"level": 15}},
        {"command": "gps setstatus maybe", "result": "SYNTAX_ERROR",
         "error": {"message": "...", "details": "..."}}
    ],
    "exit_code": 1,
    "exit_code_desc": "FAILURE"
}
```

Each command has its own `result`: an exit-code name below, or `SKIPPED` when `--stop-on-error` did not run it (commands read from stdin are not listed once one has failed). Keys are snake_case. An error before any command runs, e.g. a device that cannot be reached or an unknown option, is at the root: `{"error": {...}, "exit_code": ..., "exit_code_desc": ...}`.

Run `genyshell --format json -c "help"` to get every command, its arguments with their type and range, and its needs (`needs_license`, `feature`, `needs_device`).

---

## Exit codes

| Code | Name | Meaning |
|------|------|---------|
| 0 | `SUCCESS` | Every command succeeded |
| 1 | `FAILURE` | At least one command failed; its `result` says why |
| 2 | `SYNTAX_ERROR` | Bad option, unknown command, wrong number or value of arguments |
| 3 | `LICENSE_ERROR` | The command needs a paid licence, or a feature the licence lacks |
| 4 | `NO_DEVICE` | No device selected, or the device is unknown or stopped |
| 5 | `UNREACHABLE` | The device cannot be reached or did not answer |
| 6 | `AMBIGUOUS` | A name or Id names several devices |

The genyshell process itself only exits with 0, 1, 2 or 5: 0 when every command succeeded, 1 when at least one failed, whatever its own code, 2 for a bad option and 5 when the `-r` device was not reached in time. 3, 4 and 6 are never process exit codes: they only show as the `result` of a command. So read the exit code (0 or 1), then the `result` of each command.

---

## Commands

Arguments in `<>` are required, in `[]` optional. Values of enumerations are case-insensitive.

### Devices

| Command | Description |
|---------|-------------|
| `devices list` | Local devices, with their Id, state and IP; with `-r`, the remote device |
| `devices select <name\|id>` | Select a device by its exact name, or its Id in `devices list`. Not with `-r` |
| `devices refresh` | Reload the device list. Not with `-r` |
| `devices ping` | Check that the selected device answers |
| `devices status` | Android version, battery, GPS, rotation and network of the selected device, in one call (licensed sections only) |

### Battery — feature `BATTERY`

| Command | Description |
|---------|-------------|
| `battery getlevel` / `setlevel <0-100>` | Charge level, in percent |
| `battery getstatus` / `setstatus <charging\|discharging\|notcharging\|full> [0-100]` | State of charge, optionally with the level |
| `battery getmode` / `setmode <manual\|host>` | `host` follows the battery of the host computer; `manual` uses the values set with the commands above |

### GPS — feature `GPS`

| Command | Description |
|---------|-------------|
| `gps setstatus <enabled\|disabled>` / `getstatus` | GPS reception |
| `gps setlocation <latitude> <longitude> [altitude]` | Degrees in [-90; 90] and [-180; 180], altitude in m [-10000; 10000] |
| `gps get` | Status, latitude, longitude, altitude, accuracy and bearing |
| `gps setlatitude`, `setlongitude`, `setaltitude`, `setaccuracy <0-200>`, `setbearing <0-360[>` | One value; each has its `get…` |

Turn GPS reception on with `gps setstatus enabled`. `pause <seconds>` between `gps setlocation` commands of a `-f` file replays a track.

### Network — feature `NET_THROTTLE`

| Command | Description |
|---------|-------------|
| `network setstatus <wifi\|mobile> <enabled\|disabled>` / `getstatus <wifi\|mobile>` | Interface on or off (Android 8+) |
| `network setsignalstrength <wifi\|mobile> <none\|poor\|moderate\|good\|great>` / `getsignalstrength <wifi\|mobile>` | Signal strength (Android 8+) |
| `network setmobileprofile <none\|gsm\|gprs\|edge\|umts\|hsdpa\|lte\|5g>` / `getmobileprofile` | Mobile data profile (Android 8+) |
| `network setprofile <none\|no-data\|gprs\|edge\|3g\|4g\|4g-bad-dns\|4g-high-losses\|wifi>` / `getprofile` | Network profile (Android 7.1 and below) |

### Phone

| Command | Feature | Description |
|---------|---------|-------------|
| `phone call <number>` | `PHONE_CALL` | Incoming call from a number, up to 16 digits |
| `phone sms <number> <text>` | `PHONE_SMS` | Incoming SMS |
| `phone baseband <command>` | `PHONE_BASEBAND` | Raw command to the baseband (modem) |

### Android and device IDs

| Command | Feature | Description |
|---------|---------|-------------|
| `android version` | none | Android version |
| `android getdeviceid` / `setdeviceid <id\|none\|random>` | `PHONE_IMEI` | Device ID / IMEI, up to 32 characters |
| `android getandroidid` / `setandroidid <16 hex digits\|random>` | `ANDROID_ID` | Android ID |

### Rotation and sensors — no licence

| Command | Description |
|---------|-------------|
| `rotation setangle <0-359>` / `getangle` | Device rotation, in degrees |
| `sensors setgyroscope <x> <y> <z>` / `getgyroscope` | Gyroscope, in rad/s |
| `sensors setproximity <0.0-10.0>` / `getproximity` | Proximity, in cm |

### Disk I/O — feature `DISKIO_THROTTLING`

| Command | Description |
|---------|-------------|
| `diskio setreadratelimit <KB/s>` / `getreadratelimit` | Read rate limit; `0` disables it |
| `diskio clearcache` | Clear the disk cache |

### Other

| Command | Description |
|---------|-------------|
| `genymotion version` / `capabilities` | Genymotion version and capabilities of the device |
| `pause <seconds>` | Wait, 0 to 3600 s, decimals allowed |
| `help [family]`, `version`, `exit` | |

There is no `genymotion license` nor `genymotion clearcache`: use `gmtool license info` and `gmtool storage clear --temp`.

---

## Licence

`genyshell` itself needs no licence; each command says what it needs. A licensed command needs a paid licence and, most often, a feature of that licence. Without them it fails with `LICENSE_ERROR` (3). The licence is the one of the Genymotion Desktop account signed in on this machine, also with `-r` on a SaaS instance. `devices list`, `select`, `refresh`, `ping`, `android version`, `genymotion version` and `capabilities`, `rotation` and `sensors` need none. `devices status` needs a paid licence and leaves out the sections the licence lacks.

---

## Examples

```bash
# Low battery, unplugged
genyshell -n "Pixel 7" --format json --stop-on-error \
  -c "battery setmode manual" -c "battery setstatus discharging 5"

# Put the device in Paris, then read it back
genyshell -n "Pixel 7" --format json \
  -c "gps setstatus enabled" -c "gps setlocation 48.8566 2.3522 35" -c "gps get"

# Poor mobile network, no Wi-Fi
genyshell -n "Pixel 7" --format json \
  -c "network setstatus wifi disabled" -c "network setmobileprofile edge" \
  -c "network setsignalstrength mobile poor"

# Incoming SMS
genyshell -n "Pixel 7" --format json -c "phone sms 0612345678 \"Your code is 123456\""

# Landscape
genyshell -n "Pixel 7" --format json -c "rotation setangle 90"

# Replay a GPS track from a file
cat > track.gs <<'EOF'
gps setstatus enabled
gps setlocation 48.8566 2.3522
pause 1.5
gps setlocation 48.8570 2.3530
EOF
genyshell -n "Pixel 7" --format json --stop-on-error -f track.gs

# Everything at once
genyshell -n "Pixel 7" --format json -c "devices status"
```

---

## Troubleshooting

The names below are the `result` of a command; the process then exits with 1 (see [Exit codes](#exit-codes)).

- **`NO_DEVICE` (4)**: the device named by `-n` is unknown or off, or several devices run and none was named. `gmtool admin list --running`, then `-n "<name>"`.
- **`UNREACHABLE` (5)**: the device did not answer within `--timeout`, or it stopped. Check it is on; with `-r`, check the address and the port forward.
- **`LICENSE_ERROR` (3)**: the command needs a paid licence or one of its features: `gmtool license info`.
- **`SYNTAX_ERROR` (2)**: the command or its arguments are wrong; the error suggests the command meant. `genyshell --format json -c help` lists the arguments.
- **A device restarted while genyshell runs** (`-f` with a long file): device commands connect again on their own; a stopped device gives `The virtual device is not running and cannot answer requests`.
