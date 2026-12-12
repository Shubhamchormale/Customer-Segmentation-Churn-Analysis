# Gift Shop Business Insights | Power BI Dashboard

An interactive Power BI dashboard for exploring gift shop revenue, customer behavior, product performance, and customer segments. The data was cleaned in a SQL database before being used in Power BI. The report brings together sales trends and recency, frequency, and monetary (RFM) measures to support business decisions.

## Project Objectives

- Monitor revenue and customer trends over time.
- Explore customer segments and their contribution to revenue.
- Identify high-value customers and frequently purchased products.
- Examine customer recency and potential churn.

## Dashboard Pages

### 1. Revenue
- Tracks total customers, total revenue, churn percentage, and revenue from churned customers.
- Displays revenue trends by month, quarter, and year.
- Compares revenue across customer segments.

### 2. Customer
- Shows customer trends by month, quarter, and year.
- Breaks down customers by segment.
- Provides the same headline customer, revenue, and churn KPIs.

### 3. Top Customer and Product
- Lists selected customers with their segment, purchase frequency, and revenue.
- Compares products by the number of customers associated with each product.

### 4. Recency
- Compares average recency, monetary value, and recency score across segments.
- Visualizes the relationship between frequency and monetary value by segment, with revenue represented in the chart.

## Key Metrics

| Metric | Description |
| --- | --- |
| Total Customer | Number of customers shown in the report. |
| Total Revenue | Revenue shown for the selected data. |
| Churn Percentage | Percentage of customers classified as churned in the report. |
| Churned Customer Revenue | Revenue associated with customers classified as churned. |
| Recency | A measure of how recently a customer purchased. |
| Frequency | A measure of how often a customer purchased. |
| Monetary | A measure of customer spending. |

The report includes **Champions, Loyal, At Risk, Lost, New, and Needs Attention** customer segments. The precise segmentation and churn rules should be checked in the Power BI model.

## Dashboard Snapshot

In the screenshots with all displayed segment and date filters set to **All**, the dashboard shows:

- **5.88K** total customers
- **$17.37M** total revenue
- **50.86%** churn percentage
- **3.39M** churned customer revenue

These are snapshot values and may change when filters or underlying data change.

## Filters and Interactivity

Use the available **Segment**, **Year**, **Month**, and **Quarter** filters to explore the data. Filters available may vary by page. Select charts and use the page navigation buttons to investigate different views.

## Tools and Data

- **SQL database** — data cleaning and preparation.
- **Microsoft Power BI Desktop** — dashboard creation and interactive reporting.
- **Data fields shown in the report** include customer ID, invoice date, product description, quantity, price, revenue, country, RFM scores, segment, and churn status.

The specific database system, dataset origin, SQL cleaning steps, and calculation definitions are not identified in the screenshots. Add these details and any relevant data usage permissions before publishing.

## Getting Started

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. Download or clone this repository.
3. Open the project's `.pbix` file in Power BI Desktop.
4. If prompted, update the data source location or credentials, then refresh the data.
5. Explore the four report pages using the filters and navigation buttons.

## Screenshots

Add screenshots of the Revenue, Customer, Top Customer and Product, and Recency pages to the repository to showcase the dashboard.

## Author

**Shubham Chormale**
