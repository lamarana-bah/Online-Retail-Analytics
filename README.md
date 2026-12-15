# Online Retail Analytics II 
## [WORK-IN-PROGRESS (currently writing the README section)]

## Project Background 


This project uses the Online Retail II dataset (available [here](https://archive.ics.uci.edu/dataset/502/online+retail+ii)), which contains transactions for a UK-based online store specialising in unique, all-occasion giftware. The dataset contains the business's transactions from 01/12/2009 to 09/12/2011, and the  store's customer base is mostly wholesalers.

The business kept detailed records of cancellations, purchases and other transaction adjustments over the two years, which provide insights into the business's  historical trading activities

## Project Overview
This project aims to evaluate the  business performance by analysing transaction records and identifying areas for improvement.

In this project, SQL Server and Power BI were used in three key analytical areas:

  -  **Business Performance:** Examined sales trends, order volumes and revenues
  -  **Product Demand and Basket Analysis:** Identified top products performing products by revenue and units sold and analysed basket values
  -  **Markets & Operational Risk:** Compared the performance of UK & non-UK markets, and evaluated product cancellations
    
The interactive Power BI dashboard, with the three key analytical areas mentioned above,  can be downloaded [here](https://github.com/lamarana-bah/Online-Retail-Analytics/blob/main/online_retail_analytics.pbix)

## Data Structure
### Source & Data Model
The  model for the Online Retail store was built using the three SQL Server views and then imported into Power BI. 

 SQL Server View | Power BI | Role 
--- | --- | --- | 
analytics.vw_sales_line | fact_sales | fact table which contains transaction records of the sales table
 analytics.dim_date | dim_date | date dimension containing the dates 
analytics.dim_product | dim_product | product dimension containing the products

The star schema structure was followed in the Power BI model, where fact_sales was connected to the dimension tables through a one-to-many relationship.

#### Power BI Data Model

