# Global Superstore: E-commerce Sales & Profitability Dashboard

An interactive **5-page Power BI dashboard** that analyses **51,290 order lines (2012-2015)** for a multinational
e-commerce retailer. It helps executives, regional managers, finance and operations answer questions about
**sales, profitability, customers and shipping**, filtered by year, market, segment and category.

**Tools:** Power BI Desktop | DAX | Excel | PowerPoint

---

## Dashboard Preview

| Executive Overview | Sales Breakdown |
|---|---|
| ![Executive Overview](images/executive-overview.png) | ![Sales Breakdown](images/sales-breakdown.png) |

| Product & Profitability | Customer & Market |
|---|---|
| ![Product and Profitability](images/product-profitability.png) | ![Customer and Market](images/customer-market.png) |

| Shipping & Operations |
|---|
| ![Shipping and Operations](images/shipping-operations.png) |

---

## Business Problem

Leadership reviewed performance through static spreadsheets. The client needed a self-service dashboard so that
each team could answer its own questions without waiting for a periodic report. The BRD lists **10 business
questions**:

| Theme | Questions |
|---|---|
| Sales Performance | What are total sales, profit and orders, and how have they changed over time? Which markets and regions earn the most revenue? How do sales and profit break down by category and sub-category? |
| Profitability | How does discount relate to profit? Which are the top 10 products by sales and by profit? Where is profit margin weak by region and category? |
| Customer | How are sales split across segments, and who are the top customers? How many customers and what average order value does each market have? |
| Operations | What does shipping cost as a share of sales, and how long does delivery take, by ship mode and market? How are orders spread across priority levels? |

---

## Dataset

| Item | Value |
|---|---|
| Source | Global Superstore dataset, `Orders` sheet |
| Size | 51,290 rows x 24 columns |
| Period | 1 Jan 2012 to 31 Dec 2015 |
| Coverage | 5 markets, 23 regions, 165 countries, 3 categories, 17 sub-categories, 3,788 products |
| Orders / customers | 25,728 orders, 796 customers |

**Data notes**
- **Grain is the order line.** `Order ID` repeats across products, so orders are counted with `DISTINCTCOUNT`.
- **Customers are counted by Customer Name (796).** `Customer ID` has 17,415 values (up to 35 per name), so
  counting it would overstate customers about 22 times.
- **Negative profit is kept.** 24.5% of lines lose money; these are real outcomes, not errors.
- **Postal Code** is only filled for US rows and was not imputed.
- All time analysis uses **Order Date**.

---

## Data Model and DAX

**Model:** `Orders` (fact table) + `Date` (calculated date table) + `_Measures` (measures table).

| Measure | Purpose |
|---|---|
| Total Sales, Total Profit, Total Orders, Total Customers | Core KPIs |
| Profit Margin %, Avg Order Value, Avg Discount % | Efficiency and discounting |
| Shipping Cost % of Sales, Avg Shipping Cost per Order | Shipping cost |
| Avg Shipping Delay (Days) | Delivery speed (Ship Date minus Order Date) |
| Delayed Shipping by Ship Mode, Delayed Orders% | Late orders against ship-mode thresholds |

```dax
Total Customers = DISTINCTCOUNT ( Orders[Customer Name] )
Profit Margin % = DIVIDE ( [Total Profit], [Total Sales], 0 )
Avg Order Value = DIVIDE ( [Total Sales], [Total Orders], 0 )
Shipping Cost % of Sales = DIVIDE ( SUM ( Orders[Shipping Cost] ), [Total Sales], 0 )
Delayed Orders% = DIVIDE ( [Delayed Shipping by Ship Mode], [Total Orders] )
```

*Delay thresholds are an analyst assumption: Standard Class more than 5 days, Second Class more than 3,
First Class more than 2, Same Day more than 0.*

---

## Report Pages

| Page | What it answers |
|---|---|
| **Executive Overview** | KPI cards, sales and profit trend by month, slicers (Year, Market, Segment, Category) |
| **Sales Breakdown** | Sales by market, region and category; sub-category matrix and decomposition tree |
| **Product & Profitability** | Top 10 products, profit by sub-category, profit vs discount, margin by region and category |
| **Customer & Market** | Sales by segment, top 10 customers, average order value by market, market performance table |
| **Shipping & Operations** | Delay by ship mode and market, shipping cost vs sales, orders by priority |

Navigation buttons link all pages, and a custom theme keeps the design consistent.

---

## Key Insights

1. **Strong growth, flat margin.** Sales grew 90%, from $2.26M (2012) to $4.30M (2015), and profit doubled from
   $249K to $504K. Margin stayed between 11.0% and 11.9% every year (total: $12.64M sales, $1.47M profit,
   11.6% margin).
2. **Discounts are the main profit leak.** 24.5% of order lines (12,544) lose money, about $921K in total.
   Margin is 25.3% with no discount, turns negative at 20-30%, and reaches -32.4% at 30-50% and -111% above 50%.
   Lines discounted over 30% cause about **88% of all losses** (this is an association, not proof of cause).
3. **Furniture lags.** Furniture margin is 6.9% against about 14% for Technology and Office Supplies.
   Tables lose $64K on $757K of sales.
4. **The biggest market is not the most profitable.** Asia Pacific has the highest sales ($4.04M) but a 10.0%
   margin; Europe earns 13.7%. Central Asia (-37.7%), Western Africa (-29.0%) and Western Asia (-17.0%)
   lose money overall.
5. **Top sellers are not always top earners.** Apple Smart Phone, Full Size leads sales ($86.9K) but earns a
   6.8% margin. The Canon imageCLASS 2200 Advanced Copier earns the most profit ($25.2K).
6. **Customers are widely spread.** The top 10 customers (of 796) account for only 2.7% of sales. Africa's
   average order value ($343) is 40% below Asia Pacific's ($571).
7. **Shipping speed depends on ship mode, not market.** Average delay is about 4 days in every market, but is
   5.0 days for Standard Class against about 0 for Same Day. Faster modes cost more relative to sales
   (8.2% for Standard, 17.4% for Same Day). About 32% of orders ship later than their ship-mode threshold.

## Recommendations

- Require approval for discounts above 20-30%.
- Review Furniture pricing, starting with Tables.
- Review Central Asia, Western Africa and Western Asia before investing more.
- Rank promotions by profit, not just sales.
- Price Same Day and First Class shipping to cover their higher cost.

## Future Improvements

- Prior-year and year-on-year comparison on the KPI cards
- Slicers and tooltip pages on every report page, and filter-aware titles
- Returns analysis using the Returns sheet
- Delivery targets agreed with Operations for late-order tracking
- Sales forecasting, scheduled refresh and row-level security by region

---

## Repository Contents

```
.
├── Global_Superstore_Dashboard.pbix          Power BI report
├── docs/
│   ├── BRD_Global_Superstore.md              Business Requirement Document
│   └── Global_Superstore_Client_Presentation.pptx   Client presentation (10 slides)
├── data/
│   └── global_superstore_2016.xlsx           Source data (Orders sheet used)
├── images/                                   Dashboard screenshots
└── README.md
```

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Global_Superstore_Dashboard.pbix` and open it.
3. If Power BI asks for the data source, point it to `data/global_superstore_2016.xlsx` (the `Orders` sheet).

## Author

**Samad**: Data Analytics / Data Science Mentor
