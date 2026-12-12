# Coffee Shop Sales & Operations Analysis

## Project Overview

An end-to-end business analytics project investigating sales
performance, revenue growth drivers, product performance,
and operational transaction patterns across three locations
of Maven Roasters, a fictional NYC-based coffee shop business.

Using a publicly available transactional dataset, the project
combines Python-based quantitative analysis with interactive
Tableau dashboards to develop evidence-based business insights
and management recommendations.

## Project Highlights

- Analyzed 149,116 transaction records representing $698,812
  in total revenue.
- Identified transaction-driven revenue growth of 103.83%
  between January and June 2023.
- Demonstrated that the apparent February revenue decline
  reverses after adjusting for month length.
- Identified differences in store transaction economics
  through ATV, ASP, and UPT decomposition.
- Quantified store-specific hourly demand patterns to support
  operational planning.
- Developed two interactive Tableau dashboards and six
  evidence-based business recommendations.

## Dataset

The dataset represents a fictional retail business scenario
provided by Maven Analytics and distributed through Kaggle.

| Attribute | Description |
|---|---|
| Reporting Period | January–June 2023 |
| Transaction Records | 149,116 |
| Store Locations | 3 |
| Product Categories | 9 |
| Product Types | 29 |
| Total Revenue | $698,812.33 |

Store locations: Astoria, Hell's Kitchen, and Lower Manhattan.

[Original Dataset — Kaggle](https://www.kaggle.com/datasets/agungpambudi/trends-product-coffee-shop-sales-revenue-dataset)

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- JupyterLab
- Tableau Public

## Analytical Workflow

1. Data Import
2. Data Validation & Cleaning
3. Feature Engineering & KPI Validation
4. Exploratory Data Analysis
5. Tableau Dashboard Development
6. Supporting Quantitative Analysis
7. Key Findings & Business Recommendations

## Key Findings

### Revenue Growth

Revenue growth was predominantly transaction-driven.
Monthly revenue increased by 103.83%, while transaction
volume increased by 104.18% and average transaction value
remained relatively stable.

### Product Performance

Coffee and Tea collectively generated 66.74% of total
revenue. The ten highest revenue-generating product types
accounted for 78.96% of sales.

### Store Transaction Economics

Lower Manhattan achieved comparable revenue despite
recording fewer transactions, supported by higher units
per transaction rather than higher average unit prices.

### Store Performance

All three stores more than doubled their monthly revenue
between January and June, contributing approximately
equally to overall revenue growth.

### Product Mix

Core product revenue composition was broadly consistent
across locations, supporting a standardized core assortment
with selective local adjustments.

### Operational Demand

Hourly transaction patterns differed substantially across
locations, while differences between day-of-week averages
were comparatively modest.

## Interactive Dashboards

### Sales & Products

Company-wide KPIs, monthly performance, product category
revenue, and leading product types.

### Stores & Operations

Store-level KPI comparisons, monthly trends, product mix,
hourly transaction patterns, and average daily transactions
by day of week.

[View Interactive Tableau Dashboards](https://public.tableau.com/views/CoffeeShopAnalytics_17969414809650/StoresOperationDashboard)

## Business Recommendations

- Align operational resources with store-specific demand.
- Protect core product availability.
- Standardize core offerings with local flexibility.
- Sustain transaction-driven revenue growth.
- Investigate transaction-value improvement opportunities.
- Evaluate investment and geographic expansion feasibility.

## Reproducibility

1. Clone or download this repository.
2. Obtain the original dataset from the linked source.
3. Place the CSV file in the same directory as the notebook.
4. Install the required Python libraries.
5. Open the notebook in JupyterLab and run all cells.

## Limitations

As the dataset represents a fictional business, the findings
are specific to the provided business scenario. The analytical
methods and decision-making framework are transferable to
real-world retail operations.

The analysis is descriptive and does not establish causal
relationships. The six-month reporting period limits
seasonality analysis, while unavailable cost, customer,
inventory, and staffing information restricts profitability
and operational efficiency assessments.

Business recommendations represent proposed actions rather
than implemented interventions or verified financial outcomes.

## Author

Changkuan Chen

[LinkedIn](https://www.linkedin.com/in/changkuan-chen-b26125267)
