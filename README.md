# Marketing Analytics Report Generator

JavaScript tool that totals marketing conversions by month and by DGID/category, and exports the rows to CSV. Runs in Node.js or a browser console.

## Problem statement
Copying dashboard tables into reports by hand is error-prone.

## Objectives
Accurate totals and safe CSV, with no dependencies.

## Features
- Flexible column detection
- Monthly and category totals (console)
- Escaped, formula-safe CSV of detail rows
- Reports skipped and non-numeric values

## Technology
JavaScript, Node.js 18+, built-in test runner.

## Architecture
```mermaid
flowchart LR
 A[CSV or page table] --> B[analytics] --> C[csv_exporter] --> D[report]
```

## Folder structure
`src/analytics.js`, `src/csv_exporter.js`, `src/index.js` (command line), `src/browser.js` (console), `tests/`, `examples/`

## Installation
Install Node.js 18 or newer. No `npm install` is needed.

## Requirements
No third-party packages (`package.json`).

## How to run
```bash
npm start
node src/index.js input.csv reports/output.csv
```
Browser: on a page you are authorized to export from, paste `analytics.js`, `csv_exporter.js`, then `browser.js` into the console.

## Example input
```
Month,DGID,Category,Conversions
Jan 2026,DG-001,Retail,"1,200"
```

## Example output
```
"Month","DGID","Category","Conversions"
"Jan 2026","DG-001","Retail","1200"
```

## Screenshots
_Placeholder: add a screenshot after you run the project._

## Testing
```bash
npm test
```

## Error handling
Missing columns and unreadable CSV stop with a message. Short rows are skipped; non-numeric values count as 0 with a warning.

## Limitations
- A `Date` column is grouped by its exact text, not converted to months.
- Browser mode reads only the first table and visible rows.
- Totals are printed, not written to the CSV.

## Security and responsible use
Sample data is synthetic. Never commit real dashboard exports. Only paste code you have read into a console.

## Future improvements
Summary CSVs and date-to-month grouping.

## License
MIT, chosen because it is short and permissive. See [LICENSE](LICENSE).

## Author
[Your Name] · GitHub: [link] · LinkedIn: [link]
