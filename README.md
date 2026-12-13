# Retail Fashion — Customer Purchase Behavior Analysis (Excel Dashboard)


## 📌 Business Problem Statement

A retail fashion company wants to analyze customer purchase behavior to improve marketing, inventory planning, and product recommendations. The objective of this end-to-end analysis is to understand:
• Which customer segments and demographics contribute the most revenue
• Revenue trends across product categories, seasons, and purchase frequencies
• How shipping types, discounts, promo codes, and payment methods influence purchasing behavior

## 📂 Dataset Overview

• Source: Customer Purchase Dataset (3,900 records, 18 original features + 3 engineered features)
• Key Fields: Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, and Frequency of Purchases.

## 🛠️ Workflow & Methodology

1. Data Loading & Inspection: Imported raw CSV data into Spreadsheets and verified column structures and data types.
2. Data Cleaning:
	• Checked for duplicate records using Customer ID + Item Purchased (0 duplicates found).
	• Standardized text and binary (Yes/No) fields and formatted numeric fields (Currency for Purchase Amount, Number for Age, Previous Purchases, and Review Rating).
3. Data Preprocessing (Feature Engineering):
	• Age Group: Categorized customers into Young (≤25), Adult (26–50), and Senior (>50) using nested IF formulas.
	• Revenue: Mapped Purchase Amount (USD) for standardized aggregation.
	• Subscription Flag: Encoded Subscription Status into binary 1 (Yes) and 0 (No).
4. Dashboard & Visualization: Built 9 PivotTables & Charts alongside 4 KPI cards and interactive slicers (Season, Gender, Subscription Status).

## 📊 Key Insights & Findings

• Core Revenue Drivers: Clothing ($104,264) and Accessories ($74,200) account for over 76% of total revenue ($233,081 across 3,900 orders; $59.76 average order value).
• Seasonal Stability: Fall ($60,018) is the peak revenue season, though sales remain consistent across Spring, Winter, and Summer.
• Demographic Split: Adults (26–50) represent the highest-spending age bracket, and Male shoppers contribute ~68% of total revenue.
• Promotions & Loyalty: 57% of revenue comes from non-discounted orders, and total spend across repeat-purchase tiers (1–50) stays flat—indicating untapped potential for VIP loyalty incentives.

## 💡 Strategic Recommendations

1. Double Down on High-Margin Bundles: Pair top-selling Clothing items with Accessories via seasonal Fall/Spring bundles to lift the $59.76 average order value.
2. Launch Tiered Loyalty Perks: Introduce spend-based rewards for repeat customers (20+ previous purchases) to encourage higher order values rather than flat repeat spending.
3. Targeted Female & Young Adult Campaigns: Run seasonal promotions tailored to Female and Young (≤25) segments to capture growth in underrepresented demographics.

## 📸 Dashboard Preview

![Dashboard Preview](Dashboard_Screenshot.png)
