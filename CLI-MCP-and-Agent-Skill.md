# CLI, MCP & Agent Skill

WaveDeck ships with a zero-dependency Node.js CLI, a standard `stdio` MCP server, and a cross-agent `SKILL.md` for **Antigravity**, **Claude Code**, **Codex**, and **Cursor**.

## 1. CLI (Node 20+)

```bash
# Query the live schema (all, wavejson, csr, or studio)
node bin/wavedeck.mjs schema studio

# List built-in templates or dump one to a file
node bin/wavedeck.mjs templates
node bin/wavedeck.mjs templates axi4-b2b-read > axi4.json5

# Inspect cycle-by-cycle truth table (WaveJSON) or bit-range map (CSR) + warnings
node bin/wavedeck.mjs inspect axi4.json5

# Validate syntax and warnings (JSON output, non-zero exit on error)
node bin/wavedeck.mjs validate axi4.json5

# Render to a standalone SVG
node bin/wavedeck.mjs render axi4.json5 -o axi4.svg --theme studio-light

# Generate a live https://wavedeck.hertzware.dev/#wd=... link
node bin/wavedeck.mjs link axi4.json5

# Export strict standard WaveDrom JSON
node bin/wavedeck.mjs strict axi4.json5 -o strict.json
```

All commands accept `-` to read JSON5 from `stdin`.

## 2. MCP Server (`stdio` JSON-RPC)

Register `mcp/server.mjs` in your client's MCP configuration:

```json
{
  "mcpServers": {
    "wavedeck": {
      "command": "node",
      "args": ["/path/to/wavedeck-studio/mcp/server.mjs"]
    }
  }
}
```

### Exposed MCP Tools
- `get_schema({ topic })` — returns the live schema for `wavejson`, `csr`, `studio`, or `all`.
- `validate_diagram({ json5 })` — validates syntax, reports timing/CSR warnings, and returns a cycle truth table (WaveJSON) or bit-range map (CSR) so the agent can verify alignment without parsing SVG XML.
- `render_diagram({ json5, output_path, theme, show_grid, tcq_slope, strict })` — writes a clean standalone `.svg` and returns `{ width, height, warnings, share_url }`.
- `list_templates({ category })` / `get_template({ id })` — access all 14 built-in templates.
- `to_strict_wavedrom({ json5 })` — returns standard WaveDrom JSON.

## 3. Agent Skill (`SKILL.md`)

Install across Antigravity, Claude Code, Codex, and Cursor using [skills.sh](https://skills.sh):

```bash
npx skills add hertzware/wavedeck-studio
```

Or copy `skills/wavedeck/SKILL.md` into your agent's skills directory:
- Antigravity: `~/.gemini/antigravity/skills/wavedeck/SKILL.md`
- Claude Code: `~/.claude/skills/wavedeck/SKILL.md`
- Codex: `~/.codex/skills/wavedeck/SKILL.md`
