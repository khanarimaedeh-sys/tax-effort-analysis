# Do Richer Countries Tax More?

A cross-country look at tax revenue and income in 15 countries, 2000–2024.

This project asks a simple question: do countries with higher GDP per capita collect more tax as a share of GDP? It uses World Bank data and only three Python libraries (pandas, NumPy and Matplotlib).

## Data

Both series come from the World Bank's World Development Indicators:

| Variable | Indicator code | Description |
|---|---|---|
| `tax` | `GC.TAX.TOTL.GD.ZS` | Tax revenue (% of GDP) |
| `gdp` | `NY.GDP.PCAP.KD` | GDP per capita (constant 2015 US$) |

The sample covers 15 countries with complete data for both indicators from 2000 to 2024 (375 observations): Norway, United States, Denmark, United Kingdom, Korea, Argentina, Chile, Poland, Malaysia, Russia, South Africa, Thailand, Georgia, the Philippines and Nicaragua. They were chosen to span a wide range of income levels.

**Note on the tax measure.** The World Bank indicator covers central government tax revenue only and excludes social security contributions. Countries with large sub-national governments, such as the United States, therefore show low ratios.

## Method

1. Reshape the World Bank files from wide format (one column per year) to a long country-year panel.
2. Estimate a pooled OLS regression with `np.polyfit`:

   `tax = a + b · log(GDP per capita)`

3. Compute **tax effort** for each country as actual tax revenue divided by the value predicted by the regression. A value above 1 means a country collects more tax than its income level predicts; below 1 means it collects less.

## Results

The estimated relationship is:

`tax = -3.26 + 2.25 · log(GDP per capita)`, R² = 0.161

Richer countries tax more on average: a 10% rise in GDP per capita is associated with about 0.21 percentage points more tax revenue as a share of GDP. The low R² shows that income alone explains only a small part of the differences between countries.

![Scatter plot](outputs/1_scatter.png)

Average tax effort, 2000–2024:

| Above 1 | | Below 1 | |
|---|---|---|---|
| Denmark | 1.55 | Chile | 0.99 |
| South Africa | 1.46 | Thailand | 0.96 |
| Georgia | 1.33 | Poland | 0.95 |
| United Kingdom | 1.22 | Philippines | 0.90 |
| Norway | 1.15 | Malaysia | 0.82 |
| Nicaragua | 1.09 | Russia | 0.76 |
| | | Korea | 0.69 |
| | | Argentina | 0.65 |
| | | United States | 0.49 |

![Tax effort](outputs/2_tax_effort.png)

Over time, Georgia's tax ratio rose from 11.4% of GDP in 2000 to 24.3% in 2024, and Nicaragua's from 10.6% to 20.1%. Russia and Malaysia moved the other way, from 13.7% in 2000 to 10.9% and 12.4% respectively in 2024.

![Tax revenue over time](outputs/3_tax_over_time.png)

## Limitations

- The regression has a single explanatory variable. Trade openness, the share of agriculture, natural-resource rents and institutional quality are left out.
- Pooled OLS ignores country fixed effects, so the coefficient mixes differences between countries with changes within them.
- The tax measure excludes social contributions and sub-national taxes (see the note above).
- Iran is not in the sample because its World Bank tax series has no data after 2009.

## Project structure

```
tax-and-income/
├── tax-and-income.ipynb     # analysis notebook
├── data/
│   ├── tax.csv              # World Bank: tax revenue (% of GDP)
│   └── gdp.csv              # World Bank: GDP per capita
└── outputs/
    ├── panel_data.csv
    ├── summary.csv
    ├── tax_effort.csv
    ├── 1_scatter.png
    ├── 2_tax_effort.png
    └── 3_tax_over_time.png
```

## How to run

```bash
pip install numpy pandas matplotlib
jupyter notebook tax-and-income.ipynb
```

Then run all cells (Run → Run All Cells).

## Source

World Bank, World Development Indicators, data.worldbank.org (accessed December 2026).
