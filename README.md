# RealTimeBiz Insights 📊  
**Real-Time Sales & Marketing Analytics System**  
**Status:** In Progress 🚧  

---

## 📌 Project Overview

**RealTimeBiz Insights** is a lightweight and modular system designed to help small and medium businesses track sales and marketing performance in real-time using automation tools and interactive reporting.

It integrates **Google Sheets**, **Google Apps Script**, **Power Automate**, and (eventually) **Power BI** to automate data collection, KPI tracking, and scheduled reporting — all without the need for complex or expensive systems.

---

## 🎯 Objectives

- Automate daily sales KPI calculations (e.g., total sales, top products)
- Send email alerts when performance thresholds are crossed (e.g., drop in sales)
- Schedule weekly summary reports with Power Automate
- Provide clean data for future integration with Power BI dashboards

---

## 🧰 Tools & Technologies

| Tool              | Purpose                          |
|-------------------|----------------------------------|
| Google Sheets     | Data entry and storage           |
| Google Apps Script| Automation for KPIs & alerts     |
| Power Automate    | Scheduled report delivery        |
| Power BI *(Planned)* | Interactive data visualization |

---

## 📁 Current Features (as of Aug 2025)

- ✅ Structured sales tracking sheet (Customers, Products, Transactions)
- ✅ Automated KPI calculations via Apps Script
- ✅ Triggered email alerts when sales drop below target
- 🔄 Power Automate integration in progress (weekly reports)

---

## 📅 Planned Features

- ⏳ Power BI dashboard for real-time visualization
- ⏳ Dynamic filtering by product, region, and time period
- ⏳ WhatsApp or Teams integration for real-time alerts

## 📆 Day 1 – Setup & Base Structure (Aug 7, 2025)

### ✅ What was done:

1. **Created Base Data Structure in Google Sheets:**

   * ✅ Sheet 1 – `Customers`: Contains fields like `CustomerID`, `Name`, `Email`, `Phone`, `Region`, and `Joined Date`.
   * ✅ Sheet 2 – `Products`: Contains `ProductID`, `Name`, `Category`, `Unit Price`, and `CreatedDate`.
   * ✅ Sheet 3 – `Transactions`: Contains `TransactionID`, `CustomerID`, `ProductID`, `Quantity`, `Total`, and `TransactionDate`.
   * ✅ Sheet 4 – `KPIs`: Tracks daily `Total Sales`, `Top Products`, `Total Transactions`, and `Avg Sale`.

2. **Standardized Date Tracking:**

   * Each sheet now includes a proper date column (`Joined Date`, `CreatedDate`, `TransactionDate`) to track when each record is added.
   * Date format standardized to `yyyy-mm-dd hh:mm` using Google Sheets formatting options.

3. **Implemented Auto-Timestamping with Apps Script:**

   * Created a dynamic `onEdit` trigger that automatically fills the appropriate date column **only once** when a new row is added.
   * The script detects the relevant column (`CreatedDate`, `Joined Date`, etc.) and sets the timestamp if it’s empty.
   * Prevents overwriting on future edits.

   ```javascript
   function onEdit(e) {
     const sheet = e.source.getActiveSheet();
     const editedRange = e.range;
     const row = editedRange.getRow();
     if (row === 1) return;

     const headers = sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0];
     const possibleDateHeaders = ["CreatedDate", "Joined Date", "TransactionDate", "Date"];
     const dateColIndex = headers.findIndex(h => possibleDateHeaders.includes(h));
     if (dateColIndex === -1) return;

     const dateCell = sheet.getRange(row, dateColIndex + 1);
     if (!dateCell.getValue()) {
       dateCell.setValue(new Date());
     }
   }
   ```

4. **Data Entry Validation:**

   * Applied dropdown menus in the `Transactions` sheet for selecting `CustomerID` and `ProductID` using **Data Validation** based on the `Customers` and `Products` sheets.
   * This ensures referential integrity similar to relational databases.

5. **UI & Structure Enhancements:**

   * Applied conditional formatting and color coding per sheet to distinguish tabs (e.g., green for Customers, blue for Transactions).
   * Used `=TODAY()` for testing but replaced it with static timestamps using Apps Script for accurate data.

---

## 🔍 Next Steps (Day 2 Preview):

* Develop KPI calculations using Google Apps Script.
* Start logic for calculating daily total sales, average sale, and top product.
* Add automation to populate KPIs sheet on edit or schedule.

## 🧪 How to Use

> ⚠️ This project is currently under development.  
> A sample Google Sheet template and setup guide will be provided soon.

---

## 📸 Screenshots

_Coming soon_

---


