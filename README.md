# Retail Sales Performance Analysis

An analysis of the Sample Superstore dataset (Kaggle), looking at where sales turn into profit and where they lose money.

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), SQL, Power BI, Excel

## Data

`Sample - Superstore.csv`: 9,994 records, 5,009 orders, 793 customers, 2014–2017.

The SQL script uses a table without a profit column, which matches `superstore_final_dataset.csv` (9,800 records). The findings below come from `Sample - Superstore.csv`.

## Key findings

- Total sales were about $2.30M with $286K profit (12.5% margin).
- Sales rose 51% from 2014 to 2017, with a small dip in 2015.
- Discounts above 20% produced a $135K loss on $363K of sales. Undiscounted sales earned a 29.5% margin.
- Furniture earned a 2.5% margin, against about 17% for Technology and Office Supplies.
- Tables lost about $17.7K, the most of any sub-category.
- West was the most profitable region ($108K); Central had the lowest margin (7.9%).

## Suggested actions

- Require approval for discounts above 20%.
- Review pricing and discounting for Tables and Bookcases.

These are observations from historical data; they do not prove that discounts alone caused the losses.

## Reproduce the discount result

```python
import pandas as pd

df = pd.read_csv("Sample - Superstore.csv", encoding="latin-1")
band = pd.cut(df["Discount"], [-0.01, 0, 0.2, 1], labels=["0%", "1-20%", "Over 20%"])
print(df.groupby(band, observed=False)[["Sales", "Profit"]].sum())
```

## Files

- `E-Commerce_Sales.ipynb`: Python exploration
- `E-Commerce_Sales(SQL).sql`: SQL queries
- `E-Commerce Sales.pbix`: Power BI dashboard
- `Ecommerce Sales Analysis.xlsx`: Excel workbook
