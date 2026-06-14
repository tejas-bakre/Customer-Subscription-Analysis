# Customer Subscription Analysis

An exploratory data analysis (EDA) of customer subscription behaviour using a multi-table dataset sourced from [Kaggle](https://www.kaggle.com/datasets/gsagar12/dspp1).

---

## What this project looks at

The dataset tracks customers of a subscription business across four related tables. The analysis works through the data from raw load to cleaned, merged form, and then explores a few questions that matter to a subscription business:

- **When do customers sign up?** Monthly and yearly sign-up volumes reveal a clear growth trend and a seasonal pattern, more customers join in the first half of the year than the second.
- **Who are the customers?** Age distributions broken out by product and gender show that the core customer base sits between 50 and 70 years old, regardless of which product they chose or their gender.
- **How long do subscriptions last?** A duration column is derived so retention questions can be explored further.

---

## Dataset

| File | Description |
|---|---|
| `data/customer_info.csv` | One row per customer — ID, age, gender |
| `data/customer_product.csv` | Subscription records — product, sign-up date, cancellation date |
| `data/customer_cases.csv` | Support and sign-up interaction log |
| `data/product_info.csv` | Product catalogue — price, billing cycle |

The data covers sign-ups from January 2017 through December 2021, with a snapshot date of 1 February 2022 used as the placeholder cancellation date for still-active subscriptions.

---

## Project structure

```
Customer-Subscription-Analysis/
├── data/
│   ├── customer_info.csv
│   ├── customer_cases.csv
│   ├── customer_product.csv
│   └── product_info.csv
├── Customer_Subscription_Analysis.ipynb
└── README.md
```

---

## Running the notebook

### Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- jupyter

Install everything at once:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Steps

1. Clone or download the repository.
2. Make sure the `data/` folder sits next to the notebook (the structure above).
3. Launch Jupyter:

```bash
jupyter notebook Customer_Subscription_Analysis.ipynb
```

4. Run all cells top to bottom (`Kernel → Restart & Run All`).

---

## Key findings

- **Growth** – Sign-up volume increases each year from 2017 to 2021.
- **Seasonality** – Months 1–6 consistently out-perform months 7–12 for new sign-ups.
- **Demographics** – Both products attract a similar age profile (50–70), suggesting the product line targets the same demographic segment regardless of billing frequency.
- **Support contacts** – A significant portion of customers never contacted support at all. Those who did sometimes reached out multiple times, visible as repeated customer IDs with `reason = support` on different dates.

---

## Notes on data quality

- The raw CSVs include an unnamed index column that is dropped during loading.
- Cancellation dates are `NaN` for active subscriptions; these are filled with `2022-02-01` (the snapshot date) and flagged with an `ongoing_case` boolean column so they can be separated from true cancellations when needed.
- Date columns arrive as strings and are parsed to `datetime` objects at daily precision.
