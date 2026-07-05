
<img width="614" height="345" alt="Screenshot 2026-06-30 194034" src="https://github.com/user-attachments/assets/b57bfb43-ab80-4ae8-9857-5867fac59cfb" />

# E-Commers-Sales-Performance
Sales Performance Summary Report
1. Key Metrics Overview
Total Revenue: The store generated total sales of $2.23 million ($2.23M).

Total Orders: 5,000 orders were successfully fulfilled throughout the year.

Total Customers: The store served 990 unique customers.

Average Order Value (AOV): The average customer spend per order was $445.01, a strong indicator of pricing efficiency and product quality.

2. Geographical Insights
Egypt Leads: Egypt is the store's largest revenue-generating market by a significant margin. Gulf Markets: Saudi Arabia comes in second place, followed by the UAE, then Jordan, Kuwait, and Oman with similar percentages, highlighting the importance of focusing marketing efforts on the Gulf region and Egypt.

Unknown Data: A small percentage of sales fall under the "Unknown" category. It is recommended to review the data recording system to improve location accuracy in the future.

3. Product Category Performance Analysis

Through the funnel diagram, we observe the revenue distribution by category as follows:

Clothing: The best-selling and most profitable category, totaling $520.16K.

Electronics: Coming in second place with a total of $477.58K.

Home & Kitchen: In third place with a total of $428.39K.

Books & Beauty: These two categories come at the bottom of the list, respectively, with the beauty category generating $381.81K.

4. Sales Trend Over Time Analysis

The sales timeline for 2025 shows stable and active daily sales (high-frequency trading), with some sudden peaks that may be due to sales seasons or successful advertising campaigns. Overall performance remains stable without any sharp declines in any month of the year.

💡 Recommendations:

Intensify campaigns in Egypt and Saudi Arabia: As these are the store's main driving forces, larger marketing budgets and special offers should be allocated to them.

Increase the AOV (Accounting Average Value): Try to increase the current average order value ($445.01) by implementing a cross-selling system, such as suggesting accessories with electronics.

```python
##Importing Data
import pandas as pd
import numpy as np
from datetime import datetime, timedelta


np.random.seed(42)

num_users = 1000
user_ids = [f"USR-{i:04d}" for i in range(1, num_users + 1)]
user_names = [f"Customer_{i}" for i in range(1, num_users + 1)]
countries = ['Egypt', 'Saudi Arabia', 'UAE', 'Kuwait', 'Jordan', 'Oman']
user_countries = np.random.choice(countries, size=num_users, p=[0.4, 0.2, 0.15, 0.1, 0.1, 0.05])
signup_dates = [datetime(2024, 1, 1) + timedelta(days=int(np.random.randint(0, 500))) for _ in range(num_users)]

df_users = pd.DataFrame({
    'user_id': user_ids,
    'user_name': user_names,
    'country': user_countries,
    'signup_date': signup_dates,
    'redundant_device_info': np.random.choice(['Mobile-Android', 'Mobile-iOS', 'Desktop-Windows', 'Desktop-MacOS'], size=num_users) 
})

num_products = 50
product_ids = [f"PRD-{i:03d}" for i in range(1, num_products + 1)]
categories = ['Electronics', 'Clothing', 'Home & Kitchen', 'Books', 'Beauty']
product_categories = np.random.choice(categories, size=num_products)
product_prices = np.round(np.random.uniform(10, 500, size=num_products), 2)

df_products = pd.DataFrame({
    'product_id': product_ids,
    'product_name': [f"Product_{i}" for i in range(1, num_products + 1)],
    'category': product_categories,
    'price': product_prices,
    'temp_stock_status': np.random.choice(['In Stock', 'Out of Stock'], size=num_products) # عمود مؤقت ملوش عازة
})

num_orders = 5000
order_ids = [f"ORD-{i:05d}" for i in range(1, num_orders + 1)]
order_users = np.random.choice(user_ids, size=num_orders)
order_products = np.random.choice(product_ids, size=num_orders)
quantities = np.random.choice([1, 2, 3, 4, 5], size=num_orders, p=[0.6, 0.2, 0.1, 0.07, 0.03])
order_dates = [datetime(2025, 1, 1) + timedelta(days=int(np.random.randint(0, 365))) for _ in range(num_orders)]

df_orders = pd.DataFrame({
    'order_id': order_ids,
    'user_id': order_users,
    'product_id': order_products,
    'quantity': quantities,
    'order_date': order_dates,
    'payment_method': np.random.choice(['Credit Card', 'PayPal', 'Cash on Delivery', 'Unknown'], size=num_orders, p=[0.5, 0.2, 0.25, 0.05])
})

df_users.loc[df_users.sample(frac=0.03).index, 'country'] = np.nan

df_users.to_csv('ecommerce_users.csv', index=False)
df_products.to_csv('ecommerce_products.csv', index=False)
df_orders.to_csv('ecommerce_orders.csv', index=False)

print(" ecommerce_users.csv, ecommerce_products.csv, ecommerce_orders.csv")

```

```sql
/*1-Data Cleaning*/
/*Drop not needed column*/
alter table ecommerce_products
drop column temp_stock_status;

/*Change column type to be readable*/
alter table ecommerce_products
alter column price Decimal(10,2);

/*fill null values*/
update ecommerce_users
set country ='Unknown'
where country IS NULL;
```
##Data Exploration
```sql
/*2-Data Exploration*/
/* Calculate revenue per product*/
SELECT p.category,p.product_name, sum(o.quantity *p.price)as total_revenue

FROM ecommerce_products p
join ecommerce_orders o ON  p.product_id = o.product_id
group by p.category,p.product_name
ORDER BY total_revenue DESC;

/*Customer VIP Analysis and get top 10 customers spending*/
CREATE VIEW dim_product AS
SELECT p.product_id,p.category,p.product_name, sum(o.quantity *p.price)as total_revenue

FROM ecommerce_products p
join ecommerce_orders o ON  p.product_id = o.product_id
group by p.category,p.product_id,p.category,p.product_name
GO

/*Category popularity by Country*/

CREATE VIEW dim_sales AS
SELECT
        o.order_id,o.order_date,o.quantity,p.product_name,
        p.category,o.product_id,s.user_name,s.country, 
        p.price,s.user_id

FROM ecommerce_products p
join ecommerce_orders o ON  p.product_id = o.product_id
join ecommerce_users s ON o.user_id = s.user_id

GO

/*Calculate CLV*/

CREATE VIEW dim_Customers AS
SELECT 
       p.category,s.user_id,s.user_name
       
FROM ecommerce_products p
join ecommerce_orders o ON  p.product_id = o.product_id
join ecommerce_users s ON o.user_id = s.user_id
GO

```






