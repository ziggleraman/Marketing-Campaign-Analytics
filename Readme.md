# Marketing Campaign Performance & Customer Analytics Dashboard

## Project Overview

An interactive Power BI dashboard designed to analyse marketing campaign performance, customer engagement, conversion rates, and revenue generation across multiple marketing channels.

The project demonstrates practical data analytics skills, including data cleaning, data modelling, DAX calculations, data visualization, and business insight generation.

**Note:** This project uses a simulated dataset created for educational and portfolio purposes. It does not contain real company or customer data.

## Objectives

- Evaluate the performance of marketing campaigns.
- Compare revenue and conversions across marketing channels.
- Analyse customer engagement through email delivery, open, and click rates.
- Identify valuable customer segments.
- Support data-driven marketing decisions.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **Power Query** – Data transformation and preparation.
- **DAX** – Calculated measures and performance metrics.
- **CSV** – Dataset storage and input.

## Dataset

The project uses three datasets:

| Dataset | Description | Records |
|---|---|---:|
| Campaigns | Campaign details, channels, objectives and budgets | 20 |
| Customers | Customer profiles and segments | 500 |
| Campaign_Performance | Campaign interaction and revenue records | 5,000 |

All records are simulated.

## Data Model

The dashboard uses a star-schema-style model consisting of:

- **Campaigns:** Campaign dimension table.
- **Customers:** Customer dimension table.
- **Campaign_Performance:** Central fact table.

Relationships connect campaign IDs and customer IDs from the fact table to their corresponding dimension tables.

## Key Performance Indicators

The dashboard includes ten DAX measures:

1. Total Emails Sent
2. Total Emails Delivered
3. Total Opens
4. Total Clicks
5. Total Conversions
6. Total Revenue
7. Delivery Rate
8. Open Rate
9. Click-Through Rate (CTR)
10. Conversion Rate

### Metric Definitions

- Delivery Rate = Delivered Emails / Sent Emails
- Open Rate = Opened Emails / Delivered Emails
- CTR = Clicked Emails / Delivered Emails
- Conversion Rate = Conversions / Delivered Emails

`DIVIDE()` is used in percentage calculations to handle division-by-zero cases safely.

## Dashboard Preview

### 1. Campaign Overview

![Campaign Overview](Screenshots/Campaign_overview.png)

### 2. Channel Analysis

![Channel Analysis](Screenshots/Channel_analysis.png)

### 3. Campaign Insights

![Campaign Insights](Screenshots/Campaign_Insights.png)

### 1. Campaign Overview

Provides a high-level view of campaign performance through KPI cards and revenue/conversion comparisons across marketing channels.


### 2. Channel Analysis

Compares marketing channels using:
- Revenue by channel
- Conversions by channel
- Email open rate by channel
- Click-through rate by channel
- Conversion rate by channel
- Channel performance summary table

### 3. Campaign Insights

Provides deeper analysis through:
- Campaign selection filter
- Customer segment filter
- Date range filter
- Revenue by campaign
- Conversions by campaign
- Revenue by customer segment
- Conversion rate by customer segment

## Key Finding

Email marketing generated the highest revenue and the highest number of conversions among the channels in the simulated dataset.

## Project Structure

```text
Marketing_Campaign_Analytics/
│
├── Dataset/
│   ├── Campaigns.csv
│   ├── Customers.csv
│   └── Campaign_Performance.csv
│
├── PowerBI/
│   └── Marketing_Campaign_Analytics.pbix
│
├── Screenshots/
│   ├── Campaign_Overview.png
│   ├── Channel_Analysis.png
│   └── Campaign_Insights.png
│
├── Documentation/
│
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. If prompted, update the CSV file paths to match your local Dataset folder.
4. Refresh the data if required.
5. Explore the three report pages using the navigation buttons and interactive filters.

## Skills Demonstrated

- Data cleaning and transformation
- Data modelling and relationships
- Star schema concepts
- DAX measures
- KPI development
- Interactive dashboard design
- Data visualization
- Business analysis and interpretation

## Author

Created as a Analytics portfolio project using Microsoft Power BI.