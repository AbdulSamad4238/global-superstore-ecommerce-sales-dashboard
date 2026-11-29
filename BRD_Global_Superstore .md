# Global Superstore: Business Requirement Document

| | |
|---|---|
| **Project** | Global Superstore: E-commerce Sales & Profitability Dashboard (Power BI) |
| **Client** | Global Superstore |
| **Document** | Business Requirement Document (BRD) and Data Understanding |
| **Version** | 1.0 |
| **Prepared by** | Samad |
| **Date** | November 2026 |

---

## 1. Background and Business Understanding

### 1.1 Background
Global Superstore is a multinational e-commerce retailer that sells Furniture, Office Supplies and Technology products
to Consumer, Corporate and Home Office customers across five world markets: Africa, Asia Pacific, Europe,
LATAM and USCA. The business ships tens of thousands of order lines each year using four shipping modes and
handles orders at four priority levels.

Leadership currently reviews performance through static spreadsheets that are prepared periodically. Regional
managers, finance and operations teams depend on these reports and cannot explore the numbers themselves.
Questions that fall outside the standard report have to be raised with the reporting team and wait for the
next cycle.

### 1.2 Business Understanding
To manage a retail business across many markets, leadership needs to see, in one place:

- **Sales:** how much revenue is generated, and where it comes from (market, region, category, product)
- **Profitability:** how much of that revenue turns into profit, and where profit is weak or negative,
  including the effect of discounting
- **Customers:** who the customers are, how valuable each segment is, and how concentrated sales are
- **Operations:** how quickly orders are shipped, what shipping costs relative to sales, and how orders are
  distributed by priority

Sales and profit do not always move together. A market, category or product with high sales can still earn
little or lose money, so the reporting must show revenue and profitability side by side.

---

## 2. Objective

Deliver an interactive, self-service Power BI dashboard that lets stakeholders monitor **sales,
profitability, customer value and shipping performance**, and filter the results by **year, market,
segment and product category**, so that they can answer their own business questions without waiting for a
periodic report.

---

## 3. Stakeholders

| Stakeholder | Primary interest |
|---|---|
| Executive Leadership | Overall sales and profit health, and the trend over time |
| Regional Sales Managers | Performance by Market and Region |
| Merchandising | Category, Sub-Category and Product performance |
| Finance | Margins, and the impact of discounting on profit |
| Customer Success / Marketing | Customer value and segment behaviour |
| Operations / Logistics | Shipping cost and delivery speed |

---

## 4. Scope

### 4.1 In scope
- A data model built on one fact table (Orders), with a Date table and a table for DAX measures
- A multi-page interactive Power BI report covering Executive Overview, Sales Breakdown,
  Product and Profitability, Customer and Market, and Shipping and Operations
- Filter controls (slicers) for year, market, segment and category
- Page navigation and one consistent visual theme across all pages
- A presentation to the client explaining the insights, key numbers and recommended future improvements

### 4.2 Out of scope
- Forecasting and predictive modelling
- Real-time or scheduled data refresh
- Row-level security
- Blending with external data
- Analysis of the Returns and People sheets in the source workbook

These items are flagged as potential enhancements for a future phase.

### 4.3 Assumptions
- The supplied Orders table is the single source of truth.
- All time-based analysis uses **Order Date**.
- Negative profit values are genuine business results and are included in all analysis.

---

## 5. Business Problem Statements

The dashboard must answer the following questions.

### Sales Performance
1. **BRD-01:** What are the business's total sales, profit and number of orders, and how have sales and
   profit changed over time?
2. **BRD-02:** Which Markets and Regions generate the most revenue?
3. **BRD-03:** How do Sales and Profit break down by Category and Sub-Category?

### Profitability
4. **BRD-04:** How does the Discount % relate to Profit? Does heavier discounting go with weaker profit?
5. **BRD-05:** Which are the Top 10 products by Sales, and which are the Top 10 by Profit?
6. **BRD-06:** What is the Profit Margin % in each Region and Category, and where is profitability weak?

### Customer
7. **BRD-07:** How are Sales split across customer Segments, and who are the top customers by value?
8. **BRD-08:** How many unique customers does each Market have, and what is its Average Order Value?

### Operations
9. **BRD-09:** What does shipping cost as a percentage of sales, and how long does delivery take, by Ship Mode
   and by Market?
10. **BRD-10:** How are orders distributed across Order Priority levels?

---

## 6. Data Understanding

### 6.1 Source and Volume
The client supplied one workbook (`global_superstore_2016.xlsx`). The **Orders** sheet is the data source for
this project. The workbook also holds Returns, People and two empty sheets, which are out of scope.

| Item | Value |
|---|---|
| Rows | 51,290 |
| Columns | 24 |
| Order Date range | 1 Jan 2012 to 31 Dec 2015 |
| Distinct orders | 25,728 |
| Distinct customers (by Customer Name) | 796 |
| Markets / Regions / Countries | 5 / 23 / 165 |
| Categories / Sub-Categories / Products | 3 / 17 / 3,788 |
| Segments | 3 (Consumer, Corporate, Home Office) |
| Ship Modes | 4 (Standard Class, Second Class, First Class, Same Day) |
| Order Priority levels | 4 (Low, Medium, High, Critical) |

### 6.2 Grain
The table is at **order-line grain**: each row is one product within one customer order. `Row ID` is the
unique identifier of a row. `Order ID` is **not** unique per row, because an order containing several products
creates several rows with the same Order ID. Therefore:

- **Number of orders** = distinct count of Order ID
- **Number of line items** = row count

These are different metrics and are labelled accordingly.

### 6.3 Data Dictionary

| Column | Type | Description / Notes |
|---|---|---|
| Row ID | Integer | Unique row-level identifier |
| Order ID | Text | Order reference; repeats across multi-product orders |
| Order Date | Date | Date the order was placed; basis for all time analysis |
| Ship Date | Date | Date the order was shipped; used to calculate shipping delay |
| Ship Mode | Text | Standard Class, Second Class, First Class, Same Day |
| Customer ID | Text | Customer identifier (see 6.4) |
| Customer Name | Text | Customer name; one customer can place many orders |
| Segment | Text | Consumer, Corporate, Home Office |
| Postal Code | Decimal | Populated only for the United States portion of the data |
| City / State / Country | Text | Delivery location |
| Region | Text | Sub-division of Market |
| Market | Text | Top-level geography: Africa, Asia Pacific, Europe, LATAM, USCA |
| Product ID | Text | Product identifier |
| Category | Text | Furniture, Office Supplies, Technology |
| Sub-Category | Text | Product group within a Category |
| Product Name | Text | Product description. Category, Sub-Category and Product Name form a natural hierarchy |
| Sales | Decimal | Sales value of the line |
| Quantity | Integer | Units on the line |
| Discount | Decimal | Stored as a proportion, e.g. 0.2 = 20% (range 0 to 0.85) |
| Profit | Decimal | Profit on the line; can be negative |
| Shipping Cost | Decimal | Cost of shipping the line |
| Order Priority | Text | Low, Medium, High, Critical |

### 6.4 Data Quality Observations and Assumptions

| Observation | Treatment |
|---|---|
| **Postal Code** is populated for only 9,994 of 51,290 rows, all in the United States | Expected, not a defect. Not imputed |
| **Order ID is not the grain** of the table | Orders counted with a distinct count; lines counted by rows |
| **Profit can be negative** (about one in four lines) | Genuine outcomes, such as heavily discounted lines. Kept in all analysis |
| **Customer ID does not identify a person:** 17,415 distinct IDs against 796 distinct Customer Names (up to 35 IDs per name) | Customers are counted by **Customer Name** |
| **Two date fields** (Order Date, Ship Date) | Order Date is the basis for time analysis; Ship Date is used only for shipping delay (Ship Date minus Order Date, in days) |
| **No missing values** in any column other than Postal Code | No cleaning required |

### 6.5 Appendix: Column Schema

| # | Column | Type | Non-null / total |
|---|---|---|---|
| 0 | Row ID | int64 | 51,290 / 51,290 |
| 1 | Order ID | object | 51,290 / 51,290 |
| 2 | Order Date | datetime64[ns] | 51,290 / 51,290 |
| 3 | Ship Date | datetime64[ns] | 51,290 / 51,290 |
| 4 | Ship Mode | object | 51,290 / 51,290 |
| 5 | Customer ID | object | 51,290 / 51,290 |
| 6 | Customer Name | object | 51,290 / 51,290 |
| 7 | Segment | object | 51,290 / 51,290 |
| 8 | Postal Code | float64 | 9,994 / 51,290 |
| 9 | City | object | 51,290 / 51,290 |
| 10 | State | object | 51,290 / 51,290 |
| 11 | Country | object | 51,290 / 51,290 |
| 12 | Region | object | 51,290 / 51,290 |
| 13 | Market | object | 51,290 / 51,290 |
| 14 | Product ID | object | 51,290 / 51,290 |
| 15 | Category | object | 51,290 / 51,290 |
| 16 | Sub-Category | object | 51,290 / 51,290 |
| 17 | Product Name | object | 51,290 / 51,290 |
| 18 | Sales | float64 | 51,290 / 51,290 |
| 19 | Quantity | int64 | 51,290 / 51,290 |
| 20 | Discount | float64 | 51,290 / 51,290 |
| 21 | Profit | float64 | 51,290 / 51,290 |
| 22 | Shipping Cost | float64 | 51,290 / 51,290 |
| 23 | Order Priority | object | 51,290 / 51,290 |
