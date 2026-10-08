# Plugins & MCP

## Plugins

Plugins add tools, lifecycle hooks, CLI commands, dashboard pages, model providers, messaging platforms, memory backends, and image/video generators.

```bash
jettstui plugins list
jettstui plugins install owner/repo        # or a full git URL
jettstui plugins enable | disable | update | remove <name>
```

Write your own in `~/.jettstui/plugins/<name>/` with a `plugin.yaml` and an `__init__.py` exposing `register(ctx)`.

## MCP servers

```bash
jettstui mcp                      # interactive picker with the catalog
jettstui mcp catalog
jettstui mcp install blender
jettstui mcp add <name> --command uvx --args some-mcp-server
jettstui mcp add <name> --url https://example.com/mcp
jettstui mcp list | test | configure | login | remove
jettstui mcp serve                # expose JettsTUI itself as an MCP server
```
