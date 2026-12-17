# TCS vs Infosys: Financial Performance Dashboard

A two-page Power BI dashboard comparing TCS and Infosys over 10 financial years (FY 2016-17 to FY 2025-26). All amounts are consolidated, in ₹ crore.

## Dashboard preview

### Overview
Overview.png

### Trends
Trends.png

## Business questions answered
- How fast did each company's sales and profit grow?
- How have profit margins changed over the years?
- Which company spends more on employees relative to sales?
- How consistent are their dividend payouts?

## Key findings
- Over 9 years, TCS sales grew 2.3x (9.5% CAGR) and Infosys grew 2.6x (11.2% CAGR).
- Net profit margin fell for both companies: TCS from 22.3% to 18.4% and Infosys from 21.0% to 16.5%. TCS has been ahead since FY 2018-19.
- TCS's employee cost has been above Infosys's since FY 2020-21 (58.0% vs 53.2% of sales in FY 2025-26).
- TCS's dividend payout swings widely (35% to 100%), while Infosys's is steadier (41% to 73%).

## Tools used
- Excel / CSV (source data)
- Python (Pandas, Matplotlib) in Jupyter, for reshaping and cleaning the data
- DAX (measures for latest sales, net profit, net margin and sales CAGR)
- Power BI (dashboard design, slicers, KPI cards, line and column charts)


## Project structure
- `dashboard/`: Power BI report (`.pbix`) and PDF export
- `data/raw/`: original source data
- `data/clean/`: cleaned dataset used by the dashboard
- `notebooks/`: data preparation notebook

## Data
Source: Source: Screener.in (consolidated financials for TCS and Infosys), FY 2016-17 to FY 2025-26. Figures are consolidated, in ₹ crore.

## How to open
Download `dashboard/Financial_Overview.pbix` and open it in Power BI Desktop, or view the PDF in the same folder.

## Author
Narayan Mane
