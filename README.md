# Dashboard-of-customer-churn
# 📊 Customer Churn Dashboard (Power BI)

An interactive **Power BI dashboard** that shows why customers leave a telecom company. It helps business users see the overall churn rate and which customer groups (contract type, payment method, tenure, gender) are most likely to churn.

## 🎯 Project Objective

Customer churn means customers stop using a company's service. Losing customers reduces revenue, so businesses want to know **who is leaving and why**. This dashboard answers questions like:

- How many customers do we have, and how many have churned?
- What is the overall churn rate?
- Which contract types and payment methods have the most churn?
- How do monthly charges change with customer tenure?

## 📈 What the Dashboard Shows

**KPI cards**
- Total Customers
- Churned Customers
- Non-Churned Customers
- Churn Rate (also shown as a gauge)

**Charts**
- **Churn Distribution:** donut chart of churned vs. non-churned customers
- **Churn by Contract Type:** bar chart (Month-to-month, One year, Two year)
- **Churn by Payment Method:** bar chart for each payment type
- **Average Monthly Charges by Tenure:** line chart

**Filters (slicers)**
- Contract type
- Gender

Click any slicer to update every chart on the page.

## 🧮 Data Used

- **Dataset:** Telco Customer Churn dataset
- **Table in Power BI:** `churn_cleaned` (the cleaned version of the raw data)
- **Main columns used:** `customerID`, `Churn`, `Contract`, `PaymentMethod`, `tenure`, `MonthlyCharges`, `gender`
- **Custom measures:** `Churn Rate`, `Non-Churned Customers`

## 🛠️ Tools Used

- Power BI Desktop
- Data cleaning (Excel / Python / Power Query)
- DAX (for measures such as Churn Rate)

## 📂 Project Structure

```text
churn-dashboard/
│
├── churn_dashboard.pbix      # Power BI dashboard file
├── data/
│   ├── raw/                  # Original dataset (CSV)
│   └── cleaned/              # Cleaned dataset used in the dashboard
├── screenshots/
│   └── dashboard.png         # Image of the dashboard
├── .gitignore
└── README.md
```

## 🚀 How to Open the Dashboard

1. Download or clone this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/churn-dashboard.git
   ```
2. Install **Power BI Desktop** (free, Windows only) from the Microsoft Store or the Microsoft website.
3. Double-click `churn_dashboard.pbix` to open it.

> Power BI Desktop works only on Windows. On Mac, you can use Power BI in a web browser, but you cannot open `.pbix` files in it directly.

## 💡 How to Use It

1. Use the **Contract** and **Gender** slicers to focus on a group of customers.
2. Look at the KPI cards and the gauge to see how the churn rate changes.
3. Compare the bar charts to find the groups with the highest churn.

## 🔮 Future Improvements

- [ ] Add more pages (demographics, services used)
- [ ] Add a tenure group filter
- [ ] Publish the dashboard to Power BI Service and add the link here

## 👤 Author

**YOUR NAME**
** Ritik gupta **
---

⭐ If you found this project useful, please give it a star!
