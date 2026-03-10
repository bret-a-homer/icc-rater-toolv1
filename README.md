# ICC Rater Agreement Calculator

A no-code browser tool for measuring inter-rater reliability using Intraclass Correlation Coefficients (ICC).

## What it does

1. **Upload** a CSV or TSV file where rows are cases and columns are raters
2. **Choose** between Absolute Agreement (ICC(2,1)) or Consistency (ICC(2,1))
3. **View** your ICC score on a colour-coded reliability gauge with 95% CI
4. **Explore** the expected distribution of ratings at your ICC vs. benchmark levels
5. **Download** a formatted Word report with an AI-generated narrative interpretation

## ICC interpretation

| Range | Category |
|-------|----------|
| < 0.00 | Negative — worse than chance |
| 0.00 – 0.50 | Poor |
| 0.50 – 0.60 | Borderline |
| 0.60 – 0.75 | Moderate |
| 0.75 – 0.90 | Good |
| 0.90 – 0.975 | Excellent |
| > 0.975 | Suspiciously Ideal |

## Live app

👉 [https://bret-a-homer.github.io/ICC-rater-tool](https://bret-a-homer.github.io/ICC-rater-tool)

## Usage

No installation required. The app runs entirely in the browser using React and Babel from CDN.

To run locally, simply open `index.html` in any modern browser.

## Technical notes

- ICC computed using the two-way random effects model (Shrout & Fleiss, 1979)
- Report generation uses the Anthropic API for narrative interpretation and the `docx` library for Word file creation
- No data is stored or transmitted (except to the Anthropic API for report narrative generation)

## Built with

- React 18
- Babel Standalone
- [docx](https://docx.js.org/) (loaded from CDN for report export)
- Anthropic Claude API (report narrative)
