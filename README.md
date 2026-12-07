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

### Predictive analysis values

Values are rounded as displayed in the updated dashboard image, which uses an `M` suffix. The balance-sheet chart sums the available quarterly observations within each year.

| Year | Series | Total liabilities + shareholders’ equity | Net sales |
| --- | --- | ---: | ---: |
| 2023 | Historical anchor | 1.02M | 0.27M |
| 2024 | Projected | 1.12M | 0.30M |
| 2025 | Projected | 1.22M | 0.34M |
| 2026 | Projected | 1.31M | 0.38M |
| 2027 | Projected | 1.41M | 0.42M |
| 2028 | Projected | 1.51M | 0.46M |
| 2029 | Projected | 1.61M | 0.50M |
| 2030 | Projected | 1.71M | 0.54M |

The supplied PDF documents separate 2025 and 2030 forecasts with uncertainty bounds. Its estimates differ from the values shown in the updated image above.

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
