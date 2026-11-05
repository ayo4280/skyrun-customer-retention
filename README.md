# SkyRun Customer Retention: Cohort Analysis and RFM Segmentation

Amdari internship project · Ayodele Sodiya · November 2026

## Business problem

SkyRun Inc. is an e-commerce company selling fashion, electronics, home goods, beauty and wellness products. It wins
new customers well but keeps too few of them: many first-time buyers never order again, which weakens customer
lifetime value and makes acquisition spending harder to justify.

This project measures retention by monthly cohort, finds when customers drop off, segments customers by purchasing
behaviour, and turns the findings into recommendations for loyalty, personalisation and re-engagement.

## Key findings

| Finding | Evidence |
|---|---|
| Most new customers do not return | About **80%** of a new cohort makes no purchase the following month; **34%** of customers ordered only once |
| Retention is low but stable | Month-1 retention stays between **15% and 24%** across 2025 cohorts, with no downward trend |
| Returning takes time | Median gap between first and second order is **50 days**; only **22.6%** reorder within 30 days |
| Value is concentrated | **Loyal** customers are 26% of customers but bring **62%** of revenue |
| Retention drives value, not basket size | One-time and repeat buyers spend the same per order (~$57k vs ~$56k); repeat buyers' median total spend is **4.5 times** higher |
| Many customers are at risk or gone | **13.5%** At-risk, **24.5%** Lapsed; **56.7%** of one-time buyers inactive for 90+ days |
| Cancellations are high | **14.8%** of invoices are cancellations |

![Retention heatmap](outputs/figures/06_retention_heatmap.png)

![Customer segments](outputs/figures/10_rfm_segments.png)

## Recommendations

1. **Second-purchase programme** for recent one-time buyers, 2 to 4 weeks after the first order. KPI: month-1 retention.
2. **Loyalty tiers** for Loyal and High-value customers. KPI: revenue share of Loyal customers.
3. **Win-back campaign** for At-risk customers after 60 to 90 days without an order. KPI: reactivation rate.
4. **Personalised recommendations** for Occasional buyers. KPI: orders per customer per quarter.
5. **Low-cost re-engagement** only for Lapsed customers. KPI: cost per reactivated customer.
6. **Investigate cancellations.** KPI: cancellation rate.
7. **Track retention monthly** with the cohort heatmap and KPI baseline in the notebook.

Start with 1 and 3: they target the largest losses and show results within one to two months.

## Data

Synthetic transaction data provided for the project: 541,909 order lines from 1 December 2024 to 9 December 2025,
with invoice, date, customer ID, product code, product category, quantity, unit price and country. The dataset is not
stored in this repository.

After cleaning: **397,924** order lines, **18,536** orders and **4,339** customers.

## Method

The project follows CRISP-DM:

1. **Data understanding:** structure, coverage and quality checks.
2. **Cleaning:** removed cancelled ("C") and adjustment ("A") invoices and rows without a customer ID; converted dates;
   built revenue and month features.
3. **Exploratory analysis:** monthly volumes and revenue, customer spending, purchase frequency, country and category.
4. **Cohorts:** customers grouped by month of first purchase.
5. **Retention analysis:** retention table and heatmap, average retention curve, month-1 trend, time to second order,
   90-day inactivity.
6. **RFM segmentation:** quintile scores and six business segments (Loyal, High-value, Occasional, Recent one-time,
   At-risk, Lapsed), checked against K-Means clustering (k = 4).
7. **Insights and recommendations:** customer value inputs for CLV, findings, recommendations and a KPI baseline.

Every decision and its reason is recorded in [docs/decisions_log.md](docs/decisions_log.md).

## Limitations

- Quantities and prices are synthetic (evenly spread from 1 to 100), so revenue figures are for comparison, not
  actual revenue. Currency is not stated and is treated as USD.
- About 12 months of data rather than the 18 in the brief. The December 2024 cohort includes earlier customers and
  December 2025 is partial, so both are excluded from cohort comparisons.
- Country and product category appear randomly assigned, so geographic and category segmentation were not possible.
- No marketing cost data, so CAC could not be measured; customer value is used to show the affordable ceiling instead.
- The analysis shows when customers leave, not why.

## Repository structure

```
skyrun-customer-retention/
├── data/                  dataset location (not committed)
├── docs/
│   └── decisions_log.md   decisions and reasons
├── notebooks/
│   └── 01_skyrun_retention_analysis.ipynb
├── outputs/
│   └── figures/           charts saved by the notebook
├── reports/
│   └── business_summary.md
└── README.md
```

## How to run

1. Upload the dataset to Google Drive as `MyDrive/skyrun/Skyrun_dataset.csv`.
2. Open `notebooks/01_skyrun_retention_analysis.ipynb` in Google Colab (use the **Open in Colab** button).
3. Select **Runtime → Run all** and allow access to Google Drive. Charts are saved to `MyDrive/skyrun/figures`.

To run locally, place the dataset at `data/Skyrun_dataset.csv` and run the notebook from the `notebooks` folder.

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter / Google Colab · Git and GitHub
