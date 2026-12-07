# Apple Inc. Financial Performance & Predictive Analytics (2019–2030)

This Power BI project explores Apple’s historical financial performance, groups quarterly balance-sheet observations, and visualizes projected trends through 2030. The source CSV contains quarterly observations labeled 2018–2023, with partial coverage at both ends.

## Analysis

- **Time series:** Tracks product and service net sales, cost of goods sold, and net income across the available periods.
- **Clustering:** Groups quarterly observations by liabilities and shareholders’ equity to examine patterns in capital structure.
- **Predictive analysis:** Displays trends for annual net sales and total liabilities plus shareholders’ equity. The chart uses 2023 as the anchor and shows projections for 2024–2030.
- **Prescriptive analysis:** Discusses sales diversification, innovation, and financial risk management in the project report.

## Visualizations

| Clustering Analysis | Time Series Analysis | Predictive Analysis |
| --- | --- | --- |
| [![Clustering analysis of liabilities and shareholders’ equity](Clustering%20Analysis.png)](Clustering%20Analysis.png) | [![Time series of Apple’s financial performance](Time%20series%20Analysis.png)](Time%20series%20Analysis.png) | [![Historical and projected trends for net sales and total liabilities plus shareholders’ equity](Predictive%20Analysis.png)](Predictive%20Analysis.png) |

## Key findings

- **Time series:** Net sales rose from 2019 to a peak in 2022 among the years shown. Net income peaked a year earlier, in 2021. The dataset includes only three quarters for 2023, which limits direct comparison with full years.
- **Clustering:** The report identifies three groups based on liabilities and shareholders’ equity. The 2019–2021 group had higher equity than the 2022–2023 group, while the 2018 group had the lowest levels of both measures.
- **Predictive analysis:** The linear trend projects net sales to rise from 0.34M in 2025 to 0.54M in 2030. Over the same period, the chart’s annual sum of liabilities and shareholders’ equity rises from 1.22M to 1.71M.
- **Prescriptive analysis:** The report recommends diversifying products and revenue streams, investing in innovation, and strengthening debt management through options such as refinancing and interest-rate hedging.

[Read the full analysis in Sections 2–4 of the report](Apple%20Financial%20Performance%20Report.pdf#page=3).

## Project files

| File | Contents |
| --- | --- |
| [Dashboard.pbix](Dashboard.pbix) | Interactive Power BI report |
| [Apple Financial Performance Report.pdf](Apple%20Financial%20Performance%20Report.pdf) | Written analysis, forecasts, recommendations, and references |
| [dataset.csv](dataset.csv) | Quarterly financial data used in the project |
| [Link dataset.docx](Link%20dataset.docx) | Dataset reference links |

## Tools

- Microsoft Power BI for reporting and visualization
- Power Query and Excel for data preparation

## Open the dashboard

```bash
git clone https://github.com/NGUYENBATIN/Apple-Inc.-Financial-Performance-Predictive-Analytics-2019---2030-.git
```

Open `Dashboard.pbix` in Power BI Desktop on Windows. If Power Query asks for the CSV location during refresh, point it to the local `dataset.csv`. The visualization table above provides previews directly on GitHub.
