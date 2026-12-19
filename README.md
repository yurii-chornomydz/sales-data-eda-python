# B2B Sales Analysis in Python: Exploratory Data Analysis

Exploratory analysis of international B2B sales (2010-2017) in Python: data cleaning, merging three tables, KPIs, profit by product category, region, country and sales channel, delivery time and seasonality.

## Data

Three tables from a training dataset:

- `events.csv`: 1,330 orders, 10 columns (dates, priority, country code, product, channel, units, price, cost). Orders from 2010-01-01 to 2017-07-23.
- `products.csv`: 12 product categories.
- `countries.csv`: 249 countries with region and sub-region.

## What was done

1. Data overview: structure, size and keys for joining the tables
2. Data cleaning:
   - filled missing values (82 country codes, 2 `Units Sold`, 1 region)
   - converted dates to datetime
   - found hidden text duplicates in `Sales Channel` (`Online` vs `online`) and merged them
   - fixed the Namibia country code `NA`, which pandas reads as a missing value by default
   - checked anomalies (negative values, loss-making orders, shipping before order date)
3. Merging the tables into one dataframe (1,330 rows, no rows lost, join keys validated)
4. KPIs: revenue, cost, profit, average order value, geography
5. Profit and margin by category, region, country and sales channel
6. Delivery time analysis (ship date minus order date)
7. Correlation between delivery time and profit
8. Sales dynamics by month
9. Day-of-week effect and seasonality
10. Final report with recommendations

## Tools

- Python: pandas, numpy, matplotlib, seaborn
- Google Colab

## How to run

Put `events.csv`, `products.csv` and `countries.csv` in the same folder as the notebook (in Google Colab the notebook reads them from Google Drive, folder `Mate`; change `DATA_DIR` in the first cell if needed) and run all cells.

## Key findings

- **Scale:** revenue $1.70B, cost $1.20B, profit $501.8M (margin about 29.4%). The average order is $1.28M, so this is large wholesale (B2B), not retail.
- **Categories:** Cosmetics bring the most profit ($92.7M, margin about 40%). Office Supplies have the highest revenue ($402.2M) and $78.0M profit, but a below-average margin (about 19%). Clothes have the highest margin (about 67%), Meat the lowest (about 14%).
- **Fruits:** the lowest profit ($1.4M) even though about 592K units were sold. The unit price is only about $9, so revenue is just $5.5M. The margin (about 26%) is close to average.
- **Geography:** among orders with a known country, Europe gives 94.7% of profit ($449.0M) and Asia 5.3% ($25.2M). The business depends heavily on one region. Andorra is the top country by profit, Ukraine is second; the gap between the top 5 countries is small.
- **Sales channels:** online and offline are almost equal: offline 667 orders and $253.9M profit, online 663 orders and $248.0M profit.
- **Delivery:** average time from order to shipment is 24.8 days (from 0 to 50) and is similar across categories (about 21 to 27 days), regions and top countries.
- **Delivery vs profit:** Pearson correlation is 0.06, so there is no linear link between shipping time and profit.
- **Time patterns:** profit is spread fairly evenly across days of the week ($64M to $79M). Monthly profit jumps between about $2M and $11M and shows no single seasonal pattern.

## Recommendations

- Grow sales of high-margin categories such as Cosmetics and Clothes.
- Review prices or minimum order size for Fruits: high volume, very low price per unit.
- Reduce the dependence on Europe by looking for distributors in Asia.
- Check the sales structure in Ukraine (second by profit) and the potential for growth there.
- Shipping speed could be tested for perishable categories (Fruits, Vegetables). This is a hypothesis: the data has no information about spoilage or customer complaints.

## Limitations

- 82 orders (6.2%, about 5.5% of profit) have no country, so they are left out of the geographic analysis.
- 2 missing values in Units Sold were filled with the median.
- Only two macro-regions (Europe and Asia) are present in the data.
- Only 1,330 orders over 7.5 years with an average order above $1M: monthly totals depend on a few large deals, so the data is not enough to confirm or rule out seasonality.
- Pearson correlation shows only a linear link, and the data comes from a training dataset.
