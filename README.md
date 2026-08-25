# bdy-to-zpl

A small browser tool to **visualize Brady `.bdy` label files** and **convert them to ZPL** — no install, no build step, no server. It's a single `index.html` file; open it in any browser and it works.

Think of it as a quick way to get a first look at what a Brady label design contains, and a starting point for turning it into ZPL you can check in [Labelary](http://labelary.com/viewer.html) or send to a Zebra-compatible printer.

## Why

Brady's `.bdy` label command format has no public spec and no easy way to preview a file without Brady's own software. This tool parses the plain-text `.bdy` commands (`T` text fields, `B` barcodes, `G` graphics/dividers, `S` label size, etc.) directly and renders them, plus generates a best-effort ZPL translation.

## Features

- **`.bdy` → ZPL tab**
  - Paste or load a `.bdy` file, get an immediate visual preview built directly from its own coordinates (the most trustworthy view of the original design).
  - Generates ZPL from the same data, with adjustable scale/offset/page-size calibration.
  - Preserves barcode types (`code39` → `^B3`, `code128` → `^BC`, `PDF417` → `^B7`) and variable placeholders (`{@name}` → `[NAME]`).
- **View ZPL tab**
  - Paste *any* ZPL and render it with a small, from-scratch ZPL interpreter (`^FO`/`^FT`, `^A0`, `^GB`, `^BY`, `^BC`/`^B3`/`^B7`, `^FD`/`^FH`, `^PW`/`^LL`, etc.).
  - This is the same interpreter used to preview the tool's own generated ZPL, so what you see here should match what Labelary shows.

## Usage

1. Download `index.html` (or clone the repo).
2. Open it in any modern browser — Chrome, Edge, Firefox all work.
3. Paste your `.bdy` in the first tab, or paste ZPL directly in the second tab.

That's it. Nothing is uploaded anywhere; everything runs locally in your browser.

## Known limitations

Be aware of these before trusting the output for production printing:

- **Barcodes are visual placeholders, not real encodings.** In-app previews draw a deterministic bar/block pattern (correct position, size, rotation) so you can judge layout, but they are **not scannable**. For a real, accurate barcode symbol, check the generated ZPL in Labelary or on an actual printer — that part *is* accurate, since it emits real ZPL barcode commands.
- **Scale is a best-effort estimate**, not derived from an official Brady spec (none is publicly available). Use the calibration controls and compare against Labelary/a real print to dial it in for your printer.
- **Conditional/tagged fields** (e.g. `T:ORIGINAL; ...`, `B:CUTOFF1; ...`) are parsed but always included — the tool doesn't know which print variant should be active, so it can't pick one for you.
- **PDF417 barcodes** are converted to a real ZPL `^B7` (so they render/scan correctly in a real ZPL engine), but the exact density parameters (row height, error-correction level, columns) are reasonable defaults, not a precise translation of Brady's own PDF417 sub-parameters.
- Variable names are translated mechanically (`{@part_number}` → `[PART_NUMBER]`) — rename them in the output if your print engine expects different variable names.

## Contributing

Issues and PRs welcome — especially `.bdy` samples that don't parse or render correctly (please strip any real customer/business data first). PRs to `main` require review before merging.

## License

[MIT](LICENSE)
