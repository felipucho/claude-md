# Tool setup details

Moved out of CLAUDE.md to keep the always-loaded context small. Read only when the task needs it.

## agent-desktop (desktop GUI automation)
- Missing CLI: `npm install -g agent-desktop`, then `agent-desktop status`.
- Missing skill: `npx skills add vercel-labs/agent-desktop --skill agent-desktop --skill agent-desktop-windows -g -y`, then merge the Windows SKILL.md and `references/` into `agent-desktop` and remove the Windows skill. `npx skills update` undoes the merge.
- Overlay: the renderer checks the exe name. Copy `%APPDATA%\npm\node_modules\agent-desktop\bin\agent-desktop-win32-x64.exe` to `agent-desktop.exe` in that folder (redo after every npm reinstall).

## Voice / TTS (ElevenLabs)
- Skill `text-to-speech` (elevenlabs/skills).
- Key in user env `ELEVENLABS_API_KEY` (read it with `[Environment]::GetEnvironmentVariable(..., "User")`; never print it).
- His defaults: voice Mauricio `94zOad0g7T7K4oa7zhDq` (latam), `eleven_v4`, stability 0.4, similarity 0.8; direct tone with audio tags (e.g. `[confident]`, `[smiling]` on the closing line).
- Before generating, check his latest item in `/v1/history` in case he changed them.

## paper-search (academic papers)
- CLI from `openags/paper-search-mcp` (MIT), used instead of its MCP server: nothing to enable. Pinned to commit `cab1b5c` (v0.1.4), code reviewed 2026-12-26.
- Exe: `~/.local/share/paper-search/venv/Scripts/paper-search.exe`. Skill: `~/.claude/skills/paper-search/SKILL.md`.
- Reinstall: `python -m venv ~/.local/share/paper-search/venv`, then with that venv's Python `-m pip install "git+https://github.com/openags/paper-search-mcp@cab1b5cc276a0cd004a0044003926a6440088049"`.
- Set `PYTHONUTF8=1` (reading fails with a `charmap` error without it). `read pmc` / `read europepmc` failed: read PMC articles from `https://www.ebi.ac.uk/europepmc/webservices/rest/<PMCID>/fullTextXML`.
- Sci-Hub stays off: pirated copies, and that module disables TLS checks.
- Unpaywall is off: it needs a contact email. Ask him before setting one.
