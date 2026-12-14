# gmtool Installation & Setup

gmtool is bundled with Genymotion Desktop.

## Linux

```bash
# Download from https://www.genymotion.com/product-desktop/
chmod +x genymotion-*.bin && ./genymotion-*.bin

# Add to PATH (current session):
export PATH="$PATH:/opt/genymobile/genymotion"

# Add to PATH permanently — append to ~/.bashrc or ~/.zshrc:
echo 'export PATH="$PATH:/opt/genymobile/genymotion"' >> ~/.bashrc
```

## macOS

```bash
# Download the .dmg from https://www.genymotion.com/product-desktop/
# Drag Genymotion into Applications, then add to PATH:
export PATH="$PATH:/Applications/Genymotion.app/Contents/MacOS"

# Permanently:
echo 'export PATH="$PATH:/Applications/Genymotion.app/Contents/MacOS"' >> ~/.zshrc
```

## Windows (PowerShell)

```powershell
# Download and run the .exe installer from https://www.genymotion.com/product-desktop/
# gmtool.exe will be in: C:\Program Files\Genymobile\Genymotion

# Add to PATH for current session:
$env:PATH += ";C:\Program Files\Genymobile\Genymotion"

# Add to PATH permanently (run as Administrator):
[Environment]::SetEnvironmentVariable(
  "PATH",
  $env:PATH + ";C:\Program Files\Genymobile\Genymotion",
  "Machine"
)
```

---

## Verify installation

```bash
gmtool version        # Version  : 3.12.0 or later (a "version" key if output-format is json): the skill does not support older versions
```

`genyshell`, the Genymotion Shell, is installed in the same directory on Linux and Windows. On macOS it is in its own bundle, which the `PATH` line above does not cover:

```bash
export PATH="$PATH:/Applications/Genymotion Shell.app/Contents/MacOS"
```

---

## Post-install configuration

Sign in to the Genymotion account. **The user runs this in their own terminal**: `gmtool` prompts for the password without echo. Never put the password on the command line, and never ask for it in the chat.

```bash
gmtool auth login <your_email>
```

In a script or CI job where a human has set the variables, pipe the password instead:

```bash
printf '%s\n' "$GENYMOTION_PASSWORD" | gmtool auth login "$GENYMOTION_EMAIL"
```

Then register the licence key if the account has none, and check everything:

```bash
gmtool license register <your_licence_key>
gmtool doctor         # account, licence, hypervisor, ADB, network; exit code 20 when a check fails
```

Optional, and the user's own choice: `gmtool config set output-format json` makes JSON the default output of `gmtool` and `genyshell`. The key is persistent and user-wide, so it changes the output of every script of this user on the machine. The skill does not need it: an agent always passes `--format json` and never sets this key.

> **Note**: `admin list`, `admin start`, `admin stop` and `admin wait` need no licence; creating devices and the `device` commands do. Exit code 14 (`LICENSE_REQUIRED`) or 9 (`NO_ACTIVATED_LICENSE`): run `gmtool doctor --auth --license` to see what is missing.
