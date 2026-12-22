# PrimeMart | Sales and profitability in Python

Corn Flakes led both sales and profit after discounts. But the next two products switched places: **Peak Milk 400g earned ₦89,420 more profit than Nescafé Classic despite generating ₦1,059,600 less gross revenue.** Its higher margin (30.19% versus 27.60%) explains the difference.

[Open the executed notebook](PrimeMart_Python_Analytics.ipynb) · Project 5 · Simulated Nigerian FMCG sales, 1 January–29 June 2026

![Profit after discounts for ten products and six regions](profit.png)

## What changed after discounts?

| Measure | Before discounts | After discounts |
|---|---:|---:|
| Revenue | ₦84,091,100 | ₦79,716,645 |
| Profit after product costs | ₦26,654,420 | ₦22,279,965 |
| Margin on corresponding revenue | 31.70% | 27.95% |

Recorded discounts totalled ₦4,374,455, equivalent to 16.41% of pre-discount profit. This is an accounting comparison at recorded volumes, not an estimate of profit recoverable by cancelling discounts. Product costs use reference unit costs. Profit excludes overheads and taxes.

![Monthly revenue and discount versus profit per record](trends.png)

April gross revenue rose 29.43% from March to ₦16.04M. June ends on the 29th. The record-level Pearson correlation between discount amount and profit after discounts was only 0.0585. Compare discount rates within product and quantity bands before recommending a pricing change.

## Data and checks

The three CSVs contain selected fields from the [Project 1 SQL setup](https://github.com/Abraham24-24/PrimeMart-SQL-Business-Analytics/blob/main/01_database_setup.sql). Customer IDs replace names. The notebook checks 1,000 unique sales IDs, missing values, many-to-one joins and discount bounds. NumPy checks the financial totals against the [SQL analysis](https://github.com/Abraham24-24/PrimeMart-Sales-Margin-Analysis) and reconciles each breakdown. A sales record is not necessarily an order.

## Reproduce

From the extracted repository folder with Python 3.12:

~~~sh
python -m pip install -r requirements.txt
python -m jupyter lab PrimeMart_Python_Analytics.ipynb
~~~

Run all cells in order. The notebook reads the local CSVs; no database or Excel installation is needed.
