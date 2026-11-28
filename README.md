# AutoInsight Engine

Give it any sales file (CSV or Excel) and it works out the rest on its own: which column is the date, which is revenue, which ones are categories. Then it calculates the KPIs, finds the trends and the 80/20 drivers, writes the insights in plain English, and exports a PDF dashboard.

No column names are hardcoded and there is nothing to configure.

![Revenue trend](docs/revenue_trend.png)

## Try it in 30 seconds

```bash
pip install -r requirements.txt
python brain.py sample_data/sample_sales_2025.csv --pdf report.pdf
```

Leave out the file to be asked for it, and leave out `--pdf` to get an interactive chart menu.

## What it printed for the sample file

The sample is 5,523 synthetic orders from 2025 (made up for the demo, not real data).

```
--- KEY INSIGHTS ---
1. Revenue declined for two consecutive periods.
2. North alone contributes over 34.2% of revenue, indicating potential concentration risk.
3. Electronics is the leading category, contributing approximately 45.2% of total revenue.
4. Revenue is highly concentrated - top 3 region account for nearly 85.0% of total revenue.
5. Top 2 region contribute approximately 60% of total revenue.

--- WHAT TO LOOK AT NEXT ---
1. Investigate drivers behind recent revenue decline, particularly by category and region.
2. Assess dependency risk by evaluating performance of secondary segments or channels.
```

The full PDF it made is in [docs/sample_dashboard.pdf](docs/sample_dashboard.pdf).

![Pareto by region](docs/pareto.png)

## How it works

```
CSV / Excel
   |
   v
Sort.py      guesses each column's role (date, ID, number, category) from its name and values
   |
   v
Refine.py    picks the business KPIs: revenue, quantity, profit, and the dimensions worth splitting by
   |
   v
category.py  detects the time grain (daily / weekly / monthly), revenue over time, growth %, Pareto tables
   |
   v
insight.py   turns the numbers into sentences, removes duplicates, keeps the most important few,
             writes an executive summary and "what to look at next"
   |
   v
Charts.py    revenue trend and Pareto charts, saved to PDF
```

`brain.py` runs the whole pipeline.

## Things it handles

- Dates stored as text, and ID columns that look like numbers (they are left out of the KPIs)
- Any column names, for example `Sales`, `Revenue` or `Amount`
- Choosing a sensible time grain for the length of the data
- Keeping the output short: only the strongest insights are shown

## Tech

Python, pandas, NumPy, Matplotlib.

## Ideas for next

- Ask questions about the data in plain English using an LLM
- Alerts when a KPI moves sharply
- A small web UI for uploading a file

## Author

Aaditya Aggarwal
