# Studio Extensions

WaveDeck supports optional visual annotations under `studio` and on individual signals. Everything documented on this page is **optional** and automatically removed when you click **Strictify** / **Copy Strict WaveDrom** or run `wavedeck strict`.

## Named Colors

All `color` and `accent` fields accept:
`blue`, `teal`, `amber`, `violet`, `indigo`, `rose`, `green`, `sky`, `red`, `slate`.

## Top-Level `studio` Object

```json5
{
  studio: {
    title: 'AXI4 Back-to-Back Read Transactions',
    subtitle: 'Two pipelined 4-beat INCR read bursts',
    phases: [
      { start: 1, end: 2, label: 'Tx 1 AR', color: 'blue', tintRows: [1, 6] },
      { start: 2, end: 3, label: 'Tx 2 AR', color: 'teal', tintRows: [1, 6] },
    ],
    seams: [
      { cycle: 2, label: '0-gap' },
      { cycle: 8, label: '0-gap', color: 'indigo' },
    ],
    cards: [
      {
        title: '1. Back-to-Back AR Issue (T2, T3)',
        color: 'blue',
        lines: [
          'ARVALID stays high across T1–T3 while ARREADY = 1.',
          'Tx 2 address transfers 1 cycle after Tx 1.',
        ],
      },
    ],
  },
}
```

- **`phases`**: Draws span brackets above the clock axis from cycle `start` to `end`. Optional `tintRows: [firstSignalIdx, lastSignalIdx]` adds a light background tint across those signal rows.
- **`seams`**: Draws a dashed vertical transition line at `cycle` with a small label pill above the axis.
- **`cards`**: Draws footer note cards with automatic word-wrapping and multi-row layout (1 row for 1–3 cards, 2×2 grid for 4 cards, 3+N rows for 5+ cards).

## Per-Signal Extensions

```json5
{
  name: 'ARVALID',
  dir: 'M->S',                                   // 'M->S' or 'S->M' direction badge
  accent: 'amber',                               // tints signal name and 1-bit trace
  wave: '01.0.........',
  fills: { 1: 'blue', 2: 'teal' },               // shades under 1-bit HIGH cycles
  markers: [{ cycle: 2, color: 'blue' }],        // handshake dots on rising clock edges
}
```

## Strict WaveDrom Interop

Use **Export → Copy Strict WaveDrom** (or `node bin/wavedeck.mjs strict file.json5`) to strip `studio`, `dir`, `accent`, `fills`, and `markers` and produce standard WaveDrom JSON compatible with `wavedrom.com`.
