# ARGUS

Built by Arghya Sikdar

Download link: https://argusproxy.vercel.app/

ARGUS is an interactive, SSL/TLS-capable cybersecurity proxy for inspecting,
capturing, replaying, and modifying HTTP/1, HTTP/2, WebSocket, TCP, UDP, and DNS
traffic.

ARGUS keeps the mature proxy engine and workflows developers expect while
presenting a clean, modern interface for day-to-day traffic analysis.

## Tools

- `argus` opens the interactive console interface.
- `argusweb` opens the browser-based capture interface.
- `argusdump` runs the command-line capture and replay interface.

Compatibility entry points for existing automation are still present so current
scripts continue to work.

## Install And Run

```bash
uv sync
uv run argus --version
uv run argusweb
```

For direct command-line capture:

```bash
uv run argusdump -w flows.argus
```

## Development

```bash
uv run pytest
cd web
npm install
npm run ci-build-release
```

## Brand

ARGUS is built by Arghya Sikdar. User-facing application surfaces, web UI,
onboarding pages, and documentation should use the ARGUS name and the brand line
above.
