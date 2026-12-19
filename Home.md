# Ingrid 2.0

Ingrid is a local-first spreadsheet that runs in your browser and stores your data on your own computer. It is a small Node.js server with a dependency-free front end: no account, no cloud and no telemetry.

Version 2.0 was built with [Jules](https://jules.google.com) (Google's coding agent) from Perseu's direction, and shipped by Perseu's PawOps team.

## Highlights

- **Formula engine 2.0** — 40+ functions, including `COUNTIF`, `SUMIF`, `AVERAGEIF`, `VLOOKUP`, `IFERROR`, `TEXT`, cross-sheet references like `Sheet2!A1`, and circular-reference errors (`#CIRC!`) instead of hangs.
- **Charts** — turn a selected range into a bar chart in one click.
- **Dark theme** — plus five accent colors, remembered per browser.
- **Freeze panes** — freeze the first row, first column, or both.
- **Copy / paste** — a real clipboard with TSV round-tripping to Excel and Google Sheets.
- **Hardened storage** — atomic writes, unique IDs, a 2 MB request cap, path-traversal and prototype-pollution protection, and a localhost-only server by default.
- Multiple sheets per workbook, saved-workbook manager, CSV import/export, sorting, find & replace, cell notes, formatting, undo/redo and keyboard navigation.

## Documentation

- [Getting Started](Getting-Started) — install, run, and a tour of the app.
- [Formula Reference](Formula-Reference) — every function, reference style and error value.
- [FAQ](FAQ) — data location, security model, limits and troubleshooting.

## Quick start

Requires Node.js 18 or newer.

```bash
npm install
npm start
```

Then open <http://localhost:3000> in your browser.

## Local and trusted only

> **Ingrid has no authentication.** It is designed to run on `localhost` for a single trusted user. Do not expose it to a network you do not control: anyone who can reach the port can read, change and delete every saved spreadsheet.

## Credits and license

- **Perseu** ([@chambtai-sys](https://github.com/chambtai-sys)) — product direction and owner.
- **Jules** — built the 2.0 rewrite (formula engine, charts, themes and storage hardening).
- **PawOps** — Perseu's agent team; release engineering, screenshots and documentation.

Ingrid is released under the MIT License. See the repository's `LICENSE` file.