# India CPI Inflation Analysis (Excel)

An Excel study of India's Consumer Price Index (CPI) from January 2013 to May 2023: category contribution, year-on-year inflation, food inflation, the COVID-19 period and the link with imported oil prices.

## What this project does
CPI is an index, so it cannot be summed across months. This workbook turns the government's monthly All India CPI data into five analyses, each with pivot tables, charts and dashboards, to show what moved Indian inflation and when.

## Data
- Monthly All India CPI index values from the Government of India (National Statistical Office) for Rural, Urban and Rural+Urban sectors: 372 monthly records (124 per sector), January 2013 to May 2023.
- About 30 consumer categories per record (cereals, vegetables, fuel and light, health, education and others, plus the food, clothing and general index aggregates).
- Imported (Indian basket) crude oil prices, December 2020 to May 2023, for the oil analysis.
- Missing months were filled in using moving averages.

## How it was built
All work is in `India_CPI_Inflation_Analysis.xlsx` (one sheet per task, plus the raw data and dashboards):
1. **Cleaning:** reshaped the raw table into one row per sector, month and category, and filled gaps.
2. **Mapping:** grouped the ~28 detailed categories into broader buckets (Food, Clothing & Footwear, Housing, Fuel & Light, Health, Transport & Communication, Education and others) using a mapping sheet.
3. **Calculations:** year-on-year and month-on-month inflation with percentage-change formulas, before/after comparisons, and `CORREL` against oil prices.
4. **Reporting:** pivot tables with slicers, 34 charts and 3 multi-sheet dashboards.

## Questions answered
1. Which broader category contributes most to the CPI basket (latest month, May 2023)?
2. How did year-on-year CPI inflation trend from 2017, and which year was highest?
3. How did food prices move month on month over the 12 months to May 2023, and which food category drove the change?
4. How did inflation change before and after the March 2020 COVID-19 onset, for overall, food, health and essential services?
5. How did imported oil price changes from 2021 to 2023 line up with category inflation?

## Findings
- **Largest bucket:** Food was the largest contributing bucket in May 2023.
- **Year-on-year trend (January to January):** 5.1% in 2017, 2.0% in 2018, 7.6% in 2019, 4.7% in 2020, 5.3% in 2021 and 6.5% in 2022. 2019 was the highest.
- **Food, June 2022 to May 2023:** the highest month-on-month food inflation was June 2022 (1.03%) and the lowest was February 2023 (-0.59%). Spices rose the most (index +30.9 points, 187.1 to 218.0). Oils and fats fell the most (-30.9 points).
- **COVID-19:** overall average monthly inflation was about 0.4% before March 2020 and about 0.5% after. Food prices fell 1.5% in February 2020 and 0.8% in March 2020, then rose 2.1% in October 2020 and 2.3% in November 2020.
- **Oil:** the Indian basket crude price rose from 49.84 in December 2020 to a peak of 116.01 in June 2022, then fell to 74.98 by May 2023.

## Impact
The workbook shows that food and oil prices, not the overall index, drive most of the month-to-month swings, which is what a policy or business team needs to watch.

## Tools
Microsoft Excel: pivot tables, slicers, pivot charts, dashboards, lookups, `CORREL`, moving averages and percentage-change formulas.

*Dataset: All India CPI index, Government of India. Study brief: Coding Ninjas Data Analytics.*
