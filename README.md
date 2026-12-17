# Ecommerce Revenue & Orders Tracking End To End Sales Project
## Problem Statement: Tracking The Key Causes To Increase The Risk Rate(Cancelled/Returned )

<img width="500" height="800" alt="image" src="https://github.com/user-attachments/assets/ea19b5b9-2307-4975-8c44-6b645648989c" />

## Big Query SQL:
> Big Query public `thelook_ecommerce` public dataset first inspected for null values count and duplicates values in all columns across all 7 tables tables .

>Then created cleaned version of those tables by removing unwanted columns &rows that have no value in our analysis and setting data type format and rounding up the price related columns .
```
Big Query -Distribution Centers table :
Columns: id, name, latitude, longitude,distribution_center_geom
TrialProject333 - Distribution Centers table
 Columns: Distribution_Center_Id,Distribution_Center_Name,Distribution_Center_Latitude,Distribution_center_Longitude,Distribution_Center_Geom

Big Query - Products table:
Columns: id, cost, category, name, brand, retail_price, department, sku, distribution_center_id
TrialProject333- Products table
Columns: Product_Id, Product_Category, Product_Name, Product_Brand, Cost, Retail_Price, Product_Department,
Distribution_Center_Id, Distribution_Center_Name
```




