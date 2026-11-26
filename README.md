# Banking Dashboard

An interactive **Power BI** report for exploring loan portfolio
performance, customer segments, loan status, and credit risk.

## Report pages

### 1. Overview

The Overview page provides a high-level view of the loan portfolio,
including KPI cards for:

-   Total loan portfolio
-   Outstanding balance
-   Default rate
-   Customer count
-   Active loans

It also includes visuals for: - Loan portfolio by loan type - Portfolio
by customer segment - Portfolio by income band - Loan portfolio by
customer age bucket - Loan status - Loan portfolio by city

The page includes slicers for year, loan status, risk category, and
branch.

### 2. Risk Analysis

The Risk Analysis page focuses on portfolio risk and customer/loan
characteristics. It includes visuals for:

-   Portfolio by risk bucket
-   Outstanding balance by state
-   Default rate by loan type
-   Default rate by occupation
-   Portfolio by risk category

The page also includes slicers for branch, risk category, loan status,
and year, along with the KPI cards.

## File

-   `Banking dashboard (2).pbix` --- Power BI report file.

## How to view the dashboard

1.  Download the `.pbix` file from this repository.
2.  Open it using **Microsoft Power BI Desktop**.
3.  Use the slicers to filter the report by year, branch, loan status,
    and risk category.
4.  Switch between **Overview** and **Risk Analysis** to explore the
    report.

## Notes

-   This repository contains the Power BI report file.
-   The PBIX report layout identifies the visuals and measures listed
    above. The underlying data source, refresh credentials, and data
    dictionary are not documented in the report file; configure or
    reconnect the data source in Power BI if prompted.
-   KPI values are calculated by the measures in the Power BI model and
    may change when filters are applied.

## Tools

-   Microsoft Power BI Desktop
