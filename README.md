# CUFF.LINK — Bridges QR Terminal

A single-file QR code generator with an editorial brutalist, hardware-industrial aesthetic inspired by *Death Stranding*, Swiss print design, and Teenage Engineering interfaces.

The live QR preview stays at the top of the page while the omni-input below reacts instantly. Enter a URL, text, number, or serial code and the QR code updates in real time.

## Features

- **Live QR preview:** A top-down layout keeps the code in view alongside detected payload type, contrast ratio, character and byte counts, and error correction level.
- **Reactive omni-input:** Enter URLs, plain text, serial numbers, email addresses, phone numbers, or numeric codes with automatic type detection.
- **Structured payload builders:** Quick modes for URL, Text, Wi-Fi, vCard, Email, SMS, Phone, WhatsApp, Geo Location, and Calendar Event.
- **Hardware-industrial customization:**
  - Configure dot patterns and corner square or dot shapes.
  - Choose solid or gradient colors from curated palettes, with live contrast checking.
  - Add label frames, upload a custom logo, or choose from built-in SVG icons.
  - Set export resolution, quiet zone margin, and error correction level (`L`, `M`, `Q`, or `H`).
- **One-click actions:** Export as PNG or SVG (`cuff-link-<timestamp>`), copy the QR image to the clipboard, or save entries to the slide-out History Log in `localStorage`.
- **Dual theme:** Switch between Warm Stone Paper (`#F3F0E8`) and Warm Obsidian.
- **Single-file architecture:** The app lives in `index.html`. There is no build step, bundler, or backend.

## Tech stack

- HTML5, CSS3, and vanilla JavaScript
- [qr-code-styling](https://github.com/kozakdenys/qr-code-styling) for vector and canvas QR rendering and export
- Space Grotesk and JetBrains Mono typography
- Browser `localStorage` for saved history

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/piyushh4881/cuff.link.git
   cd cuff.link
   ```

2. Open `index.html` in a modern web browser. No installation or build command is required.

   Alternatively, start a local static web server:

   ```bash
   python3 -m http.server 8000
   ```

   Then visit [http://localhost:8000](http://localhost:8000).

## Use

Type or paste a value into the omni-input to generate a QR code immediately. Use a structured payload mode to fill in supported details, or adjust the appearance, colors, framing, export settings, and theme from the customization controls.

Use the export controls to save a PNG or SVG, copy the QR image, or add the current entry to History. Saved history is kept in the browser's `localStorage`.
