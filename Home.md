# WaveDeck Studio Wiki

**WaveDeck Studio** is a browser-based timing waveform and CSR bitfield editor compatible with WaveDrom JSON. It runs as static files with no build step or runtime dependencies.

- **Live app:** https://wavedeck.hertzware.dev/
- **Repository:** https://github.com/hertzware/wavedeck-studio

## Documentation

| Page | Contents |
| :--- | :--- |
| [[GUI Walkthrough\|GUI-Walkthrough]] | Annotated tour of Edit Mode, Templates Carousel, and Focus Mode |
| [[WaveJSON Reference\|WaveJSON-Reference]] | Wave tokens, clocks, buses, `period`/`phase`, groups, `head`/`foot`, `node`/`edge` |
| [[CSR BitField Reference\|CSR-BitField-Reference]] | WaveDrom `reg` fields, multi-lane layouts, `attr`, `type`, `rotate`, endianness |
| [[Studio Extensions\|Studio-Extensions]] | Optional `studio` annotations (`phases`, `seams`, `cards`, `dir`, `fills`, `markers`) and strict export |
| [[CLI, MCP & Agent Skill\|CLI-MCP-and-Agent-Skill]] | Using `wavedeck` CLI, `mcp/server.mjs`, and `SKILL.md` in Antigravity, Claude Code, Codex, and Cursor |
| [[Architecture & Testing\|Architecture-and-Testing]] | File layout, zero-dependency design, and running the 50-test suite |

## Quick Start

Serve the repository locally with any static HTTP server:

```bash
python3 -m http.server 8088
```

Open `http://localhost:8088/` in your browser.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl / Cmd + \` | Toggle Focus mode |
| `Ctrl / Cmd + E` | Download `.svg` |
| `Esc` | Close open modal/popover or exit Focus mode |
| `←` / `→` | Scroll templates when the gallery is open |
| Double-click canvas label | Edit title, subtitle, group header, or info card text in place |
