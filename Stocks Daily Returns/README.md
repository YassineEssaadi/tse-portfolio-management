# Stocks Daily Returns — Data Not Published

## Notice

The daily returns data for the 80 stocks in our TSE (Tunis Stock Exchange) universe
is **not included in this repository**.

## Reason

This data has been withheld for **privacy reasons**. The daily return series were
compiled from licensed market data obtained through our brokerage arrangement with
Tunisie Valeurs, and the terms of that access do not permit redistribution of the
underlying price and return series in a public repository.

## What this means for the analysis

Nothing in the project's methodology or conclusions depends on the raw series being
publicly available. The repository still contains:

- the full academic report (`report/`), which documents the methodology, the
  stock selection process, the CAPM and Markowitz optimisation, and the results;
- the per-stock analysis workbooks under `10 STOCKS MARKOWITZ/`;
- the price and indicator workbooks under `Technical Analysis/`;
- the CAPM and Markowitz optimisation workbook (`CAPM and Markovitz.xlsx`);
- the portfolio performance tracking workbook (`Portfolio Return Track.xlsx`).

## Reproducing the analysis

Anyone with legitimate access to TSE/BVMT market data can reconstruct the daily
return series for the 80 listed stocks and re-run the analysis. The scripts in
`10 STOCKS MARKOWITZ/` read a workbook sitting next to them, so the same code
works unchanged once the series are supplied locally.

## Contact

For academic or supervisory enquiries about the underlying data, please contact
the repository owner.

---

*This notice was added on 2026-12-09.*
