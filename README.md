# Ecommerce Revenue & Orders Tracking End To End Sales Project

## Problem Statement: Tracking The Key Causes To Increase The Risk Rate(Cancelled/Returned )

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/ea19b5b9-2307-4975-8c44-6b645648989c" />

>Firstly `thelook_ecommerce` is not real ecommerce data even though it is synthetically created data but this is similar to the real ecommerce sales data like `Amazon` sales data, `Ajio` sales data and `Myntra` sales data .

>So we look it same as the real ecommerce data takes the steps of analysing process to find business insights.

>Our `thelook_ecommerce` providing its services with a scope of selling 26 different product categories that to with a range of 36 to 2300 products with different brands these services are scaled across 16 countries with a range of 1 to 36 states that sales are spread.

## Big Query SQL: Cleaning And Inspection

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
## Power BI: Showing Business Insights

### The Insights We Get From Product Inventory Analysis 

><img width="800" height="400" alt="Inventory" src="https://github.com/user-attachments/assets/472af897-c4c6-4433-a5c2-f3a6b4a56f2c" />

>Inventory all about on how many products we are investing and how many are sold good and how much quantity left out by year and month wise.

>Mostly every business starts with small same happened with our case also  this `thelook_ecommerce` started with products such as 1 jean, 1leggings , 1 Active, 3 Intimates,1swims,1 pants etc of total 11 items with investment of $277 in the 2018 year at the end of the year.

>Even it started small it made big move in 2019 by increasing its importing products quantity by 150 times with a amount of $48300 spent on them but only 86% of sales were only sold in that year which equals 1422 items .

> But our concentration should be more on when we invested most for that month line chart shows us how imported items & sold items goes like in jan it started 28 imported items & 8 sold items gradually increasing without any breaks reached to 258 imported items & 231 sold items and where at starting two quarters it spent swims, socks, sleep & longue and shorts later started importing more of jeans, intimates ,accessories and active.

>we find very abnormal behaviour in 2020 of total imported quantity to the total sold quantity as its imported quantity increased 30 times of its previous year which equals nearly 50k that is $14 lakhs are spend on items but sold items not even reached 5k and by month wise behaviour it maintains around 3 to 4k imported quantity so it line goes flat with slightest changes in the imported quantity and for sold quantity around 300 to 500 quantity.

>After that every year the imported quantity got increased by 5 to 8k till 2025 with a investment change of $2 lakh but in 2025 its investment cost increased $4 lakhs and sold quantity got doubled in 2021 as compared to its previous year and increased to 5 to 10% of every year then reached to 46% of sales that equals 39k when it comes to month wise there is no significant changes till 2025.

>Finally the last recorded year that is in 2026 the imported quantity increased by 20k from its previous year reached nearly 105000 imported quantity for that it costs $30lakhs and its sold quantity potential reached to 66% that equals nearly 69000.

### The Insights We Get From Product Ecommerce Dashboard 

<img width="800" height="400" alt="Ecommerce Dashboard" src="https://github.com/user-attachments/assets/63c922cf-3910-4eef-8852-ce74b39168a1" />

> dashboard page depicts the information from which countries the we are getting customers and through which traffic source they are connecting to us and what are most frequently purchasing products by most of users and how sales went throughout the recorded time period.

>From the dashboard page view ,firstly we focus on average order value with addition of total revenue generated & total sold quantity as it reveals more information about is that which price items are sold  for example in 2018 it started with average order value of 60$ with 594 order quantity & 36k revenue we can consider mid price valued items sold out in that year and for remaining years it had very small changes by rise /drop the value in the order value.

>

























