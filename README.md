# Coffee Sales Analysis & Profit Optimization

## 1) Overview

This project analyzes coffee sales data to improve profitability through product-level analysis and product-mix optimization. Products were segmented by demand and margin to identify profit drivers, repricing opportunities, and weak performers. Strategic product removal and price adjustments increased profit significantly while not only retaining but also improving revenue, demonstrating margin improvements through data-driven decisions.

## 2) Tools Used

- Microsoft Excel
- Pivot Tables, Helper Tables
- SUMIFS, COUNTIFS
- XLOOKUP
- INDEX-MATCH
- KPI Dashboard Modeling
- Power Query for filtering

## 3) Business Problem

The primary objective of this project was to evaluate overall business performance and identify opportunities to improve profitability using transactional sales data.

**The analysis focused on:**

- Understanding revenue and profit drivers across countries and product categories
- Evaluating customer purchasing behavior and average spend
- Assessing the effectiveness of the loyalty program
- Identifying margin leakage at the product level
- Optimizing the product portfolio to improve overall profit margin

**The core question guiding the analysis was:**

How can we **increase profitability** without negatively impacting revenue?

## 4) Dataset Overview

The dataset consists of three primary tables:

- **Orders Data** – Transaction-level sales records
- **Customer Data** – Customer identifiers and loyalty status
- **Product Data** – Coffee type, roast type, size, and cost information

The orders dataset served as the core analytical table and included:

- Revenue (sales value)
- Cost and profit
- Quantity purchased
- Date of transaction
- Customer and product identifiers

The product portfolio included **four coffee types** offered in multiple roast profiles and sizes, allowing for **detailed product-level profitability analysis.**

The dataset contains approximately 1,000 transactional records and was used to model revenue performance, customer behavior, and product margin dynamics.


## 5) Data Preparation

Before analysis, the raw datasets were **cleaned**, **structured**, and **transformed** into an **analysis-ready model**.

Key preparation steps included:

- Standardizing product, customer, and country fields across tables
- **Linking Orders**, Customer, and Product tables using **XLOOKUP** and **INDEX-MATCH**
- **Creating calculated fields** for Revenue, Cost, and Profit
- Building **helper tables** to **segment products** and support dynamic reporting
- Using **SUMIFS** to **aggregate revenue** and **profit** by product, country, and category
- Validating totals with **Pivot Tables** to ensure calculation accuracy

The goal of this stage was to ensure data integrity and create a structured foundation for profitability and portfolio analysis.

## 6) Exploratory Analysis

After preparing the dataset, **exploratory analysis** was conducted to **understand baseline business performance**.

Key areas analyzed:

- **Revenue** and **profit** by country to **identify top-performing markets**
- **Average customer spend** and **purchasing frequency**
- **Sales and profitability** by coffee type, roast type, and size
- **Loyalty vs non-loyalty** customer performance
- **Revenue** vs **profit** comparison to **detect margin imbalance**



## 7) Product Profitability Analysis

To improve profitability, products were evaluated based on two primary factors:

- **Demand (quantity sold)**
- **Profit margin**

Products were segmented into **four categories**:

- **Core Products** - High demand, strong margins
- **Profit Drivers** - Lower demand, strong margins
- **Repricing Candidates** - High demand, low margins
- **Weak Products** - Low demand, low profitability

This segmentation allowed for targeted strategic decisions rather than broad, undirected changes.

**The analysis revealed that a portion of the product portfolio was contributing minimal profit while occupying operational capacity.**

## 8) Optimization Strategy

Based on the segmentation analysis, **two strategic actions** were tested:

- **Removed 5 weakest-performing products** (low demand, low margin)
- **Increased prices by 5%** for high-demand, low-margin products

**The objective was to**:

- **Improve overall margin**
- **Increase total profit**
- Retain or **improve revenue**
- Strengthen portfolio efficiency

This scenario analysis was modeled directly within Excel to measure financial impact before implementation.



## 9) Quantified Impact
### Before Optimization

- Revenue (YTD): **$13,947**
- Profit (YTD): **$1,395**
- Margin: **10.01%**

### After Optimization

- Revenue (YTD): **$14,404**
- Profit (YTD): **$1,464**
- Margin: **10.17%**

### Impact Summary

- **Profit increased** by **~5%**
- **Margin improved** by **1.6%**
- **Revenue retained** at **103.28%**

## 10) Dashboard Overview

An interactive **Excel dashboard was built** to present baseline performance, product segmentation, and optimization impact in a structured flow.

The **dashboard includes**:

- **KPI cards** for **Revenue**, **Profit**, and **Margin**
- Profit contribution by product segment **(Core, Drivers, Reprice, Weak)**
- Identification of the **5 weakest products**
- **Before vs After optimization** comparison (Revenue, Profit, Revenue Retention, Margin)

This structure connects business performance directly to strategic decisions and measurable outcomes.


## 11) Key Insights & Recommendations

- **Profit growth can be achieved** through **product mix optimization**, not just higher sales volume
- **Removing weak products** improves portfolio efficiency
- **Selective repricing** of high-demand, low-margin products **increases margin** **without harming revenue**
- **Profit grew faster than revenue**, indicating improved pricing structure
- Data-driven SKU rationalization **strengthens long-term profitability**



