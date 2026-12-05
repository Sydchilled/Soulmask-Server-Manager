# AGENTS.md - Soulmask Server Manager

Browser panel for Soulmask dedicated servers on Windows and Linux.

## Layout
- `server.js` - Node.js backend
- `index.html` - web page
- `start.bat`, `stop.bat` - Windows launchers
- `ChillWithSyd-Setup-*-Linux.sh` - Linux installer

## Commands
- Run: `node server.js` (port 3000, or set `CWS_PORT`)
- Syntax check: `node --check server.js`

## Rules
- No `package.json` here; do not add dependencies without asking.
- Must keep working on both Windows and Linux.
- Never delete or overwrite `servers.json` or `backups/`.
- UK English in text and docs.
- One issue per task. Keep changes small.
- No Co-Authored-By lines or AI credits in commits.
