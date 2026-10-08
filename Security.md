# Security

| Control | How |
| --- | --- |
| Dangerous-command approval | On by default; answer in the prompt, or `/approve` / `/deny` on messaging. `--yolo` skips it for one run. |
| Approval allowlist suggestions | `jettstui approvals suggest` |
| Egress firewall with credential injection | `jettstui egress setup|start|status` |
| External secret managers | `jettstui secrets bitwarden|onepassword` |
| Supply-chain audit (OSV.dev) | `jettstui security audit` |
| Restricted runs | `--safe-mode`, `--ignore-user-config`, `--ignore-rules`, the `safe` toolset |
| Messaging user authorization | `jettstui pairing` and per-platform allowlists |
| Sandboxed execution | Docker, Modal, Daytona, Singularity, or SSH terminal backends |
| Shell hooks consent | Hooks must be approved once (`--accept-hooks` to pre-approve) |

Keep API keys in `.env` only; everything else belongs in `config.yaml`. Report vulnerabilities as described in [SECURITY.md](https://github.com/Raioshok/JETTS-TUI/blob/main/SECURITY.md).
