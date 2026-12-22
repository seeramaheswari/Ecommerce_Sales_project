# Ecommerce Revenue & Orders Tracking End To End Sales Project

## Problem Statement: Tracking The Key Causes To Increase The Risk Rate(Cancelled/Returned )

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/ea19b5b9-2307-4975-8c44-6b645648989c" />

>Synthetic data, real workflow: thelook_ecommerce is synthetically generated, but it follows the same sales analysis steps used for real marketplaces like Amazon, Ajio, and Myntra.

>Catalog and geographic scale: It covers 26 product categories (36–2,300 products per category across multiple brands) and 16 countries (1–36 states per country)

## Big Query Cloud: Completed Data Inspection & Data Cleaning Using sql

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
>Data audit: Audited all columns across all 7 thelook_ecommerce tables in BigQuery for null counts and duplicates.

>Cleaned tables: Dropped unneeded columns and empty rows, standardized data types, and rounded price fields.

>Risk feature table (ml_risk_features): Built a modeling table comparing expected vs. completed revenue and item counts—and quantifying cancellation/return losses—to identify key drivers of risk.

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

>Extreme revenue concentration: Out of 16 countries, just 3 markets—China, the United States, and Brazil—drive roughly 70% of total orders and 75% of total revenue.

>China leads the market: Generates 33% of orders (15K) and nearly 40% of revenue (~$2M), scaling steadily from 109 orders ($14K) to a surge of 2,400 orders ($300K) in 2026.

>US & Brazil anchor growth: The US contributes 22% of orders (10K) and ~20% of revenue (~$1M), while Brazil adds 15% of orders (7K) and ~15% of revenue ($720K)—both accelerating sharply through 2026.

>Long tail of smaller markets: 5–6 mid-tier countries deliver noticeable volume (500–2,400 orders; $65K–$267K revenue), while the remaining markets generate negligible sales (1–104 orders; $8K–$12K revenue).

**Trend Analysis**

>Strong Launch & Early Acceleration (2019–2021): After launching in 2019 with 340 orders (594 items, $36K revenue), growth surged in 2020 (+71% orders to 1.2K, +70% users, +280% revenue to $137K) and remained strong in 2021 (+43% growth in both users and orders, reaching 2.1K orders, 4K items, and $233K revenue).

>Steady Multi-Year Scaling (2022–2025): Momentum stabilized into a consistent upward trajectory, climbing from 3.2K orders ($360K revenue, 6K items) in 2022 to 4.5K orders ($500K revenue) in 2023, and reaching 9.5K orders ($1.1M revenue) by 2025—adding roughly 2K–3K orders and 4K–5K items annually.

>2026 Peak & Sharp Year-End Drop: The final recorded year achieved 43% user growth (11K customers) and 45% order growth (17K orders, 33K items, ~$2M revenue), highlighted by an extreme November peak (3,379 orders) followed by a steep December decline (134 orders, ~$300K revenue drop).

>No Actionable Seasonality (Key Caveat): Monthly highs and lows vary randomly across years—such as the July 2019 spike (2× prior orders, 8× revenue), February 2022 dip ($8K revenue drop), and late-2026 swing. Because these patterns do not repeat, they shouldn't drive real-world seasonal decisions, which reflects the synthetic nature of the thelook_ecommerce dataset.

**Product Revenue & Profit Analysis**

>Core Profit Engines: Intimates (249k, 69%), Tops & Tees (212k, 62%), Accessories (204k, 72%), Shorts (190k, 61%), Fashion Hoodies & Sweatshirts (170k, 53%), and Swim (148k, 50%) do the heavy lifting—combining high profit and strong margins (50%–72%) around the ~6k mode band.

>Volume Trap (Jeans): Jeans brings in strong top-line scale (~357k implied revenue) but only 50k profit (14% margin)—almost the same revenue scale as Intimates (~361k implied revenue) with roughly one-fifth the profit.

>High-Margin Niches: Leggings (65k, 76%) and Skirts (39k, 66%) keep margins very high on smaller volume (~86k and ~59k implied revenue), making them clean add-on or bundle plays without needing 6k mode scale.

>Margin Drags & Losses: Suits (-6k, -20% margin, ~30k loss scale) and Suit & Sport Coats (24k, 17% margin, ~141k implied revenue) sit alongside Jeans (14%) as the main profit leaks; when yearly orders climb (20 to 1k–1.2k in 2026) while monthly margins swing, discounting, returns, shipping, or supplier costs are usually the reason.

**User & User Activity Analysis**

> Consistent Conversion Gap Across Markets: Only 51%–56% of registered users convert to buyers in every country. China (34K registered / 23K buyers), the US (23K / 15K), and Brazil (15K / 10K) lead overall volume, while secondary markets (South Korea, France, UK, Germany, Japan, and Spain) each hold 4K–5K registered users with 3K–4K buyers.

>Even Demographics & Steady Acquisition: The user base spans ages 12 to 70 with nearly uniform distribution across age groups. While annual registrations remain flat (~1,200/year), purchasing users grow steadily—starting at 703, surging to 1,400 (228% growth), tapering from 81% to 38% in 2025 (17,762 buyers), and rebounding to 64% growth (2,900 new buyers).

>Traffic Source Volume vs. Efficiency: Search drives the core shopping funnel (home, department, product selection, cart, and purchase), while Organic, Facebook, Email, and Display show lower usage yet maintain a strong 66% conversion rate. Although every traffic source shares an 18% single-session bounce rate, total event volume varies sharply—led by Email (300K) and AdWords (200K), followed by YouTube & Facebook (~69K) and Organic (34K).

>Browser Engagement Disparity: All browsers record an identical 27% single-session rate, but user engagement volume differs significantly: Chrome dominates with 340K events, Safari and Firefox each exceed 130K, and IE/Other trail at 34K.

>Optimal Engagement Windows: Website activity peaks during midnight, morning, noon, and evening, while 7 PM–11 PM shows the lowest engagement—making it the least effective window for promotions or reminders.

## Python: Track Key Causes To Increase Risk rate

### Complete Process To Track Key causes To Increase Risk Rate

<img width="600" height="800" alt="image" src="https://github.com/user-attachments/assets/db7f07a2-aca1-4dfe-8f2b-e704413059f1" />

**Revenue Summary**

>The expected 100% revenue  with total completed, Cancelled and Returned orders is $5,366190 amount but the actual revenue generated is $2,68,7758( 50.1% of total) and lost revenue by cancelled and returned orders is $2,678,431 (49.9% of total).

>The gained profits with completed orders is $1,395,282 and lost remaining half profit amount  by cancelled and returned orders is $1,388,390.

**Risk Rate By Price range & Delivery distance**

>High-Value Apparel Risk ($150–$300): Jeans (46% risk rate) and Outerwear & Coats (48% risk rate) drive the highest revenue losses at $2.6 lakh and $2.0 lakh, respectively.

>Mid- & Low-Tier Category Risk: Swim ($25–$75), Fashion Hoodies & Sweatshirts ($25–$75), and mid-range Outerwear & Coats ($75–$150) each carry a 50% risk rate, resulting in $1.9 lakh in lost revenue per category.

>Long-Distance Delivery Impact: Orders within the 5,000–15,000 distance range (5k–10k and 10k–15k combined) account for 6.8k items at nearly a 50% risk rate, causing $2.0 lakh in revenue loss

**Final Decisions With Over All Information**

>Drive Conversion & Retention Across Regions: Convert the remaining 50% of registered non-purchasing users in each country by retargeting them with ads for the latest products across their original traffic sources and browsers. This maximizes the return on already-acquired users.

>Test New Acquisition Potential: Simultaneously launch targeted campaigns to acquire new users and evaluate whether each market has further growth potential before scaling spend.

>Automate Peak-Time Cart Recovery: Trigger personalized app and web notifications (e.g., "Your favorite items are waiting to reach you!") during users' peak browsing hours to remind them of abandoned cart items and related viewed products, directly lifting checkout rates.

>Reallocate Budget by Profit Margin: Continue investing in high-demand, high-margin categories (Intimates, Tops & Tees, Swimwear, Shorts), increase spend on growth opportunities (Skirts, Leggings, Socks & Hosiery), scale back low-margin items (Jeans), and halt investment in negative-margin categories (Suits) to protect overall profitability.

>Targeted Pricing & Logistics Optimization: Because high-priced items ($150–$300) show elevated cancellation and return rates, introduce targeted discounts to improve conversion and retention. Additionally, while longer shipping distances naturally increase delivery times, the high concentration of at-risk orders (6.8k items) in the 5k–15k range highlights a critical need to optimize long-distance fulfillment and logistics to secure 100% of potential revenue and sales.







