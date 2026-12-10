[![The cover of the Superstore Analysis & Design document](images/00-analysis-and-design.png)](docs/analysis-and-design.pdf)

**[Read the Analysis & Design document (PDF)](docs/analysis-and-design.pdf)** · 34 pages, with the analysis, the design of the pipeline and the dashboard, and how each figure was validated

# Superstore sales analysis

9,994 retail order lines analysed in Python as six small classes rather than one long script: a loader, a cleaning pipeline, a feature-engineering step, an EDA helper, a KPI report generator and a memory optimiser. It runs end to end, writes a cleaned dataset and a text KPI report, and saves nine charts. An Excel dashboard over the same rows sits alongside it, with four slicers, twelve pivot tables and six charts.

[![The cover of the Superstore sales analysis case study](images/00-cover.png)](docs/case-study.pdf)

**[Read the case study (PDF)](docs/case-study.pdf)** · 12 pages, with the pipeline, the numbers and the limits

![The Excel dashboard over the same 9,994 rows: four slicers, twelve pivot tables, six charts.](images/10-excel-dashboard.png)

*The Excel dashboard over the same 9,994 rows: four slicers, twelve pivot tables, six charts.*

**The question.** What is in these 9,994 order lines, and what does the cleaning step cost?

**What it found.**
- Discount is the clearest driver of loss: average profit per line falls from $66.90 at no discount to -$298.70 at 40-50%, and 1,871 of the 9,994 lines (18.7%) carry negative profit.
- Technology is $836,154.03 of sales at a 17.40% margin, while Furniture is $741,999.80 at 2.49% and Tables alone loses $17,725.48.

**Running it.** Python 3, then `pip install -r requirements.txt` and open `notebook/superstore_pipeline.ipynb`, which runs top to bottom; the dashboard workbook is `dashboard/dashboard.xlsx`.

## At a glance

| | |
| --- | --- |
| **Order lines** | 9,994 |
| **Orders** | 5,009 |
| **Customers and products** | 793 customers, 1,862 products |
| **Sales in the source file** | $2,297,200.86 |
| **Profit in the source file** | $286,397.02, a margin of 12.47% |
| **Sales in the cleaned export** | $1,401,969.37 |
| **Profit in the cleaned export** | $160,583.73, a margin of 11.45% |
| **Written in** | Python 3 (pandas, NumPy, Matplotlib, Seaborn, SciPy), plus an Excel workbook |

## What is in this repository

```
README.md                                this file
images/00-analysis-and-design.png        the cover of the Analysis & Design document
docs/analysis-and-design.pdf             the Analysis & Design document, 34 pages
images/00-cover.png                      the cover of the case study
notebook/superstore_pipeline.ipynb       the pipeline, 43 cells, outputs saved
requirements.txt                         the packages the notebook imports
data/Sample - Superstore 2019.xls        the source workbook, sheets Orders, People and Returns
data/cleaned_superstore_data.csv         the export the notebook writes, 9,994 rows, 24 columns
dashboard/dashboard.xlsx                 the Excel dashboard: 6 charts, 4 slicers, 12 pivot tables
dashboard/kpi-summary.txt                the KPI report the notebook writes
images/01-correlation-heatmap.png        the nine charts, in the order the notebook saves them
images/02-sales-distribution.png
images/03-profit-boxplot-by-category.png
images/04-monthly-sales-profit-trend.png
images/05-sales-by-category.png
images/06-profit-by-subcategory.png
images/07-sales-performance-category.png
images/08-shipping-duration-distribution.png
images/09-sales-vs-profit-scatter.png
images/10-excel-dashboard.png            the dashboard as it opens
docs/case-study.pdf                      the written case study, 12 pages
```

Four edits were made to the notebook for publication: the title cell now names the project instead of carrying an internal label, the data path resolves from the repository root so the notebook runs from the root or from `notebook/`, the cleaned CSV, the nine charts and the KPI report are written to `data/`, `images/` and `dashboard/`, where the committed copies sit, and the sample rows printed by the first `df_raw.head()` were cleared from the saved output, so the notebook does not republish customer rows. The analysis code is unchanged, and every other saved output is as it was run.

## The question

What is in these 9,994 order lines, and what does the cleaning step cost? Both sets of totals in this repository are real and they answer different questions: the source file is the raw extract, and the cleaned export is what the pipeline produces after its outlier step. The section on the pipeline says exactly what that step does, so every figure here can be traced to the sheet it came from or the step that changed it.

## The data

The source file is the Superstore extract: 9,994 lines, 5,009 orders, 793 customers and 1,862 products, ordered between 3 January 2016 and 30 December 2019. It arrives as `data/Sample - Superstore 2019.xls`, with the sheets Orders, People and Returns.

The workbook is the Sample - Superstore dataset, from the Kaggle upload by Vivek Chowdhury (https://www.kaggle.com/datasets/vivek468/superstore-dataset-final), which credits a Tableau community page as its upstream source. The published dataset has the same 9,994 rows with order dates from 3 January 2014 to 30 December 2017; the dates in this file run two years later, so they are shifted and the years here are not those of the original. It is not the author's own data.

Licence: the Kaggle page marks the dataset "Other (specified in description)" and the description does not grant a clear right to redistribute it. The file is included here as the working copy of this project. Anyone reusing it should confirm the terms themselves.

## How it is built

### The pipeline

| Class | What it does |
| --- | --- |
| `SuperstoreDataLoader` | Reads the `Orders` sheet with exception handling for a missing file, a bad sheet name or a corrupt workbook |
| `DataCleaner` | Median or mode fill for missing values, duplicate removal, text normalisation, date parsing, and IQR capping of Sales, Profit, Discount and Quantity. Each step is its own method, and `run_pipeline()` chains them |
| `FeatureEngineer` | Adds Profit Margin, Shipping Duration in days, and a quartile Sales Performance Category |
| `EDAAnalyzer` | Numeric summary, categorical summary and a group-by KPI helper that sorts descending |
| `KPIReportGenerator` | Ten business KPIs and a written text report |
| `MemoryOptimizer` | Downcasts numeric columns and turns low-cardinality text into categories, then reports the saving |

Every method wraps its work in `try`/`except` and raises a named error rather than failing silently.

### What the cleaning step does, and what the cap costs

The cleaning report from the run: 11 missing values filled, 0 duplicate rows, and outliers counted at 1,167 lines for Sales, 1,881 for Profit, 856 for Discount and 170 for Quantity. The method is `cap`, so those values are clipped to the IQR bounds instead of being dropped:

| Column | Q1 | Q3 | Lower bound | Upper bound | Lines clipped |
| --- | --- | --- | --- | --- | --- |
| Sales | 17.28 | 209.94 | -271.71 | 498.93 | 1,167 |
| Profit | 1.73 | 29.36 | -39.72 | 70.82 | 1,881 |
| Discount | 0.00 | 0.20 | -0.30 | 0.50 | 856 |
| Quantity | 2 | 5 | -2.50 | 9.50 | 170 |

That step is why the export shows $1,401,969.37 of sales rather than $2,297,200.86: 1,167 lines are cut down to $498.93 and the difference is $895,231.49, 39% of the raw revenue. It is also why the histogram, the boxplot and the scatter plot have a hard edge at $498.93 of sales and at $70.82 and -$39.72 of profit. That edge is the cap, not a plotting fault. Every chart and every KPI the notebook prints is computed on the capped data; the raw totals above are computed from the source sheet.

### The Excel dashboard

The workbook opens on a dashboard with three cards (Sum of Sales $2,297,200.86, Sum of Profit $286,397.02, Count of Order 9,994), four slicers (year, region, category, ship mode) and six charts: profit by category, profit by region, profit against loss as a doughnut, average profit by discount band, a profit bar by year, and profit and loss counts by region. The cards read the uncapped data and match the source file to the cent.

## What the numbers show

These figures are computed from the source `Orders` sheet, so they describe the retail data rather than the capped export.

**Technology earns the most and Furniture barely earns anything.** Technology is $836,154.03 of sales (36.4%) at a 17.40% margin, Office Supplies $719,047.03 (31.3%) at 17.04%, and Furniture $741,999.80 (32.3%) at 2.49%.

**Three sub-categories lose money on the source sheet and five carry the profit.** Tables lose $17,725.48, Bookcases $3,472.56 and Supplies $1,189.10. On the capped frame Tables is the only one in the red, at $1,111.59. The earners are Copiers ($55,617.82), Phones ($44,515.73), Accessories ($41,936.64), Paper ($34,053.57) and Binders ($30,221.76).

**Discount is the clearest driver of loss.** Average profit per line falls from $66.90 at no discount and $96.06 at up to 10%, to $24.74 at 10 to 20%, then below zero: -$45.68 at 20 to 30%, -$109.22 at 30 to 40% and -$298.70 at 40 to 50%. 1,871 of the 9,994 lines (18.7%) carry negative profit.

**West is the strongest region and Central the weakest.** West is $725,457.82 at a 14.94% margin, East $678,781.24 at 13.48%, South $391,721.90 at 11.93% and Central $501,239.89 at 7.92%.

**Sales grow, margin does not.** 2016 was $484,247.50 of sales at a 10.23% margin, 2017 $470,532.51 at 13.10%, 2018 $609,205.60 at 13.43% and 2019 $733,215.26 at 12.74%.

**Home Office is the smallest segment and the most profitable.** Consumer is $1,161,401.34 at 11.55%, Corporate $706,146.37 at 13.03% and Home Office $429,653.15 at 14.03%.

## Reproducing it

The notebook reads `data/Sample - Superstore 2019.xls` and its `Orders` sheet. It writes the cleaned CSV to `data/cleaned_superstore_data.csv`, the nine charts to `images/` and the KPI report to `dashboard/kpi-summary.txt`, which are the paths the committed copies sit at. Paths resolve from the repository root, so the notebook runs from the root or from `notebook/`.

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebook/superstore_pipeline.ipynb --output-dir /tmp/superstore-run
```

Run both from the repository root. The second executes all 43 cells and writes the three outputs in place. A re-run rewrites the nine chart files in place, and the notebook saves them without matplotlib's version stamp, so a run with the same matplotlib rendering reproduces the committed files byte for byte and `git status` stays clean. The cleaned CSV and the KPI report come out byte-identical too. `xlrd` reads the `.xls` workbook and SciPy does the skewness and kurtosis step; both are in `requirements.txt`. The dashboard is a separate artifact: open `dashboard/dashboard.xlsx` in Excel and use the slicers.

## Limitations

- **The workbook's dates do not match the source file.** All 9,994 rows differ. The workbook spans 2014-01-02 to 2019-07-10 against the file's 2016-01-03 to 2019-12-30, and 1,159 rows record a ship date earlier than their order date. The cause is not established: swapping day and month on the rows sampled would not move a year, and repairing it by refreshing the pivots would need Excel to recalculate, which would produce a rebuilt workbook rather than the one that was made. The year slicer and the profit-by-year chart are therefore unreliable. The money, quantity, customer, product, category, sub-category, region and ship mode columns match the source on all 9,994 rows, so the values behind the cards and the category, region and discount charts match the file when those charts are unfiltered; the dashboard screenshot in `images/` shows the slice the year slicer selects. The workbook is published as it is with this note.
- **The cap moves the totals.** The cleaned export is 39% below the source file on sales, by design, and the charts carry the cap's hard edge at $498.93.
- **Nothing refreshes automatically.** The export, the KPI report and the nine charts are the saved outputs of the run recorded in the notebook, and nothing in the repository reruns it.

## Where the numbers come from

Every figure in this file is either printed by the notebook in its saved outputs, written into `dashboard/kpi-summary.txt`, read from the workbook's pivot tables, or computed from `data/Sample - Superstore 2019.xls` with the same grouping. The case study marks which is which on each page.

---

Adham Reda · data analyst · Python, pandas, Matplotlib, Excel

---

Code in this repository is [MIT licensed](LICENSE). The written documents and images are © 2026 Adham Reda. The dataset is not covered by the MIT licence; see The data above.
