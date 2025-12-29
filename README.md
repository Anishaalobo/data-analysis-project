# Customer Shopping Behavior Analysis

## Project Overview
This project analyzes customer shopping behavior using transactional data from 3,900 purchases. The aim is to uncover insights into spending patterns, customer segmentation, product preferences, and subscription behavior to support strategic business decisions.

---

## Dataset Summary
- Total Records: 3,900  
- Total Features: 18  

### Key Attributes
**Customer Demographics**
- Age  
- Gender  
- Location  
- Subscription Status  

**Purchase Details**
- Item Purchased  
- Category  
- Purchase Amount  
- Season  
- Size  
- Color  

**Behavioral Attributes**
- Discount Applied  
- Promo Code Used  
- Previous Purchases  
- Purchase Frequency  
- Review Rating  
- Shipping Type  

**Missing Data**
- 37 missing values identified in Review Ratings

---

## Exploratory Data Analysis (Python)

### Key Steps Performed
- Loaded dataset using Pandas  
- Explored dataset using `info()` and `describe()`  
- Handled missing values (imputed Review Rating using category-wise median)  
- Converted column names to snake_case  
- Feature Engineering:
  - Created `age_group`
  - Created `purchase_frequency_days`
- Checked redundancy between discount variables and dropped `promo_code_used`
- Connected Python to PostgreSQL
- Loaded cleaned dataset into the database for further SQL analysis

---

## SQL Business Analysis
PostgreSQL queries were used to answer key business questions including:

1. Revenue comparison by gender  
2. Identification of high-spending discount users  
3. Top 5 highest-rated products  
4. Comparison of Standard vs Express shipping purchase behavior  
5. Revenue comparison between subscribers and non-subscribers  
6. Identification of discount-dependent products  
7. Customer segmentation (New, Returning, Loyal)  
8. Top 3 products in each category  
9. Relationship between repeat buyers and subscription likelihood  
10. Revenue contribution by age group  

---

## Power BI Dashboard
An interactive Power BI dashboard was created to visualize:
- Revenue distribution
- Customer segmentation
- Product performance
- Impact of discounts
- Subscription trends

---

## Business Recommendations
- Promote subscription plans with exclusive benefits  
- Implement loyalty programs to retain repeat buyers  
- Review and optimize discount strategy  
- Highlight top-rated and best-selling products in marketing campaigns  
- Focus targeted marketing on high-revenue age groups and express-shipping users  

---

## Tech Stack
- Python (Pandas, NumPy)
- PostgreSQL
- Power BI
- Jupyter Notebook

---

## Suggested Project Structure
```
├── data/
├── notebooks/
├── sql/
├── dashboard/
├── README.md
```

---

## Future Enhancements
- Customer churn prediction  
- Customer lifetime value (CLV) modeling  
- Product recommendation system
