# 💳 Credit Card Customer & Transaction Report - Power BI

## 📌 Project Overview
This project analyzes credit card customer behavior and transaction patterns to help the bank understand revenue drivers, customer segments, and weekly growth.

Two interactive dashboards are built:
1.  **Customer Report** - Who are our customers?
2.  **Transaction Report** - How are they spending?

## 📊 Key KPIs
- **Total Revenue:** 55M
- **Total Transaction Amount:** 46M
- **Total Interest Earned:** 7.84M
- **Total Transactions:** 66K
- **Activation Rate:** 57.5%
- **Delinquent Rate:** 6.06%

## 🛠️ Tools Used
- Power BI Desktop
- DAX
- Power Query
- Excel / CSV - `cust_detail` & `cc_detail`

## 📂 Dataset
- `cust_detail` - Customer demographics: Age, Income, Gender, Job, Education, Marital Status
- `cc_detail` - Transaction details: Card Category, Use Chip, Expenditure Type, Week, Revenue

## 🧮 Key DAX Measures Created

**1. Age Group:**
```dax
AgeGroup = SWITCH(TRUE(),
 [customer_age] < 30, "20-30",
 [customer_age] < 40, "30-40",
 [customer_age] < 50, "40-50",
 [customer_age] < 60, "50-60",
 "60+")2. Income Group:daxIncomeGroup = SWITCH(TRUE(),
 [income] < 35000, "Low",
 [income] < 70000, "Med",
 "High")3. Revenue & WoW Growth:daxRevenue = SUM(annual_fees) + SUM(total_trans_amt) + SUM(interest_earned)

Current_week_Revenue = CALCULATE(SUM([Revenue]), FILTER(ALL(cc_detail), [week_num2] = MAX([week_num2])))

Previous_week_Revenue = CALCULATE(SUM([Revenue]), FILTER(ALL(cc_detail), [week_num2] = MAX([week_num2])-1))

## 📈 Project Insights - Week 53 (31st Dec)
WoW Change:
Revenue increased by 28.8%
Total Transaction Amt & Count increased by 22.6% & 19.8%

Overview YTD:
Overall revenue is 55M, Total interest is 7.84M
Male customers contributing more - 31M vs Female 26M
Blue & Silver cards contributing to 93% of overall transactions
TX, NY & CA contributing to 68% of revenue
Bills & Grocery contribute ∼50% of total revenue
Businessman segment is highest revenue contributor
## 📸 Dashboard Preview
<img width="965" height="551" alt="image" src="https://github.com/user-attachments/assets/2333a41f-a2a1-4abe-9942-ed491ba985cb" />
<img width="958" height="544" alt="image" src="https://github.com/user-attachments/assets/eccc2f5a-3741-4102-8671-856133c041d0" />



👩‍💻 Author
Ravita Rajput

