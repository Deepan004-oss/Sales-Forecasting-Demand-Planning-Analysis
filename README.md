# Sales-Forecasting-Demand-Planning-Analysis

## Project objective
Sales forecasting and demand planning play an important role in retail business operations. Accurate demand forecasts help businesses maintain optimal inventory levels, reduce potential stockouts, avoid excess inventory, and make informed replenishment decisions. This project focuses on analyzing historical retail sales data to understand sales patterns, identify product demand trends, evaluate inventory availability, and develop a data-driven approach to sales forecasting and demand planning.

  ## Dataset Used

  ## Questions
  - What is the total sales revenue?
  - How many units have been sold?
  - Which product category generates the highest sales volume?
  - How do sales change over time?
  - What is the average selling price?
  - How much discount is given?
  - How do actual sales compare with forecasted sales?
  - Which forecasting model performs best?
  - Which products have fluctuating demand?
  - What is the current inventory availability?
  - Which products may require immediate replenishment?
  - Which product categories require greater attention?
  - How can promotional activities influence sales demand?

## Process
- **Data Collection & Understanding**: Imported and explored 76,000+ retail sales records to understand the dataset structure, variables, and business requirements.
- **Data Cleaning & Preprocessing:** Used Python (Pandas and NumPy) to check data quality, handle missing values, remove duplicates where necessary, and prepare the dataset.
- **Feature Engineering:** Created date-based features, sales metrics, 30-day demand averages, safety stock, reorder points, and inventory risk indicators.
- **Exploratory Data Analysis:** Analyzed sales trends, product demand, regional performance, seasonality, and inventory patterns.
- **Demand Forecasting:** Planned to develop and compare Seasonal Naïve, Holt-Winters, and SARIMA models using chronological validation.
- **Inventory Analysis:** Evaluated inventory availability and estimated replenishment requirements using demand patterns and assumed lead times.
- **Dashboard Development:** Planned an interactive Power BI dashboard to monitor sales KPIs, forecast performance, product demand, and inventory risks.
  
## Insights
- **Category Performance:** Groceries recorded the highest sales volume, contributing approximately 46.32% of total units sold.
- **Regional Performance:** North was the leading region, contributing approximately 39.71% of total units sold.
- **Sales Trends:** August 2022 recorded the highest monthly sales volume, while February 2023 recorded the lowest.
- **Inventory Risk:** Approximately 85.95% of observations were classified as At Risk based on the current assumed reorder-point calculations.
- **Demand Planning:** Safety stock, reorder points, and estimated inventory coverage provide useful indicators for prioritizing inventory reviews.
- **Forecasting:** Model comparison and forecast accuracy evaluation are planned to identify the most suitable model for future demand prediction.
