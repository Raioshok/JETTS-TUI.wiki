# Installation

Requirements: Git, and either Linux, macOS, WSL2, or Windows 10/11. Python 3.11–3.13 and Node.js are installed and managed for you by the setup script through `uv`.

**Linux, macOS, or WSL2**

```bash
git clone https://github.com/Raioshok/JETTS-TUI.git
cd JETTS-TUI
bash setup-jetts-tui.sh
```

**Windows (PowerShell) — one-line installer**

```powershell
iex (irm https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/scripts/install.ps1)
```

This installs JettsTUI into `%LOCALAPPDATA%\jettstui`, builds the desktop app, and adds **JettsTUI** to the Start menu (so Windows search finds it) and to your Desktop. If the desktop build fails (for example because the desktop app is open and its files are locked), the CLI install still completes; build it later with `jettstui desktop`. To skip the desktop app, download `install.ps1` and run `.\install.ps1 -NoDesktop`.

**Windows (PowerShell) — from a clone**

```powershell
git clone https://github.com/Raioshok/JETTS-TUI.git
cd JETTS-TUI
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup-jetts-tui.ps1
```

The setup script creates a virtual environment with [`uv`](https://github.com/astral-sh/uv), puts `jettstui` (and the `jetts-tui` alias) on your `PATH`, syncs the bundled skills, and opens the provider wizard. Pass `--skip-setup` (`-SkipSetup`) to postpone the wizard or `--recreate` (`-Recreate`) to rebuild the environment.

## Setup script options

| Linux / macOS | Windows | Effect |
| --- | --- | --- |
| `--skip-setup` | `-SkipSetup` | Install without running the setup wizard |
| `--recreate` | `-Recreate` | Delete and rebuild the virtual environment |

## Windows installer options (`install.ps1`)

| Option | Effect |
| --- | --- |
| *(none)* | Full install, including the desktop app and its Start menu / Desktop shortcuts |
| `-NoDesktop` | Skip the desktop app |
| `-IncludeDesktop` | Always build the desktop app, and fail the install if that build fails |
| `-Branch <name>` | Install a branch other than `main` |

## Other installs

- **Docker** — see [Docker](Docker).
- **Nix** — the repository is a flake ([guide](https://github.com/Raioshok/JETTS-TUI/blob/main/docs/getting-started/nix-setup.md)).
- **Termux (Android)** — [guide](https://github.com/Raioshok/JETTS-TUI/blob/main/docs/getting-started/termux.md).
- **From source for development** — `bash setup-jetts-tui.sh --skip-setup` then `uv pip install -e ".[all,dev]"`.

## Updating and uninstalling

```bash
jettstui update           # pull the latest version and re-sync dependencies and skills
jettstui version          # show the installed version
jettstui uninstall        # remove JettsTUI (your ~/.jettstui data is kept unless you choose otherwise)
```

`jettstui update` always updates against `main`. An install that is on another branch is switched to `main` and stays there, and the update installs its dependencies and builds even if `main` has nothing newer to pull. On Windows, close the desktop app first: its backend keeps files locked, and the updater stops with a message naming the process.

Installs made before this fix could fail with `'origin/main' is not a commit`, or keep reporting "Already up to date" while still on an old branch. Fix them once from the install folder:

```powershell
cd $env:LOCALAPPDATA\jettstui\jettstui
git fetch origin +refs/heads/main:refs/remotes/origin/main
git checkout -B main origin/main
jettstui update
```

## Where things live

| What | Linux / macOS | Windows |
| --- | --- | --- |
| Config | `~/.jettstui/config.yaml` | `%LOCALAPPDATA%\jettstui\config.yaml` |
| API keys | `~/.jettstui/.env` | `%LOCALAPPDATA%\jettstui\.env` |
| Sessions, memory, skills, logs | `~/.jettstui/` | `%LOCALAPPDATA%\jettstui\` |
| Profiles | `~/.jettstui/profiles/<name>/` | `%LOCALAPPDATA%\jettstui\profiles\<name>\` |

> **Antivirus note:** if `uv.exe` is quarantined, verify it against its GitHub release attestation (`gh attestation verify <zip> --repo astral-sh/uv`) before restoring it.
