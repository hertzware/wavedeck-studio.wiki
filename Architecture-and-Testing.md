# Architecture & Testing

WaveDeck Studio is written as plain ES modules with zero external runtime dependencies and no bundler. The same parser and SVG rendering engines power the web app, CLI, MCP server, and CI test runner.

## Directory Layout

```text
├── index.html                 # App layout and modals
├── styles.css                 # Light/Dark UI, Blueprint edit canvas, Ambient Focus canvas
├── favicon.svg                # Brand icon
├── bin/
│   └── wavedeck.mjs           # CLI entrypoint
├── mcp/
│   └── server.mjs             # stdio JSON-RPC MCP server
├── skills/wavedeck/
│   └── SKILL.md               # Cross-agent skill definition
├── src/
│   ├── app.js                 # UI wiring and state management
│   ├── parser/
│   │   ├── json5.js           # JSON5 parser + strict WaveDrom serializer
│   │   ├── patcher.js         # Comment-preserving string patcher + SVG attribute stripper
│   │   ├── schema.js          # Self-describing WaveJSON / CSR / studio schema registry
│   │   └── validate.js        # Semantic validator, truth-table/CSR inspector & share-URL builder
│   ├── engine/
│   │   ├── themes.js          # Studio Light, Studio Dark, Classic WaveDrom palettes
│   │   ├── waveEngine.js      # WaveJSON -> SVG renderer
│   │   └── csrEngine.js       # BitField (reg) -> SVG renderer
│   ├── ui/
│   │   ├── syntax.js          # JSON5 syntax highlighter
│   │   ├── gallery.js         # Visual Templates Carousel with lazy SVG cache
│   │   ├── exporter.js        # SVG, 2x PNG, Strict JSON & #wd= URL share helpers
│   │   └── inlineEdit.js      # On-canvas text editing and card quick-actions
│   └── data/
│       └── templates.js       # Built-in protocol, RISC-V, PCIe, CDC & CSR templates
└── tests/
    ├── suite.js               # 50-test WaveDrom compatibility, geometry & CLI/MCP test suite
    └── run-cli.mjs            # Headless Node.js CI runner
```

## Running Tests

- **In-browser**: Click the **`50/50 Spec`** pill in the bottom-left corner of the studio.
- **Headless CLI / CI (Node 20+)**:
  ```bash
  node tests/run-cli.mjs
  ```

GitHub Actions (`.github/workflows/deploy.yml`) runs `node tests/run-cli.mjs` automatically on every push to `main` and every pull request.
