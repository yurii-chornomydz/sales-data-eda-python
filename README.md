# B2B Sales Analysis in Python: Exploratory Data Analysis

Exploratory analysis of international B2B sales (2010-2017) in Python: data cleaning, merging three tables, KPIs, profit by product category, region, country and sales channel, delivery time and seasonality.

## Data

Three tables from a training dataset:

- `events.csv`: 1,330 orders, 10 columns (dates, priority, country code, product, channel, units, price, cost). Orders from 2010-01-01 to 2017-07-23.
- `products.csv`: 12 product categories.
- `countries.csv`: 249 countries with region and sub-region.

## What was done

1. Data overview: structure, size and keys for joining the tables
2. Data cleaning: missing values, data types, duplicates, anomalies
3. Merging the tables into one dataframe (1,330 rows, no rows lost)
4. KPIs: revenue, cost, profit, average order value, geography
5. Profit by category, region, country and sales channel
6. Delivery time analysis (ship date minus order date)
7. Correlation between delivery time and profit
8. Sales dynamics by month
9. Day-of-week effect and seasonality
10. Final report with recommendations

## Tools

- Python: pandas, numpy, matplotlib, seaborn
- Google Colab

## Key findings

- **Scale:** revenue $1.70B, cost $1.20B, profit $501.8M (margin about 29.4%). The average order is $1.28M, so this is large wholesale (B2B), not retail.
- **Categories:** Cosmetics bring the most profit ($92.7M). Office Supplies have the highest revenue ($402.2M) and $78.0M profit. Fruits give the lowest profit ($1.4M) even though about 592K units were sold.
- **Geography:** among orders with a known country, Europe gives 94.7% of profit ($449.0M) and Asia 5.3% ($25.2M). The business depends heavily on one region.
- **Sales channels:** online and offline are almost equal: offline 667 orders and $253.9M profit, online 663 orders and $248.0M profit.
- **Delivery:** average time from order to shipment is 24.8 days (from 0 to 50) and is similar across categories, regions and top countries.
- **Delivery vs profit:** Pearson correlation is 0.06, so there is no linear link between shipping time and profit.
- **Time patterns:** no clear seasonality and no strong day-of-week effect. Monthly profit jumps between about $2M and $10M, which looks like big periodic contracts.

## Recommendations

- Grow sales of high-margin Cosmetics.
- Review prices or minimum order size for Fruits, which sell in large volume but earn almost nothing.
- Reduce the dependence on Europe by looking for distributors in Asia.
- Consider faster shipping for perishable categories (Fruits, Vegetables).

## Limitations

- 82 orders (6.2%) have no country, so they are left out of the geographic analysis.
- 2 missing values in Units Sold were filled with the median.
- Only two macro-regions (Europe and Asia) are present in the data.
- Pearson correlation shows only a linear link, and the data comes from a training dataset.
