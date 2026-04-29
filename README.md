# Financial Calculators

A collection of browser-based financial calculators and valuation tools.

## AXIS DCF Valuation Calculator

This repository currently includes a standalone Discounted Cash Flow (DCF) valuation calculator for public companies.

The calculator is designed to run directly in the browser as a static HTML application. It does not require a backend server, database, or private API key.

## Features

- Single-ticker stock valuation workflow
- Public financial data fetch using open data sources
- Discounted Cash Flow valuation model
- Editable valuation assumptions
- Dynamic WACC and terminal-growth assumptions by ticker
- Intrinsic value estimate
- Upside / downside calculation
- Valuation classification:
  - Potentially Undervalued
  - Near Fair Value
  - Potentially Overvalued
- Cash flow projection table
- Downloadable Word-compatible equity research report

## Supported Test Tickers

The calculator has been tested with:

- AAPL
- NVDA
- MSFT
- TSLA
- IBM
- CAT
- T
- ALL

Other public tickers may work depending on the availability and consistency of public financial data.

## How to Use

1. Open the calculator in a browser.
2. Enter a stock ticker, such as `AAPL`.
3. Click **Fetch Data**.
4. Review or adjust the model assumptions.
5. Click **Recalculate Model** if assumptions are changed.
6. Review the intrinsic value estimate and projected cash flows.
7. Use **Export to Word** to download the valuation report.

## Deployment

This project is intended to be deployed as a static site.

For Vercel deployment, the main calculator file should be named:

```text
index.html
