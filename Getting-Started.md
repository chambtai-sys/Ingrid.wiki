# Getting Started

## Requirements

- Node.js 18 or newer (CI runs Node 20 and 22).
- A modern browser. Ingrid's front end is plain HTML, CSS and JavaScript with no build step.

## Install and run

```bash
git clone https://github.com/chambtai-sys/Ingrid.git
cd Ingrid
npm install
npm start
```

Open <http://localhost:3000>. Ingrid opens with a demo budget sheet so you can try formulas, formatting and charts right away; replace it with your own data whenever you like.

## Editing basics

- Click a cell to select it; type to replace its contents, or double-click / press `F2` to edit in place.
- Arrow keys, `Tab` and `Enter` move around the grid. `Ctrl+Z` / `Ctrl+Shift+Z` undo and redo.
- The formula bar always shows the selected cell's raw contents. Start a cell with `=` to write a formula, for example `=SUM(B2:B9)` or `=IFERROR(VLOOKUP(A2, Prices!A1:B20, 2), "not found")`. See the [Formula Reference](Formula-Reference).
- Use the toolbar for bold, italic, underline, alignment, borders, fill and text colors, number formats (currency, percent, date, decimals), merge cells, freeze panes and cell notes.
- Copy and paste works with TSV, so ranges move cleanly between Ingrid, Excel and Google Sheets.

## Sheets and tabs

Each workbook can hold several sheets. Add, rename, duplicate, delete and reorder sheets from the tab bar at the bottom. Formulas can reference other sheets, for example `=Sheet2!A1 + Sheet2!B1`.

## Sorting, find & replace, notes

- **Sort** a selected range ascending or descending from the toolbar.
- **Find & replace** searches the active sheet and can replace one match or all of them.
- **Cell notes** attach a comment to a cell; noted cells show a marker in the corner.

## Charts and themes

Select a range that includes labels and numbers, then use the chart button to insert a bar chart. Charts update when the underlying cells change.

Ingrid ships with light and dark themes plus five accent colors. Your choice is remembered in the browser.

## CSV import and export

- **Import** a `.csv` file to load it into a sheet.
- **Export** the active sheet as CSV, or the whole workbook as JSON.

## Saved-workbook manager

Saved workbooks live on your own computer (see the [FAQ](FAQ) for where). The manager lists them so you can open, rename, duplicate or delete a workbook. Saves are atomic: a crash mid-save cannot corrupt the previous copy.

## Running the tests

```bash
npm test
```

The suite runs with Node's built-in test runner and needs no extra tooling.

## Configuration

Ingrid is configured with environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Port the server listens on. |
| `HOST` | `127.0.0.1` | Interface to bind. Keep the localhost default unless you fully trust the network. |
| `INGRID_DATA_DIR` | `./data` | Directory where saved workbooks are stored. |

Example:

```bash
PORT=8080 npm start
```

> **Local and trusted only:** Ingrid has no authentication. Anyone who can reach the port can read, change and delete every saved spreadsheet. Do not expose it to a network you do not control.