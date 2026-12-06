# CSR BitField Reference

WaveDeck renders WaveDrom BitField (`reg`) JSON for single-register and multi-lane CSR layouts.

## Minimal Example

```json5
{
  reg: [
    { bits: 1, name: 'EN',        attr: ['RW', '0x1'], type: 3 },
    { bits: 1, name: 'START',     attr: ['WO', '0x0'], type: 3 },
    { bits: 2, name: 'MODE',      attr: ['RW', '0x0'], type: 3 },
    { bits: 4,                    attr: 'RSVD' },
    { bits: 4, name: 'BURST_LEN', attr: ['RW', '0x3'], type: 5 },
    { bits: 4, name: 'FIFO_LVL',  attr: ['RO', '0x0'], type: 4 },
    { bits: 8, name: 'DST_ID',    attr: ['RW', '0x00'], type: 3 },
    { bits: 1, name: 'DONE',      attr: 'W1C',         type: 2 },
    { bits: 1, name: 'ERR',       attr: 'W1C',         type: 1 },
    { bits: 6,                    attr: 'RSVD' },
  ],
  config: { bits: 32, lanes: 1, hspace: 1020 },
}
```

## Field Properties (`reg` array, LSB-first)

| Property | Type | Description |
| :--- | :--- | :--- |
| `bits` | `number` | Bit width of the field (required). |
| `name` | `string` | Field name. Omit or leave empty to render a hatched reserved (`RSVD`) field. |
| `attr` | `string \| string[]` | Access/reset labels rendered beneath the field (e.g. `'RW'`, `['W1C', '0x0']`). |
| `type` | `0..7 \| string` | Color slot (`0`=slate, `1`=red, `2`=amber, `3`=blue, `4`=teal, `5`=violet, `6`=green, `7`=rose) or named color. |
| `rotate` | `number` | Explicit label rotation in degrees (e.g. `-90`). Narrow 1-bit fields auto-rotate when needed. |

## Layout Options (`config`)

| Option | Default | Description |
| :--- | :--- | :--- |
| `bits` | sum of `reg` | Total register width (e.g. `32`, `64`). |
| `lanes` | `1` (or `2` if >32b) | Number of horizontal lanes. Fields spanning a lane boundary split automatically. |
| `hspace` | auto | Horizontal lane width in pixels. |
| `compact` | `false` | Tighter vertical spacing. |
| `hflip` | `false` | Flip bit order horizontally (LSB on left instead of MSB on left). |
| `vflip` | `false` | Flip lane order top-to-bottom. |
| `bigendian` | `false` | Number bits from MSB=0 instead of LSB=0. |
| `fontsize` | `12` | Base label font size in pixels. |
