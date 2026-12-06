# WaveJSON Reference

WaveDeck implements the WaveDrom WaveJSON format with JSON5 input support (line/block comments, trailing commas, single quotes, unquoted keys, and hex numbers).

## Wave Characters

| Category | Characters | Meaning |
| :--- | :--- | :--- |
| **Clocks** | `p`, `P`, `n`, `N` | Positive/negative edge clock; uppercase adds edge arrows |
| **1-bit levels** | `0`, `1`, `l`, `L`, `h`, `H` | Low/high logic levels; `H`/`L` add edge arrows |
| **Weak / Hi-Z** | `u`, `d`, `z` | Weak pull-up (dashed high), weak pull-down (dashed low), high-impedance |
| **Unknown** | `x` | Unknown / don't-care (diagonal hatch) |
| **Data buses** | `=`, `2`–`9` | Beveled data bus segments; `2`–`9` select color slots |
| **Repeat / Gap** | `.`, `\|` | `.` extends previous state; `\|` extends state and draws a break symbol |

### Color Slots (`=` and `2`–`9`)

| Token | Studio Light / Dark Color |
| :---: | :--- |
| `=` | Slate (default) |
| `2` | Amber |
| `3` | Blue |
| `4` | Teal |
| `5` | Violet |
| `6` | Rose |
| `7` | Green |
| `8` | Sky |
| `9` | Red |

## Signal Properties

```json5
{
  name: 'RDATA[31:0]',
  wave: 'x...33334444x',
  data: ['D1[0]', 'D1[1]', 'D1[2]', 'D1[3]', 'D2[0]', 'D2[1]', 'D2[2]', 'D2[3]'],
  period: 1,      // optional: 0.5 for 2x clock, 2 for half-rate
  phase: 0,       // optional: shift waveform left (+) or right (-) in cycles
  node: '....a...b....', // optional: single-char anchors referenced by `edge`
}
```

- `data` accepts either an array of strings or a space-separated string (`"D0 D1 D2"`).
- Empty `{}` entries in `signal` render vertical spacers.
- Nested arrays `['GROUP NAME', { ... }, { ... }]` render group banners.

## `head`, `foot`, and `config`

```json5
{
  head: { text: 'SPI Mode 0', tick: 0, every: 1 },
  foot: { text: 'Sampled on rising SCLK', tock: 0 },
  config: { hscale: 1.15, skin: 'studio-light' }, // 'studio-light' | 'studio-dark' | 'classic'
}
```

- `head.text` and `foot.text` accept plain strings or WaveDrom JsonML arrays (`['tspan', 'Title']`).
- `tick` labels rising clock edges; `tock` labels cycle centers.

## `node` and `edge`

Define single-character anchors in `node` and connect them in `edge`:

```json5
edge: [
  'a~>b Setup',
  'c-|d Hold',
  'a<->b Active Frame',
]
```

Supported edge operators: `-`, `->`, `<-`, `<->`, `~`, `~>`, `<~`, `<~>`, `-|`, `-|>`, `|-`, `|->`, `<|-`, `<-|`, `-|-`, `+`.

Same-row edges automatically arch above the row so bus labels stay readable. Cross-row curves anchor at the bottom/top edge of the source row so lines do not cut through bus text.
