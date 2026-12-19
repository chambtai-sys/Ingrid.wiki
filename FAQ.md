# FAQ

## Is Ingrid safe to expose on the internet?

No. Ingrid is a local, trusted, single-user app with **no authentication**. By default it binds to `127.0.0.1`, so only your own computer can reach it. Anyone who can reach the port can read, change and delete every saved spreadsheet, so do not expose it to a network you do not control.

## Where does my data live?

Saved workbooks are stored as JSON files on your own computer, in `./data` by default. Set the `INGRID_DATA_DIR` environment variable to store them somewhere else. Saves are atomic, and IDs are unique, so a crash mid-save cannot corrupt the previous copy. Nothing is sent to a cloud service and there is no telemetry.

## Can I import and export CSV?

Yes. Import a `.csv` file into a sheet, export the active sheet as CSV, or export the whole workbook as JSON. Copy and paste also round-trips with Excel and Google Sheets through TSV.

## Does sorting update formula references?

No. Sorting moves cell contents, but formula references are not rewritten to follow the moved rows. If a formula points at `B2` and sorting moves that value elsewhere, the formula still points at `B2`. Sort with that in mind, or keep formulas outside the sorted range.

## What chart types are supported?

Bar charts only, for now. Select a range with labels and numbers and insert a chart; it updates when the underlying cells change.

## Which TEXT formats are supported?

`TEXT(value, format)` supports a limited set of formats: `0`, `0.00`, `#,##0`, `#,##0.00`, `0%`, `0.00%`, `$#,##0.00`, `yyyy-mm-dd`, `dd/mm/yyyy` and `mm/dd/yyyy`. See the [Formula Reference](Formula-Reference).

## What are the size limits?

- Requests are capped at 2 MB.
- A sheet holds at most 200 rows × 52 columns (A–AZ).
- A workbook holds at most 20 sheets.
- Whole-column and whole-row references such as `A:A` are not supported; use an explicit range.

## How do I run the tests?

```bash
npm test
```

The suite uses Node's built-in test runner. Continuous integration runs it on Node 20 and 22 for every push and pull request.

## How do I get a release build?

Tagged releases publish a downloadable `ingrid-vX.Y.Z.zip` on the repository's Releases page, built automatically by the release workflow. Unzip it, run `npm install` and `npm start`, and open <http://localhost:3000>.

## Who built Ingrid 2.0?

Perseu ([@chambtai-sys](https://github.com/chambtai-sys)) directed the product, Jules (Google's coding agent) built the 2.0 rewrite, and Perseu's PawOps team shipped the release, screenshots and documentation. Ingrid is MIT-licensed.