# Private Intranet App Host

A setup recipe for a minimal private intranet: drop HTML files into a folder and serve them over your Tailscale tailnet. No frameworks, no Docker, no public exposure.

```
Browser (tailnet) → Tailscale Serve (HTTPS) → Python http.server (127.0.0.1)
```

## Usage

Copy [PROMPT.md](./PROMPT.md) into an AI coding agent, or follow it yourself. It walks through building the full stack on Linux (systemd) or macOS (launchd):

- Python stdlib HTTP server with file listing and drag-and-drop upload
- Tailscale Serve for tailnet-only HTTPS
- Deploy script for dropping in new HTML apps

This repo is the prompt — not a running product.

## License

MIT — see [LICENSE](./LICENSE).
