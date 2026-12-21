# Daily Sales Forecast for a Pharmacy Chain

A 30-day, item-level daily sales forecast for a European pharmacy chain. The project covers data quality checks, business insights and a global LightGBM model, all in one notebook, with a written report.

> **Data is not included.** The raw sales data and the forecast output were left out of this repository for privacy reasons. The notebook shows the full workflow and its saved outputs, but you cannot re-run it without the data.

## Repository

| File | Content |
|---|---|
| `NguyenMinhDuc_DS_Test.ipynb` | Full pipeline: loading, anomaly checks, cleaning, insights, item selection, model, backtest and forecast |
| `report.pdf` / `report.tex` | Written report with every table and figure |
| `figures/` | Charts used in the report |
| `requirements.txt` | Python dependencies |

## Data

About 398K rows of daily sales by store and item, from 15 Mar 2017 to 30 Mar 2019: 48 stores, 83 items and 7 categories.

**`sales_data.csv`** (semicolon-separated, decimal comma)

| Column | Description |
|---|---|
| `date` | Sales day |
| `store` | Anonymised store code |
| `item` | Anonymised item code |
| `qty` | Units sold by the store that day |
| `unit_price` | Unit price in EUR (known in advance) |
| `item_category` | Product category (each item belongs to exactly one) |

**`store_master.csv`**: `store`, `latitude`, `longitude` (optional; not used by the model).

**Target:** `qty` summed over all stores, per item and per day (ITEM/DAY), forecast for 31 Mar – 29 Apr 2019.

## Data quality

The data has no missing values or duplicates, but it does contain business anomalies:

| Issue | Handling |
|---|---|
| 1 row with qty = 0 and price 0 | Dropped |
| 60 rows with zero price on 3 items, on the same days across many stores (a pricing-system error) | Kept the qty; replaced the price with that item's median price on the day |
| 25 Dec has no rows | Marked as closed and left out of training |
| Christmas Eve, New Year's Eve and Holy Saturday: only 15–21 stores open, 15–38% of normal volume | Combined into one `is_eve` flag |
| 3 Mar 2018: 50% of normal volume, not a holiday | Left out of training |
| 7 stores closed together on 31 Jan 2018; 3 stores opened in H2 2018 | Kept; added a store-coverage feature |
| 13 store–item pairs with repeated fixed quantities (look like standing batch orders) | Kept; measured per item and used in item selection |
| 516 demand spikes (robust z > 10) at normal prices | Kept as real demand |

## Business insights

- **Revenue grew +7.7% YoY** (491.9M → 529.8M EUR over equal 365-day windows). Items sold in both years grew +6.0%. Eight items launched in Apr–May 2018 added 75.3M EUR (14.2% of revenue), which more than made up for 56.7M EUR lost on discontinued items.
- **Category 13 is the core:** 55.6% of revenue, +8.9%. Categories 19 (+24.4%) and 22 (+36.6%) grow fastest. Categories 14 (−4.4%) and 15 (−19.8%) are shrinking.
- **Revenue is spread across many items:** the top 10 items make only 28.4% of revenue, and 46 items are needed to reach 80%. This supports one global model shared by all items.
- **Seasonality:** sales peak in May–July and are lowest in December. Saturday is the weakest day (index 0.82) and Sunday the strongest (1.10).

## Choosing the 10 items

Items were ranked by **12-month revenue** rather than units, because unit prices differ almost ninefold. An item was then kept only if it:
1. was still sold in the last 7 days of the data,
2. was first sold before 1 Mar 2018, so the model has seen one April season, and
3. has at most 20% of its volume from batch-like orders.

The items were not filtered for stability, so volatile high-value items stay in. The 10 selected items (186, 416, 385, 179, 48, 163, 410, 127, 436, 433) are all class A and cover **26.8% of revenue**.

## Model

A **global LightGBM** model is trained on all 10 items together. I chose it over ETS/ARIMA because it can use calendar, price and store-coverage features, it learns across items, and it is light to install.

- **Direct 30-day forecast:** every feature for day *t* uses only data from day *t−30* or earlier. This rules out leakage by design, and errors do not build up from one day to the next.
- **Relative target:** `y = qty_t / base_t`, where base is the mean over days *t−57…t−30*. Tree models cannot extrapolate a trend, so predicting a ratio lets the forecast follow growth.
- **Loss:** L1, with sample weight = base. This directly minimises WAPE.
- **Features:** same-weekday lags (30/35/42 days), yearly lags (364/371 days), last year's seasonal ratio, latest-week mean, price ratio, store count, weekday, month, holiday/eve flags, and item ID.
- **Parameters:** 500 trees, learning rate 0.03, 15 leaves, 80% row and column subsampling. They were set by hand and not tuned on the backtest.

## Results

Rolling-origin backtest with 3 folds of 30 days each (Jan, Feb and Mar 2019). The metric is **WAPE** = Σ|y − ŷ| / Σy.

| Fold | LightGBM | Naive DOW | YoY growth |
|---|---|---|---|
| 31 Dec – 29 Jan | **25.9%** | 35.5% | 32.9% |
| 30 Jan – 28 Feb | **15.9%** | 17.2% | 20.2% |
| 1 – 30 Mar | 12.0% | **11.6%** | 15.0% |
| **Overall** | **17.8%** | 21.1% | 22.4% |

- LightGBM cuts error by **15.8%** compared with the best baseline and is best on 6 of the 10 items.
- The model uses the same-weekday lags most. The yearly-seasonality features together account for about 38% of the gain.
- The YoY baseline fails on 30 Mar 2019, because the same day a year earlier was Holy Saturday. Easter moves every year; the explicit eve flag handles this.

**Forecast for 31 Mar – 29 Apr 2019:** 435,123 units in total, **+4.2%** on the last 30 days and **+12.2%** on the same period last year. On Holy Saturday (20 Apr) the forecast drops to about 43% of an average day.

## Limitations and next steps

- Lags of 30+ days make the model slow to react to turning points. Next step: separate models per forecast week, with shorter lags for the first week.
- Stock-outs hide real demand. Stock or out-of-stock data would help.
- Only one Holy Saturday is available for training, and no April could be backtested.
- The forecasts are point forecasts only. Quantile forecasts (e.g. P90) would support safety-stock decisions.
- Further work: hyperparameter tuning with time-series cross-validation, extending the model to all items, regional holidays and weather, and forecasts for new products.

## Running

```bash
pip install -r requirements.txt
# place sales_data.csv and store_master.csv in data/
jupyter notebook NguyenMinhDuc_DS_Test.ipynb
```

Python 3.10+. The notebook writes `forecast.csv` and the charts to `figures/`.
