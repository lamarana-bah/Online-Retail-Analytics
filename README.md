# Online Retail Analytics II 
## [WORK-IN-PROGRESS (currently writing the README section)]

## 1. Project Background 


This project uses the Online Retail II dataset (available [here](https://archive.ics.uci.edu/dataset/502/online+retail+ii)), which contains transactions for a UK-based online store specialising in unique, all-occasion giftware. The dataset contains the business's transactions from 01/12/2009 to 09/12/2011, and the  store's customer base is mostly wholesalers.

The business kept detailed records of cancellations, purchases and other transaction adjustments over the two years, which provide insights into the business's  historical trading activities

## 2. Project Overview
This project aims to evaluate the  business performance by analysing transaction records and identifying areas for improvement.

In this project, SQL Server and Power BI were used in three key analytical areas:

  -  **Business Performance:** Examined sales trends, order volumes and revenues
  -  **Product Demand and Basket Analysis:** Identified top products performing products by revenue and units sold and analysed basket values
  -  **Markets & Operational Risk:** Compared the performance of UK & non-UK markets, and evaluated product cancellations
    
The interactive Power BI dashboard, with the three key analytical areas mentioned above,  can be downloaded [here](https://github.com/lamarana-bah/Online-Retail-Analytics/blob/main/online_retail_analytics.pbix)

## 3. Data Structure
The Online Retail II dataset was initially provided as a single table. Using SQL Server, a separate table, clean_transactions, was created consisting of the appropriate data types and additional columns. Additionally, three analytical views were created within the analytics schema: dim_date, dim_product and vw_sales_lines. These views served as the data sources for the Power BI data model.

The SQL scripts used for data preparation,  quality checks,  Exploratory Data Analysis, and business analysis are available below:

 - [Data Preparation and Quality Checks](scripts/01_data_preparation_and_quality.sql)
 - [Exploratory Data Analysis (EDA)](scripts/02_eda_analytics_model.sql)
 - [Business Analysis](scripts/03_business_analysis_and_validation.sql)

### 3.1 Source & Data Model
The  model for the Online Retail store was built using the three SQL Server views and then imported into Power BI. 

 SQL Server View | Power BI | Description 
--- | --- | --- 
analytics.vw_sales_line | fact_sales | fact table which contains transaction records of the sales table
 analytics.dim_date | dim_date | date dimension containing the dates 
analytics.dim_product | dim_product | product dimension containing the products

#### 3.2 Power BI Data Model
The star schema structure was followed in the Power BI model, where the dimension tables were connected to the fact table through a one-to-many relationship. The star schema is shown below:

![Power BI Data Model](images/star_schema_pbi.png)

**Tables & Definitions** as used in the BI data model:  
3.2.1. dim_product

Column name | Data Type | Description
--- | --- | ---
product_description | Text | Description of the product
stock_code | Text | Product identifier

3.2.2. dim_date

Column name | Data Type | Description
--- | --- | ---
calendar_date | Date | Calendar date
calendar_quarter | Whole Number | Quarter number in the year
calendar_year | Whole Number |  Calendar year
day_name | Text | Days of the week
day_number | Whole Number | Numeric day number
is_weekend | True/False | If the day is a weekend or not
month_name | Text | Name of the month
month_number | Whole Number | Numeric number of the month


3.2.3. fact_sales

Column name | Data Type | Description
--- | --- | ---
country | Text | Customer's country
customer_id | Text | Customer identfier
hour_of_day | Whole Number |  Work hours
invoice | Text | Invoice identifier. Invoices with a prefix 'c' represent a  purchase cancellation
invoice_calendar_date | Date | Transaction date
invoice_date | Date/Time | Transaction date & time
price | Whole Number | Items price
product_description | Text | Description of the product
quantity | Decimal Number | Number of products purchased
signed_line_value | Text | Product of quantity and price (maintaining the sign)
stock_code | Text | Product identifier
transaction_type | Text | Classification of transactions into 4 groups


#### 3.3 Selected DAX Measures & Calculations

In the Power BI model, we created 14 measures to calculate key business metrics. These metrics were grouped into three folders inside the measures table. The table below shows some selected measures along with their roles.

 Measure | Role
 --- | ---
 Total Revenue | Total revenue made from completed sales transactions
 Total Orders | The total number of unique orders made from completed sales transactions
 Average Order Value | The average value of each order made
 Cancellation Value | The total value of cancelled transactions
 UK Revenue Share | The percentage share of the UK's revenue relative to all other countries' revenue
 Average Units Per Basket | The average number of items bought in a single order

 3.3.1 Total Revenue:
 The total revenue was calculated by first multiplying the quantity by the price for each transaction line and then summing up the product.
 ```
Total Revenue = 
    CALCULATE(
        SUMX(fact_sales, fact_sales[quantity] * fact_sales[price]),
        fact_sales[transaction_type] = "completed sale"
        )
```
3.3.2 Total Orders:
The total orders were calculated by counting the distinct invoice numbers after filtering for the completed-sale transactions.
```
Total Orders = CALCULATE(
    DISTINCTCOUNT(fact_sales[invoice]),
    fact_sales[transaction_type] = "completed sale"
)
```
3.3.3  Average Order Value (AOV):
The AOV was calculated by dividing the total revenue by the total orders.
```
Average Order Value = DIVIDE(
    [Total Revenue],
    [Total Orders],
    0)
```

3.3.4 Cancellation Value:
The cancellation value was calculated by taking the absolute value of the cancelled transactions and then summing them up
```
Cancellation Value = CALCULATE(
    SUMX(fact_sales,
    ABS(fact_sales[signed_line_value])
    ),
   fact_sales[transaction_type] = "cancellation"
)
```

3.3.5 UK Revenue Share:
The UK's revenue share was calculated as the proportion of the total revenue generated by the UK and then formatted as a percentage.
```
UK Revenue Share = DIVIDE(
    [UK Revenue],
    [Total Revenue],
    0
)
```

3.3.6  Average Units Per Basket:
This is calculated by  dividing the  total units sold by the total orders made.
```
Average Units Per Basket = DIVIDE(
        [Units Sold],
        [Total Orders],
        0)
```

## 4. Executive Summary

#### 4.1 Business Performance: 

The business performance page of the dashboard provides an overview of the total revenue, units sold, orders, and AOV using only transactions classified as complete-sale transactions. Bad debts, cancellations and other transaction types were excluded from this report. Moreover, the heatmap illustrates the store's sales activity, with darker spots indicating higher revenue.

![Business Performance](images/business_performance_pbi.png)

#### 4.2 Product & Demand Baskets :

The Product & Demand Baskets dashboard page shows the product performance by revenue and units sold, together with customer purchasing and basket value (distinct orders).

![Product & Demand Baskets](images/product_demand_baskets_pbi.png)

#### 4.3 Markets & Operational Risk

The markets and operational risk page examines the cancellation activity and compares the revenues generated across geographic markets

![Markets & Operational Risks](images/markets_operational_risks_pbi.png)


## 5. Insights & Analysis

Key findings, their interpretations and business implications of the three analytical areas are discussed in this section

#### 5.1 Business Performance

Key Findings | Interpretation | Business Implications
--- | --- | --- 
Total revenue reached **£20.96M**over the trading period (two years), with the third and fourth quarters accounting for the highest revenue | The higher revenue in the second half of the year suggests a seasonal pattern in the retailer's trading activity   | Having a proper understanding of the factors driving higher revenues in the second half of the trading period could help the business in planning for inventory, staffing and promotional activities.
Total orders reached **40k**,  units sold **11M**, and Average Order  Value (AOV) **£523**. The second and third quarters showed a small difference in orders, with the fourth quarter recording the highest volume of orders. | Despite December recording the lowest order volumes in the last quarter, in both 2010 and 2011, it had the highest AOV, followed by January, suggesting higher average spending per order during this period. | Understanding the factors that contribute to higher AOV in December and January could help the business identify opportunities through targeted promotions, cross-selling, or product bundling in the other months.
Most completed sales revenue was  concentrated between the hours of **09.00** and **16.00**, with relatively little revenue generated outside these hours. Sundays  recorded higher revenues than Saturdays, with Saturdays having the lowest hours of revenue concentration (only 7 hrs). | Daytime hours had the higher revenue concentration, and the higher Sunday revenue suggests stronger purchasing activity on Sundays than Saturdays. | Understanding these patterns could help in operational planning, especially for staffing and customer support  during peak sales activities


#### 5.2 Product Demand & Basket Analysis

Key Findings | Interpretation | Business Implications
--- | --- | --- 
The Average Order Value (AOV) was £523, with an average of 285 units and 25 distinct products per basket. The scatter plot also showed that most products were concentrated within a relatively similar range of revenue and units sold, with a few notable outliers. | Most products had similar revenue and units sold, while a small number stood out with much higher values. | Understanding purchasing patterns across basket sizes could help the business identify opportunities to increase order value through product bundling and cross-selling. The high-performing products could also provide opportunities for targeted promotions and product recommendations.
**World War 2 Gliders Asstd Designs** was the top-selling product by volume, with 110,138 units sold, followed by **Jumbo Bag Red Retrospot** with 98,768 units. Despite ranking second by units sold, Jumbo Bag Red Retrospot ranked fourth by revenue, generating approximately £150K. Meanwhile, **Paper Craft, Little Birdie** ranked third by revenue, generating approximately £168K, and sixth by units sold. | The differences in rankings suggest that high sales volumes do not necessarily translate into the highest revenue. Products may generate different revenue levels depending on their selling prices and quantities sold. | The business could assess product-level pricing and demand to identify opportunities to improve revenue, particularly among products with high sales volumes but comparatively lower revenue rankings.

#### 5.3 Markets & Operational Risk

Key Findings | Interpretation | Business Implications
--- | --- | ---
The UK market accounted for  **85.2%** of the retailer's revenue (£17.86M ).In comparison, other countries combined accounted for **14.8%** of the total revenue | There was a heavy concentration of revenue in the retailer's domestic market (the UK), indicating a strong reliance on its domestic market | This concentration means that the retailer's overall revenue is strongly influenced by performance in the UK. Moreover, the relatively small contribution from international markets represents a potential opportunity for additional revenue growth.
Out of the **40k** orders received, the top **1%** of orders (approximately 400 orders) received **18.27%** of the total revenue. | A small proportion of the orders generated a substantial share of the total revenue, suggesting a concentration of revenue in large-value orders. | There is a risk of overall revenue declining if the retailer loses  high-value orders. However, the majority of the revenue is generated by the remaining orders (99%) which indicates the retailer is not heavily dependent on the highest-value orders alone.
The total cancellation value reached **£1.53M** over the trading period, with **Paper craft, little birdie; Medium Ceramic Top Storage Jar; Regency Cakestand 3 Tier** being the top 3 products by cancellation value. | The cancellation value was equivalent to approximately 7.3% of the retailer's completed-sales revenue, indicating that cancellations represented a notable level of cancelled transaction value relative to realised sales. | Cancellations may represent a potential opportunity for the retailer to improve sales retention. Understanding the reasons behind cancellations, particularly for products with high cancellation values, could help identify recurring issues and opportunities to reduce cancellations.



