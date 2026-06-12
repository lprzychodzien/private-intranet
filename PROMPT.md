# Agent Prompt: Build a Private Intranet App Host

Give this prompt to an AI coding agent to recreate the entire setup from scratch. Human operators can follow the same steps.

This repository is a setup recipe — not a running product.

---

Build a private intranet app host on the target machine. The goal is a minimal system where I can drop standalone HTML files into a directory and they're served instantly at private Tailscale URLs. No frameworks, no Docker, no public exposure.

## Architecture

```
Browser (tailnet) → Tailscale Serve (HTTPS) → Python http.server (HTTP/1.1 on 127.0.0.1:<port>)
```

## Prerequisites

- Tailscale installed, logged in, and connected to a tailnet
- Python 3.9+ (stdlib only — no pip packages)
- `sudo` for `/usr/local/bin/`, service setup, and Tailscale operator configuration
- Linux with systemd, or macOS with launchd
- Not supported: public internet exposure, Tailscale Funnel, Docker, reverse proxies that break HTTP/1.1 (e.g. Caddy on plain HTTP)

See [Tailscale Serve docs](https://tailscale.com/kb/1242/tailscale-serve) for Serve configuration reference.

## Security model

- Tailscale is the only authentication boundary — trust your tailnet ACLs
- Do not enable Tailscale Funnel
- Uploads are available to anyone on the tailnet; filename sanitization must reject `..`, absolute paths, and null bytes (basename only, spaces → underscores)
- Uploaded HTML/JS is served same-origin to the tailnet and executes in other users' browsers — only upload content you trust
- Bind the Python server to `127.0.0.1` only — never `0.0.0.0`

## Requirements

1. **Inspect the target machine** — check OS, Tailscale, and Python. Install Tailscale if missing. Detect the init system (systemd on Linux, launchd on macOS). Determine the Python interpreter path with `which python3` (do not assume `/usr/bin/python3`; on macOS it is often a stub and Homebrew installs to `/opt/homebrew/bin/python3`).

2. **Pick a random high port** (e.g. 8417). Do not use 80, 443, 3000, 8080, or 8000. **Hardcode this port** as a constant at the top of `html-app-server.py` so the server, service unit, and Tailscale Serve command all use the same value.

3. **Create the project directory** at `~/Documents/intranet-app-host/` (default — adjust if the user prefers a different path). This is where all served files live.

4. **Write a Python HTTP server** at `/usr/local/bin/html-app-server.py` that:
   - Binds to `127.0.0.1` only on the chosen port
   - Serves files from the intranet directory
   - Strips `/apps/` prefix from URLs (so `/apps/foo.html` serves `foo.html` from the project directory)
   - Generates a homepage at `/apps/` that lists all files and folders in the project directory dynamically
   - Includes a drag-and-drop file upload form on the homepage that POSTs to `/apps/upload`
   - Handles multipart file uploads (parse manually, no `cgi` module — it's deprecated)
   - 50MB upload limit per file (enforce on request body size)
   - Sanitizes filenames (spaces → underscores, basename only; reject `..`, absolute paths, and null bytes)
   - Redirects back to `/apps/` after upload
   - Logs requests to stdout
   - Uses only Python stdlib — no pip packages

5. **Create a service** to keep the server running (use the interpreter path from step 1 in `ExecStart`/`ProgramArguments`):

   **Linux (systemd)** — `/etc/systemd/system/html-apps.service`:
   - Set `User=` to the current user (a unit in `/etc/systemd/system/` runs as root by default; without `User=` it will not match `tailscale set --operator=$USER`)
   - Set `WorkingDirectory=` to the project directory
   - ExecStart: `<python3-path> /usr/local/bin/html-app-server.py`
   - Restart on failure, 5s delay
   - Enable and start it: `sudo systemctl enable --now html-apps`

   **macOS (launchd)** — `~/Library/LaunchAgents/com.html-apps.server.plist`:
   - Runs as the current user (LaunchAgents are per-user)
   - ProgramArguments: `<python3-path> /usr/local/bin/html-app-server.py`
   - KeepAlive: true
   - Load it: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.html-apps.server.plist`

6. **Create a deploy script** at `/usr/local/bin/deploy-html-app`:
   - Usage: `deploy-html-app <app-name> <html-file>`
   - Validates app-name (lowercase, numbers, hyphens, underscores only)
   - Creates `<app-name>/` in the project directory and copies the HTML file as `index.html`
   - Prints the local path and full Tailscale URL (read hostname from `tailscale status`)

7. **Configure Tailscale Serve**:
   - Set operator: `sudo tailscale set --operator=$USER`
   - Start: `tailscale serve --bg http://127.0.0.1:<port>`
   - Do NOT use Tailscale Funnel

8. **Create a test app** — simple static HTML confirming deploy works (e.g. a page displaying "no") — and deploy it as `test-app`.

9. **Verify**:
   - Get the Tailscale hostname: `tailscale status --json` (DNSName field) or the first line of `tailscale status`
   - `curl http://127.0.0.1:<port>/apps/test-app/` returns the HTML
   - `curl https://<tailscale-hostname>/apps/test-app/` returns the HTML (not empty body)
   - `curl http://127.0.0.1:<port>/apps/` returns the homepage with file list and upload form
   - Confirm the port is bound to localhost only:
     - Linux: `ss -tlnp | grep <port>`
     - macOS: `lsof -iTCP:<port> -sTCP:LISTEN`

10. **Write project files** in the project directory:
    - `README.md` — user-facing: how to deploy, check services, disable Tailscale
    - `SETUP.md` — technical: full architecture, step-by-step recreation, how the server works internally, troubleshooting table
    - `LICENSE` — MIT

11. **Optional — version control:** Init git in the project directory, commit everything. If the user wants a remote, create a private GitHub repo and push (requires `gh` CLI and auth).

## Critical gotchas

- **Do NOT use Caddy.** Caddy on plain HTTP rejects HTTP/2, but Tailscale Serve proxies via HTTP/2. This causes empty response bodies (`content-length: 0`). Python's http.server is HTTP/1.1-only and works perfectly.
- **Use the full URL for Tailscale Serve:** `tailscale serve --bg http://127.0.0.1:<port>` — not just the port number.
- **Bind to 127.0.0.1 only.** Verify the port is not exposed on `0.0.0.0` or `*` (see verify step above).
- **No hot reload for the Python server.** After code changes, restart the service (`sudo systemctl restart html-apps` on Linux, or `launchctl kickstart -k gui/$(id -u)/com.html-apps.server` on macOS).
- **The homepage and upload form are generated server-side** in the Python code, not as static HTML files in the project directory.
- **Keep the port in one place.** The constant in `html-app-server.py` is the source of truth — systemd/launchd and Tailscale Serve must match it.

## Constraints

- No Docker
- No Caddy
- No frameworks (Flask, FastAPI, etc.)
- No pip packages — stdlib only
- No public internet exposure — HTTPS is tailnet-only via Tailscale Serve
- No Tailscale Funnel
- No database
- No authentication beyond Tailscale
- Keep it boring, inspectable, minimal
