# McDonald's Store Economics

### Five years of growth, franchising and cash generation | FY2021–FY2025

A Power BI financial-analysis portfolio project by **Mohamed Mahmoud Taha**.

**Business question:** As a restaurant network expands, how do its ownership model, revenue mix and capital investment shape profitability and cash generation?

![Executive Overview](images/02-executive-overview.png)

<p align="center">
  <a href="https://momahmoud02.github.io/mcdonalds/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Annual-report-based figures, as noted below.</sub>
</p>

## The story behind the dashboard

Restaurant growth is only the beginning of the story. This report connects the size of the network to the economics of the franchise model, then follows revenue through operating profit and free cash flow.

The supplied FY2021–FY2025 workbook shows:

| Metric | FY2021 | FY2025 |
|---|---:|---:|
| Corporate revenue | $23.2B | $26.9B |
| Restaurants at year-end | 40,031 | 45,356 |
| Franchised share of restaurants | 93.2% | 95.5% |
| Operating margin | 44.6% | 46.1% |
| Free cash flow | $7.10B | $7.19B |
| Capital expenditure | $2.04B | $3.37B |

### What stands out

- **Growth and ownership should be read together.** Restaurant count increased approximately 13.3%, while the franchised share reached 95.5%.
- **Restaurant share is not revenue share.** Franchised restaurants represent 95.5% of the network, but franchised revenue represents approximately 61.6% of corporate revenue in FY2025. These are different denominators.
- **Profit is not cash.** Revenue increased approximately 15.8% over the period, while free cash flow was broadly flat. Higher capital expenditure is an important part of that comparison, alongside changes in operating cash flow.

These are descriptive findings from the included dataset, not causal estimates or investment advice.

## Five report pages

| Page | Analytical focus |
|---|---|
| Home | Project narrative and headline indicators |
| Executive Overview | Revenue, operating income, margins and a segment-level globe |
| Revenue & Franchise Engine | Revenue composition, ownership structure and corporate revenue per restaurant |
| Margins & Cash | Cost structure, profitability, operating cash flow and capital expenditure |
| Footprint & Growth | Openings, closures, unit growth and segment comparisons |

The report includes year selection, page-navigation buttons, custom HTML-based layouts and a globe visual. In Power BI Desktop edit mode, use **Ctrl+click** to activate navigation buttons.

## Dashboard previews

### Home
![Home](images/01-home.png)

### Margins & Cash
![Margins and Cash](images/04-margins-cash.png)

### Footprint & Growth
![Footprint and Growth](images/05-footprint-growth.png)

## Tools and analytical methods

- **Power BI Desktop** — semantic model, report layout and interactive exploration.
- **DAX** — KPIs, ratios, year-over-year comparisons and CAGR.
- **Excel** — the supplied financial and operational data tables.
- **Custom HTML/CSS visuals** — narrative layout, KPI cards and analytical panels.

Core definitions:

- Operating margin = operating income / corporate revenue.
- Free cash flow = cash from operations − capital expenditure.
- FCF conversion = free cash flow / net income.
- Franchised share = franchised restaurants / total restaurants.
- Unit growth = change in year-end restaurant count / prior-year count.
- FY2021–FY2025 CAGR uses four annual intervals.

## Files and getting started

- [`McDonalds_Store_Economics_FINAL.pbix`](McDonalds_Store_Economics_FINAL.pbix) — the supplied Power BI report, copied without editing.
- [`McDonalds_Store_Economics_2021_2025_FIXED.xlsx`](McDonalds_Store_Economics_2021_2025_FIXED.xlsx) — supporting workbook.
- [`dax/`](dax/) — supplementary Home and market-globe measure examples, with application notes. These are not a complete export of the report's current measures; applying them changes the report.
- [`images/`](images/) — report screenshots.

1. Download the PBIX and workbook.
2. Open the PBIX in a current version of Power BI Desktop. Its imported data can be viewed without refreshing.
3. For refresh, use **Transform data → Data source settings → Change Source** to point the Excel source to your local workbook. If the path is defined in an M expression or parameter, update that path in Power Query instead.
4. Use the page tabs, year selectors and navigation buttons to explore the report.

## Data scope and interpretation

The workbook identifies McDonald's annual reporting as its source; source references are retained in its **Sources** sheet. This repository is a static portfolio snapshot, not a live financial-data service or an independent audit of the source disclosures. Financial values are stored in USD millions unless specified otherwise.

- The current globe visual is bound to **three reporting segments and their representative hubs**, not 97 country-level revenue disclosures. The workbook also contains 97 market rows; the supplementary market DAX uses allocated revenue based on restaurant share, not disclosed country revenue.
- Some existing report cards label $129.7B as “systemwide sales.” In the supplied workbook, this value is **total franchised sales**. It should not be interpreted as corporate revenue or total sales including company-operated restaurants. The supplied PBIX and screenshots are preserved as-is.
- FY2025 reported net openings are 1,880, whereas the year-end restaurant-count difference is 1,879. Use the year-end difference for unit growth; the underlying reconciliation requires source review.
- Corporate revenue per restaurant is an analytical ratio, not average customer sales per restaurant.

## Author

**Mohamed Mahmoud Taha** — Financial & Data Analyst

[GitHub](https://github.com/momahmoud02) · [Email](mailto:Mohammedmahmoudtaha00@gmail.com)

Independent portfolio analysis. Not affiliated with, endorsed by or sponsored by McDonald's Corporation. McDonald's and related marks belong to their respective owners.
