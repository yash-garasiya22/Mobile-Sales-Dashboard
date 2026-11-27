# Mobile-Sales-Dashboard
# 📱 Mobile Sales Performance & Time-Intelligence Dashboard

An interactive 3-page Power BI executive dashboard designed to track **769M in total mobile sales**, **19K units sold**, **4K transactions**, and **40.11K average price** across Indian cities, smartphone brands, payment modes, and time-intelligence comparisons.

---

## 📝 Project Overview / Purpose
The **Mobile Sales Dashboard** gives retail and sales managers a complete view of smartphone sales performance across India. By combining geographic breakdowns, customer payment preferences, product ratings, and dynamic DAX time-intelligence reports (**MTD Report** and **Same Period Last Year**), this dashboard enables teams to track monthly momentum and compare year-over-year growth in real time.

---

## 🗂️ Dataset Overview & Key Columns
The data model consists of a `Sales_Data` fact table (**3,835 rows** and **12 columns**) connected to a `Custom_Calendar` date table (**1,461 rows** across 2 columns) for accurate time-intelligence calculations:

### Important Columns
* **Transaction & Product Info:** `Transaction ID`, `Date`, `Brand` (Apple, Samsung, OnePlus, etc.), `Mobile Model`, `Units Sold`, `Price Per Unit`, `Total Sales`
* **Customer & Payment Details:** `Customer Name`, `Customer Age`, `City` (Delhi, Mumbai, Kolkata, etc.), `Payment Method` (UPI, Debit Card, Credit Card, Cash)
* **Customer Feedback:** `Customer Ratings`, `Rating Status` (Good, Average, etc.)
* **Time Intelligence (`Custom_Calendar`):** `Date`, `Day Name`

---

## 🛠️ Tech Stack & Tools
The dashboard was built using the following tools and techniques:
* 📊 **Power BI Desktop** – Core data visualization, geographic mapping, and multi-page reporting.
* 🧹 **Power Query** – Data cleaning, type formatting, and preparing the sales dataset.
* 🧮 **DAX (Data Analysis Expressions)** – Custom measures including `Total Sales`, `Total Quantity`, `Total Transaction`, `Average Price`, `MTD` (Month-to-Date), and `Same Period Last Year` (`SAMEPERIODLASTYEAR`) comparisons.
* 🔗 **Data Modeling & Custom Calendar** – Star-schema relationship between `Sales_Data` and `Custom_Calendar` to power dynamic date hierarchies and YoY/MTD trend analysis.
* 🎛️ **Interactive Navigation & Slicers** – Left-sidebar page navigation buttons (**Dashboard**, **MTD Report**, **Same Period Last Year**) paired with dynamic slicers for **Mobile Model**, **Payment Method**, **Brand**, and **Date Hierarchy**.

---

## 📊 Dashboard Pages & Key Insights
1. **Main Dashboard (`Dashboard`):**
   * **Executive KPIs:** Displays **769M Total Sales**, **19K Total Quantity**, **4K Transactions**, and **40.11K Average Price**.
   * **Regional & Brand Performance:** Interactive India map and city matrix tracking sales across major hubs like Delhi and Mumbai, alongside top-selling models (e.g., iPhone SE, iPhone 11, iPhone 12).
   * **Payment & Rating Breakdown:** Tracks transactions across **UPI, Debit Card, Credit Card, and Cash**, plus customer rating distribution and day-of-week sales trends.
2. **MTD Report (`MTD Report`):**
   * Tracks Month-to-Date cumulative growth across **Year, Quarter, Month, and Day**, highlighting upward sales momentum reaching **23M MTD** across **588 units**.
3. **Same Period Last Year (`Same Period Last Year`):**
   * Compares current sales (**253M**) against prior-year performance (**264M**) across yearly, quarterly, and monthly intervals to evaluate year-over-year growth.

---

## 📁 Files in This Repository
* `MS_Dashboard.pbix` – Full interactive Power BI Desktop report file.
* `Preview/` – https://github.com/yash-garasiya22/Mobile-Sales-Dashboard/blob/main/ScreenShort%20of%20mobile%20sales%20dashboard.png

---

## 👤 Author
**Yash Garasiya**  
* **LinkedIn:** [://linkedin.com](https://www.linkedin.com/in/
yash-garasiya-9137b2400
 
* **Email:** yashgarasiya2@gmail.com
