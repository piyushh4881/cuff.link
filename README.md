# CUFF.LINK — Bridges QR Terminal

A single-file, zero-dependency QR code generator built with an editorial brutalist, hardware-industrial aesthetic inspired by *Death Stranding*, Swiss print design, and Teenage Engineering interfaces.

> Live QR hero on top. Instant reactive omni-input below. As you type any URL, text, number, or serial code, the code updates in real time.

---

## Features

- **Top-Down Instant Layout**: Live QR preview stays pinned at the top with a real-time metadata strip (detected payload type, contrast ratio, character/byte count, and error correction level).
- **Reactive Omni-Input**: Type anything—URLs, plain text, serial numbers, emails, phone numbers, or numeric codes—and watch the QR generate instantly with automatic type detection.
- **Structured Payload Builders**: Quick mode pills for URL, Text, Wi-Fi, vCard, Email, SMS, Phone, WhatsApp, Geo Location, and Calendar Event.
- **Hardware-Industrial Customization Deck**:
  - **Style**: Configurable dot patterns and corner square/dot shapes.
  - **Colors**: Solid and gradient modes with curated palettes plus live contrast checking.
  - **Frame & Logo**: Custom label frames, custom logo upload, and built-in quick SVG icons.
  - **Export**: Adjustable export resolution, quiet zone margin, and error correction level (`L`, `M`, `Q`, `H`).
- **One-Click Actions**: Export as `PNG` or `SVG` (`cuff-link-<timestamp>`), copy the QR image directly to your clipboard, or save entries to the slide-out **History Log** (`localStorage`).
- **Dual Theme**: Switch between **Warm Stone Paper** (`#F3F0E8`) light mode and **Warm Obsidian** dark mode.
- **Single-File Architecture**: Everything lives inside a single self-contained `index.html`—no build step, bundler, or backend required.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript**
- **[qr-code-styling](https://github.com/kozakdenys/qr-code-styling)** for vector/canvas QR rendering and export
- **Typography**: `Space Grotesk` + `JetBrains Mono`
- **Persistence**: Browser `localStorage` for saved history

---

## Getting Started

1. Clone or download the repository:
   ```bash
   git clone [https://github.com/piyushh4881/](https://github.com/piyushh4881/)<your-repo-name>.git
