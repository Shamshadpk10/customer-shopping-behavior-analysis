# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing customer shopping behavior using Python, PostgreSQL, and Power BI to generate actionable business insights.

---
## 📊 Dashboard Preview

![Dashboard](dashboard.png)

---

## 📌 Project Overview

This project focuses on understanding customer purchasing behavior and transforming raw data into meaningful insights that can support business decision-making.

The workflow covers:
- Data Cleaning & Feature Engineering (Python)
- Business Analysis (SQL - PostgreSQL)
- Data Visualization (Power BI Dashboard)

---

## 📊 Dataset Information

- **Total Records:** 3,900+
- **Features:** 18 → 20 (after feature engineering)
- **Key Columns:**
  - Age, Gender, Category
  - Purchase Amount
  - Review Rating
  - Subscription Status
  - Shipping Type
  - Previous Purchases

---

## 🛠️ Tools & Technologies

- **Python (Pandas, NumPy)** – Data cleaning & preprocessing  
- **PostgreSQL** – Data analysis using SQL  
- **Power BI** – Interactive dashboard & visualization  

---

## ⚙️ Data Processing (Python)

- Handled missing values in `review_rating`
- Standardized column names
- Removed duplicate column (`promo_code_used`)
- Created new features:
  - `age_category` (Young Adult, Adult, Middle-aged, Senior)
  - `purchase_frequency_days`

---

## 🧠 SQL Analysis (Business Questions)

Some of the key business questions answered:

- Revenue comparison by gender  
- Impact of discounts on high-value customers  
- Top-rated products  
- Shipping type vs spending behavior  
- Subscription vs non-subscription analysis  
- Customer segmentation (New, Returning, Loyal)  
- Revenue contribution by age group  

---

## 📈 Key Insights

- 💰 Male customers generate **2x more revenue** than female customers  
- 🎯 High-value customers still use discounts → ideal for loyalty programs  
- 🔁 **80% of customers are repeat buyers** (strong retention)  
- 📦 Shipping type has **minimal impact on spending**  
- 👥 Young Adults contribute the **highest revenue**  

---



## 💡 Business Recommendations

- Target high-spending customers with personalized offers  
- Improve subscription benefits to increase conversions  
- Focus marketing on high-revenue segments (Young Adults)  
- Optimize inventory based on top-performing products  

---

## 📂 Project Structure
