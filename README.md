# Ecommerce Revenue & Orders Tracking End To End Sales Project

## Problem Statement: Tracking The Key Causes To Increase The Risk Rate(Cancelled/Returned )

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/ea19b5b9-2307-4975-8c44-6b645648989c" />

>Firstly `thelook_ecommerce` is not real ecommerce data that means it is synthetically generated but we take same analysing steps as similar to the real ecommerce sales data analysis works like `Amazon` sales data, `Ajio` sales data and `Myntra` sales data .

> `thelook_ecommerce` providing its services with a scope of selling 26 different product categories that to with a range of 36 to 2300 products with different brands these services are scaled across 16 countries with a range of 1 to 36 states that sales are spread.

## Big Query Cloud: Completed Data Inspection & Data Cleaning Using sql

> Big Query public `thelook_ecommerce` public dataset first inspected for null values count and duplicates values in all columns across all 7 tables tables .

>Then created cleaned version of those tables by removing unwanted columns &rows that have no value in our analysis and setting data type format and rounding up the price related columns .
```
Big Query - distribution_centers table :
Columns: id, name, latitude, longitude,distribution_center_geom
TrialProject333 - Distribution Centers table
Columns: Distribution_Center_Id,Distribution_Center_Name,Distribution_Center_Latitude,Distribution_center_Longitude,Distribution_Center_Geom

Big Query - products table:
Columns: id, cost, category, name, brand, retail_price, department, sku, distribution_center_id
TrialProject333- Products table
Columns: Product_Id, Product_Category, Product_Name, Product_Brand, Cost, Retail_Price, Product_Department,
Distribution_Center_Id, Distribution_Center_Name

Big Query - inventory_items
Columns - id, product_id, created_at, sold_at, cost, product_category, product_name, product_brand, product_retail_price, product_department, product_sku,
product_distribution_center_id
TrialProject333- inventory_items
Columns: Inventory_Id, Product_Id, Product_Category, Product_Name, Product_Brand, Created_at, Sold_at, Cost, Retail_Price, Product_Department, Distribution_Center_Id
TrialProject333- inventory_items1(To filter Null Product_Name values & Null Product_Brand values
Columns: Inventory_Id, Product_Id, Product_Category, Product_Name, Product_Brand, Created_at, Sold_at, Cost, Retail_Price, Product_Department, Distribution_Center_Id

Big Query- orders
Columns- order_id, user_id, status, gender, created_at, returned_at, shipped_at, delivered_at, num_of_item
TrialProject333- orders
Columns- Order_Id, User_Id, Status, Gender, Created_at, Shipped_at, Delivered_at, Returned_at, Num_of_Item

Big Query- order_items
Columns- id, order_id, user_id, product_id, inventory_item_id, status, created_at, shipped_at, delivered_at, returned_at, sale_price
TrialProject333- order_items
Columns- Id, Order_Id, User_Id, Product_Id, Inventory_Id, Status, Created_at, Shipped_at, Delivered_at, Returned_at, Sale_Price

Big Query- users
Columns- id, first_name, last_name, email, age, gender, state, street_address, postal_code, city, country, latitude, longitude, traffic_source, created_at, user_geom
TrialProject333- users
Columns- Id, User_created_at, Full_Name, Email, Gender, Age, Country, State, User_Latitude, User_Longitude, User_Traffic_Source

Big Query- events
Columns- id, user_id, sequence_number, session_id, created_at, ip_address, city, state, postal_code, browser, traffic_source, uri, event_type
TrialProject333- events
Columns- Id, User_id, Sequence_Number, Session_Id, Event_Created_at, State, Browser, Event_Traffic_Source, Event_Type
```
> And also created another table named it as  `ml_risk_features` to track the expected revenue with registered order items count to the actual generated revenue with order items count that have status ='Completed' and lost revenue due to cancelled and returned orders so to take actions not repeat the same we created this table to train the model to find the main causes that leading to increase risk rate
```
TrialProject333- ml_risk_features
Columns- order_item_id, order_id, status, is_risk, sale_price, cost, retail_price, gross_margin(using sale_price& cost columns), discount_pct, order_quantity, order_day_of_week, shipping_time(using shipped_at & Created_at columns from order_items table) , delivering_time(using delivered_at & shipped_at columns from order_items) , product_category, product_department, shelf_age_days(using created_at from orders_items table & created_at from inventory_items table) negative_shelf_flag(when created_at from order_items table is less than created_at inventory_items table), distribution_center, country, is_domestic_order, user_age, user_gender, user_traffic_source, delivery_distance_km, customer_tenure_days(using  difference of current order created to the first day user registered day), is_negative_tenure_flag(when  difference of current order created to the first day user registered day is negative), prior_risk_rate,
pre_order_events_count(total events count before the current event), pre_order_cart_adds(total cart events count before the curent event),primary_browser
```
## Power BI: Showing Key Drives of Sales And Revenue Generation

### The Insights We Get From Product Inventory Analysis 

><img width="800" height="400" alt="Inventory" src="https://github.com/user-attachments/assets/472af897-c4c6-4433-a5c2-f3a6b4a56f2c" />

>Inventory all about on how many products we are investing and how many are sold good and how much quantity left out by year and month wise.

>2018–2019 (Seed to Scale): thelook_ecommerce started in 2018 with 11 items (1 jean, 1 leggings, 1 Active, 3 Intimates, 1 swims, 1 pants) for $277, then scaled in 2019 by increasing imports 150x ($48,300 across 26 categories), with 86% sold (1,422 items).

>2020 (Import Spike & Imbalance): Imports jumped 30x over 2019 to nearly 50k units ($14 lakhs), while sales stayed under 5k—averaging ~3–4k imported vs. ~300–500 sold per month.

>2021–2025 (Steady Growth, Persistent Backlog): Imports grew 5–8k/year (+$2 lakhs/year, then +$4 lakhs in 2025) with minimal monthly shifts; sales doubled in 2021 and rose 5–10%/year to 46% (39k items).

>2026 (Peak Volume & Sell-Through): Imports rose 20k to nearly 105,000 units ($30 lakhs), while sold volume reached 66% (~69,000 items), leaving ~36,000 units unsold.

### The Insights We Get From Product Ecommerce Dashboard 

<img width="800" height="400" alt="Ecommerce Dashboard" src="https://github.com/user-attachments/assets/63c922cf-3910-4eef-8852-ce74b39168a1" />

> Executive Dashboard Scope: Consolidates customer geography, traffic acquisition channels, top-purchased categories/SKUs, and revenue trends over the reporting period to monitor demand and channel efficiency.

>AOV & Price-Mix Signal: Uses Average Order Value (AOV) as a proxy for basket pricing—anchored at $60 in 2018 (594 orders, $36K revenue, indicating a mid-tier mix) with only minor fluctuations across subsequent periods.

**Regioanl Analysis**
>In regional analysis, shows us from which countries we get high sales and revenue in our data case the countries such as China, United States, Brasil, South Korea plays good role as more sales and revenue generated from these countries compared to other.

> 33% of sales which equals 15K orders and nearly 40% of revenue which nearly equals 2M amount are from china over the given time period but first it started with 109 orders count which generated 14k revenue  got rise of 300 sales increase from next year  till 2022 in the same way the revenue also tripled and doubled in the next years then sales rise started 500 to 700 sales till 2025 and last it rises its sales by 2400 orders in 2026.















