# data-analyst-five-project
# Task 5: Exploratory Data Analysis (EDA) - Diamonds Dataset

## Objective
Extract insights from data using visual and statistical exploration, and find patterns, trends and anomalies.

## Dataset
`diamonds.csv` - 53,940 diamonds with 10 columns: `carat`, `cut`, `color`, `clarity`, `depth`, `table`, `price`, `x`, `y`, `z`
(source: the classic Diamonds dataset from the seaborn-data repository).

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Jupyter Notebook

## What I Did
1. **Inspected the data** with `.info()`, `.describe()` and `.value_counts()`.
2. **Cleaned the data:** removed 146 duplicates, rows with zero dimensions and 3 rows with impossible sizes (about 0.3% of data).
3. **Univariate analysis:** histograms, boxplots and count plots.
4. **Handled skewness** with log, square-root and Box-Cox transformations.
5. **Bivariate analysis:** scatterplots and grouped boxplots; explained a cut/colour/clarity vs price paradox by controlling for carat.
6. **Multivariate analysis:** correlation heatmap, pairplot and a clarity x colour heatmap.
7. **Detected multicollinearity** using correlation and VIF.
8. Wrote observations for every visual, a summary of findings, and answers to the interview questions.

## Key Findings
- `price` (skew 1.62) and `carat` (1.11) are right-skewed; log transform reduces price skew to 0.12.
- `carat` is the strongest driver of price (r = 0.92), with a power-law shape (straight line on log-log axes).
- Ideal cut and best colours look cheaper overall only because they are lighter stones. At equal weight (0.9-1.1 carat), better colour and clarity cost much more.
- `carat`, `x`, `y`, `z` are highly collinear (r about 0.95-0.98, VIF up to about 495); keep `carat`, drop the rest.
- `depth` and `table` have almost no linear relationship with price.
- Anomalies: carat spikes at round numbers, dimension typos (0 mm and 31.8 mm), about 6.5% genuine high-price outliers.

## Repository Structure
```
.
├── EDA_Diamonds_Task5.ipynb   # Jupyter Notebook (code + charts + observations)
├── EDA_Report_Task5.pdf       # PDF report of findings
├── diamonds.csv               # Dataset
├── images/                    # All charts saved from the notebook
├── requirements.txt
└── README.md
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook EDA_Diamonds_Task5.ipynb
```
Run all cells from top to bottom. Charts are saved in the `images/` folder.
