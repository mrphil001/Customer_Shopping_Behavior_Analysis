# Customer Behavior Analysis

An end-to-end data analysis project using Python, PostgreSQL and Power BI to understand customer shopping behavior and identify opportunities to improve sales, customer satisfaction, loyalty, engagement, marketing and product strategy.

## Dashboard

![Customer Behavior Dashboard](Screenshot%202026-12-27%20222928.png)

## Tools Used

- Python and pandas in Google Colab for data preparation
- PostgreSQL and pgAdmin for SQL analysis
- Power BI for dashboard development

## Dataset

The dataset contains 3,900 customer records and 19 columns, including demographics, product category, purchase amount, review rating, subscription status, shipping type, discount usage and previous purchases.

## Key Findings

- Total revenue is **$233,081** from **3,900 customers**.
- Average purchase amount is **$59.76** and average review rating is **3.75**.
- **Clothing** generates the highest revenue at **$104,264**, followed by Accessories at **$74,200**.
- **Young Adults** generate the highest revenue by age group at **$62,143**.
- Male customers generate **$157,890** in revenue compared with **$75,191** from female customers, mainly because the dataset contains more male customers. Average spending is similar between the two groups.
- Most customers are loyal or repeat buyers: **3,116** customers have more than 10 previous purchases.
- Subscribers do not spend more per purchase than non-subscribers: **$59.49 vs $59.87** on average.
- Repeat buyers subscribe at a higher rate than other customers: **27.56% vs 22.41%**.
- Jewelry, Blouse and Pants are among the most purchased products, with **171 orders each**.
- Gloves have the highest average review rating at **3.86**.
- Hat, Sneakers and Coat have the highest percentage of discounted purchases.

## Business Recommendations

1. **Protect and grow Clothing and Accessories.** Together they generate $178,464, about 77% of total revenue. Keep Blouse, Pants, Shirt, Dress and Jewelry well stocked and visible, while testing whether Outerwear needs a wider product range because it has only Jacket and Coat and contributes $18,524.
2. **Prioritize Young Adults without ignoring other age groups.** Young Adults generate $62,143 and spend $60.45 on average, but Middle-aged customers are close at $59,197. Use Young Adult-focused creative and product bundles, then compare campaign response by age group.
3. **Turn repeat buyers into subscribers.** Customers with more than five previous purchases subscribe at 27.56%, compared with 22.41% for other customers. Trigger subscription offers after repeat purchases and give loyal customers early access, member-only bundles or free express shipping.
4. **Redesign the subscription value proposition.** Subscribers spend $59.49 on average, slightly less than non-subscribers at $59.87. Add benefits that encourage larger baskets, such as free shipping above a threshold, member pricing on selected categories, or rewards for repeat orders, and measure average order value before and after the change.
5. **Use discounts more selectively.** Hat, Sneakers, Coat, Sweater and Pants have discount rates between 47% and 50%. Test smaller discounts, bundle offers or minimum-basket thresholds on these products and track revenue, conversion and margin rather than discounting automatically.
6. **Promote high-satisfaction products.** Gloves, Sandals, Boots, Hat and Skirt have the highest average ratings. Feature their reviews in product pages and campaigns. Investigate Shirt, Jeans and Blouse because they sell well but have comparatively low ratings.
7. **Build loyalty journeys for Returning customers.** Returning customers spend the most on average at $60.93, while New customers are only 83 of 3,900. Use onboarding offers and reminders to move New customers to a second purchase and Returning customers into the Loyal segment.
8. **Investigate the female customer opportunity.** Female customers are only 1,248 of 3,900 customers but spend slightly more on average than male customers ($60.25 vs $59.54). Test female-focused acquisition and product campaigns instead of assuming male customers are more valuable.
9. **Use shipping offers carefully.** Express customers spend $60.48 on average versus $58.46 for Standard, but the difference is small. Test free or discounted Express shipping for loyal and high-value customers and measure whether basket size increases enough to cover delivery costs.

## Project Files

- `customer_shopping_behavior_original.csv` — original dataset before cleaning
- `customer.csv` — cleaned and transformed dataset used for analysis
- `Customer_Shopping_Behavior_Analysis.ipynb` — Python notebook for data cleaning and transformation in Google Colab
- `customer_behavior_sql_analysis.sql` — SQL queries for the 10 business questions
- `customer_behavior_dashboard.pbix` — Power BI dashboard
- `Screenshot 2026-12-27 222928.png` — Power BI dashboard screenshot
- `customer-behaviour-analysis-summary.pdf` — final analysis summary and business recommendations
- `customer-behaviour-customer-behavior-presentation.pptx` — business presentation
- `Business Problem  Document.pdf` — original business problem document

## SQL Analysis

The SQL file answers 10 business questions covering revenue by gender and age group, discount behavior, product ratings, shipping, subscriptions, customer segmentation and top products by category.
