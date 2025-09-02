# 🏋️‍♂️ Fitverse -- Fitness Dashboard

*Fuel & Fitness Analytics*

[![Power
BI](https://img.shields.io/badge/PowerBI-Dashboard-F2C811?logo=powerbi)](https://powerbi.microsoft.com/)\
[![Made with
DAX](https://img.shields.io/badge/Made%20with-DAX-blue?logo=microsoft)](https://learn.microsoft.com/power-bi/)\
[![License:
MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A **Power BI dashboard** designed to track **clients, trainers, revenue,
memberships, and fitness goals** in a clean, interactive way.

------------------------------------------------------------------------

## ✨ Features

-   📊 **Business KPIs**: Clients, trainers, revenue, expenses, and
    profit.\
-   💰 **Financial Trends**: Monthly revenue vs expenses analysis.\
-   🧑‍🤝‍🧑 **Membership Analytics**: Active vs expired, Platinum/Gold/Silver
    tiers.\
-   🧬 **Fitness Calculator**: BMI, BMR, TDEE, and calorie goals.\
-   🧑 **Member Directory**: Goals, BMI, status, and progress tracking.\
-   🎨 **Modern Theme**: Orange-accent UI for clarity and energy.

------------------------------------------------------------------------

## 📈 Insights

-   ✅ **100 Clients** and **20 Trainers**.\
-   💰 **Revenue:** 4.1M \| **Expenses:** 1.2M → **Profit:** 2.9M.\
-   🏆 **Membership Split:** Platinum, Gold, Silver all well
    represented, with Platinum showing higher retention.\
-   📊 **Age Category:** Majority between **25--40 years**, followed by
    **40--60 years**.\
-   ⚡ **Calorie Insights:** Personalized calorie ranges for
    **maintenance, weight loss, and gain**.

------------------------------------------------------------------------

## 📸 Dashboard Preview

https://github.com/Uday2306/fitness-analysis-dashboard/blob/main/Fitness%20dashboard.pdf

------------------------------------------------------------------------

## 🚀 How to Run

1.  Open the `.pbix` file in **Power BI Desktop**.\
2.  Refresh data sources for live updates.\
3.  Use filters/slicers to drill down by age, membership type, or
    status.

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   **Power BI Desktop** (data modeling & visuals)\
-   **DAX** (business measures)\
-   **Power Query (M)** (ETL and cleaning)

------------------------------------------------------------------------

## 📌 Use Cases

-   Gyms & Fitness Clubs: Monitor **performance & revenue**.\
-   Trainers: Track **client progress & calorie needs**.\
-   Individuals: Calculate **calorie targets & BMI health metrics**.

------------------------------------------------------------------------

# 🧑‍💻 Developer / Code Version

Here's how some of the metrics were built in **DAX** inside Power BI:

``` dax
-- Total Revenue
Total_Revenue = SUM(Finances[Revenue])

-- Total Expenses
Total_Expenses = SUM(Finances[Expenses])

-- Profit
Profit = [Total_Revenue] - [Total_Expenses]

-- Active Memberships
Active_Members = CALCULATE(COUNTROWS(Members), Members[Status] = "Active")

-- Expired Memberships
Expired_Members = CALCULATE(COUNTROWS(Members), Members[Status] = "Expired")

-- BMI (Body Mass Index)
BMI = DIVIDE(Members[Weight], (Members[Height]/100) ^ 2)

-- BMR (Basal Metabolic Rate, Mifflin-St Jeor for Males)
BMR = 10 * Members[Weight] + 6.25 * Members[Height] - 5 * Members[Age] + 5

-- TDEE (Total Daily Energy Expenditure)
TDEE = [BMR] * RELATED(ActivityLevel[Multiplier])
```

------------------------------------------------------------------------

👉 This gives both **managers** (clean business insights) and
**developers** (the DAX code logic) what they need.

------------------------------------------------------------------------
# Shoutout
This dashboard was inspired by a youtube video which made me deep dive into the powerBI's amazing features.\
👉Here's the link : \
**Part-1** : https://youtu.be/KH3TlyuEPxk?si=a3GH-02ZMhDD9Cdb
**Part-2** : https://youtu.be/jj0yJiBJjmE?si=l9F9v5fJfrChfQw0
