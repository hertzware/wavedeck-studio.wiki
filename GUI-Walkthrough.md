# GUI Walkthrough

A quick tour of the **WaveDeck Studio** interface across **Edit Mode**, the **Templates Carousel**, and **Focus Mode**.

---

## 1. Main Workspace (Edit Mode)

![WaveDeck Studio Edit Mode Workspace](./images/gui-workspace.png)

1. **Templates** — Opens the visual Templates Carousel (see section 2 below) to start blank or load one of the 13 built-in hardware protocol and CSR templates. The pill beside it (`WaveJSON` or `CSR BitField`) auto-detects the current document type.
2. **Theme Switcher (`Light | Dark | Classic`)** — Switches both the diagram palette and the editor theme between Studio Light, Studio Dark, and Classic WaveDrom.
3. **Focus & Export Menu**
   - **Focus** (`Ctrl / Cmd + \`) hides the top bar and editor for full-canvas viewing.
   - **Export ▾** contains **Download SVG** (`Ctrl / Cmd + E`), **Download 2× PNG**, **Copy SVG Markup**, **Copy Strict WaveDrom (100%)**, and **Copy Share Link** (`#wd=...`).
4. **JSON5 Editor** — Supports comments, trailing commas, single quotes, unquoted/numeric keys, and hex numbers. Highlights WaveDrom `wave` strings in tinted pills, marks syntax errors directly on the offending line, and includes **Format** and **Strictify** buttons in the header. Drag the center divider to resize the split pane.
5. **Quick-Insert Snippet Bar** — One-click buttons to append a valid `+ Signal`, `+ Phase`, `+ 0-Gap`, `+ Info Card`, `+ Edge`, or `+ CSR Field` directly into the active JSON5 document without breaking syntax.
6. **Interactive Blueprint Canvas** — Drag to pan and scroll vertically to zoom (horizontal thumb-wheel scroll is ignored). Hover over a waveform to snap a cycle crosshair and read live signal values. **Double-click** any title, subtitle, group banner, card title, or card body to edit it directly on the canvas while preserving JSON5 comments; hover an info card to cycle its accent color or delete it.
7. **Status, Spec Tests & GitHub** — Displays signal/cycle (or CSR bit/field) dimensions and switches to a live cycle readout while hovering the waveform. Click **`50/50 Spec`** to run the built-in WaveDrom compatibility suite in the browser, or **GitHub** to open the source repository.
8. **View & Zoom HUD** — Click **View** to toggle the vertical cycle grid, sloped `t_cq` transitions, clock edge arrows, and hover cycle crosshair. Use `−`, `+`, **Fit**, and **1:1** to control zoom.

---

## 2. Visual Templates Carousel

![WaveDeck Studio Templates Carousel](./images/gui-templates.png)

1. **Category Filters** — Filter templates by `All`, `Starter`, `Protocols` (AXI4, APB4, AHB-Lite, ARM Q/P-Channel), `RISC-V` (3-Stage Pipeline, PLIC), `High-Speed I/O` (PCIe Gen4), `CDC & Bugs` (Audio Frame Loss), `WaveDrom Standard`, and `CSR / BitFields`.
2. **Start Blank** — Loads a minimal `CLK` + `SIG` WaveJSON starter to build a new diagram from scratch.
3. **Live SVG Preview Cards** — Every template renders a live SVG thumbnail in your currently selected theme. Click any card to load it into the editor and canvas.
4. **Carousel Navigation** — Scroll horizontally with the `‹` / `›` buttons, trackpad/mouse, or keyboard `←` / `→` arrow keys. Press `Esc` to close.

---

## 3. Focus Mode (Presentation View)

![WaveDeck Studio Focus Mode](./images/gui-focus.png)

1. **Floating Top Bar** — Replaces the full header and editor with a centered glass bar: click **Show Editor** (or press `Esc` / `Ctrl + \`) to return to Edit Mode, switch themes (`Light | Dark | Classic`), or export directly to **SVG** or **2× PNG**.
2. **Read-Only Presentation Canvas** — Locks on-canvas inline editing and hides the blueprint registration ticks so the diagram sits cleanly on a soft radial background for reviews, screenshots, and slides.
3. **View & Zoom Controls** — Same display toggles and zoom controls remain available in the bottom-right corner.
