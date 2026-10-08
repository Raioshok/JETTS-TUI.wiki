# Installation

Requirements: Git, and either Linux, macOS, WSL2, or Windows 10/11. Python 3.11–3.13 and Node.js are installed and managed for you by the setup script through `uv`.

**Linux, macOS, or WSL2**

```bash
git clone https://github.com/Raioshok/JETTS-TUI.git
cd JETTS-TUI
bash setup-jetts-tui.sh
```

**Windows (PowerShell)**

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

## Where things live

| What | Linux / macOS | Windows |
| --- | --- | --- |
| Config | `~/.jettstui/config.yaml` | `%LOCALAPPDATA%\jettstui\config.yaml` |
| API keys | `~/.jettstui/.env` | `%LOCALAPPDATA%\jettstui\.env` |
| Sessions, memory, skills, logs | `~/.jettstui/` | `%LOCALAPPDATA%\jettstui\` |
| Profiles | `~/.jettstui/profiles/<name>/` | `%LOCALAPPDATA%\jettstui\profiles\<name>\` |

> **Antivirus note:** if `uv.exe` is quarantined, verify it against its GitHub release attestation (`gh attestation verify <zip> --repo astral-sh/uv`) before restoring it.
