# Docker

```bash
git clone https://github.com/Raioshok/JETTS-TUI.git
cd JETTS-TUI
docker compose up -d       # builds jetts-tui:local and starts the gateway + dashboard services
```

Or use the published image directly — run the setup wizard once, then start the gateway:

```bash
mkdir -p ~/.jettstui
docker run -it --rm -v ~/.jettstui:/opt/data ghcr.io/raioshok/jetts-tui setup
docker run -d --name jettstui -v ~/.jettstui:/opt/data ghcr.io/raioshok/jetts-tui gateway run
```

Windows hosts can use `docker-compose.windows.yml`. See [docs/user-guide/docker.md](https://github.com/Raioshok/JETTS-TUI/blob/main/docs/user-guide/docker.md) for every option.

Mount `~/.jettstui` (or a profile directory) at `/opt/data` so config, keys, memory, and sessions survive container rebuilds. The Docker terminal backend (`terminal.backend: docker`) is separate: it runs the agent's commands in a sandbox container while JettsTUI itself runs on the host.
