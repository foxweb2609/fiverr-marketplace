# Fiverr Marketplace (personal)

A tiny Claude plugin marketplace that installs the **official Fiverr MCP connector**
(`https://mcp.fiverr.com/mcp`) as a plugin.

## Structure

```
.claude-plugin/marketplace.json        <- marketplace manifest
plugins/fiverr/.claude-plugin/plugin.json
plugins/fiverr/.mcp.json               <- connector definition (HTTP, mcp.fiverr.com)
```

## How to use it

1. Create a new **public** GitHub repository, e.g. `SINA/fiverr-marketplace`.
2. Upload every file in this folder to the repo root, keeping the folder structure
   (the `.claude-plugin` and `.mcp.json` files/folders must stay as they are).
3. In the Claude desktop app: Plugins -> Add -> Add marketplace -> enter
   `SINA/fiverr-marketplace` (or the full repo URL) -> Sync.
4. Open the `fiverr` plugin -> Connectors tab -> Connect.
5. When you ask for something that needs your Fiverr account (messages, brief,
   checkout), Fiverr shows its own sign-in page; log in and accept the consent.
   Searching freelancers/gigs works without signing in.

## Notes

- Only the official Fiverr endpoint is used: `https://mcp.fiverr.com/mcp`.
- If adding the marketplace fails with a network error, allow GitHub in
  Setup -> Capabilities -> General restrictions -> Allowed egress hosts:
  `github.com`, `*.github.com`, `*.githubusercontent.com`, and `mcp.fiverr.com`.
