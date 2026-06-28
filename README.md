### Retail Sales Data Cleaning & Validation Project

## Problem Summary

The objective of this project was to clean, validate, and prepare a retail sales dataset for business analysis. The original dataset contained inconsistencies such as missing values, duplicate records, inconsistent text formatting, invalid dates, discount issues, and calculation mismatches. The cleaned dataset was prepared to ensure accurate reporting and reliable business insights.

---

## Dataset Description

The dataset contains order-level retail sales information exported from multiple internal systems. It includes customer details, product information, sales transactions, shipping details, payment status, discounts, costs, profits, and order status.

The project focused on transforming the raw dataset into a clean and analysis-ready dataset while preserving the original data structure and workbook formatting.

---

## Tools Used

* Microsoft Excel
* Pivot Tables
* Excel Formulas

  * TRIM
  * SUBSTITUTE
  * IF
  * IFERROR
  * YEAR
  * TEXT
  * COUNTIF
  * SUMIFS
* Find & Replace
* Flash Fill
* Data Validation
* Conditional Formatting (where applicable)

---

## Cleaning Steps Performed

* Preserved the original raw dataset without modification.
* Removed leading, trailing, and extra spaces from text fields.
* Standardized text case and corrected inconsistent category names.
* Cleaned customer, location, shipping, payment, and order status fields.
* Standardized Order Date and Ship Date into a consistent format.
* Identified missing and invalid date values.
* Calculated shipping delay in days.
* Detected and handled duplicate records.
* Flagged duplicate Order IDs with conflicting information.
* Applied business rules for missing values and invalid discounts.
* Created calculated columns for sales, profit, profit margin, month, year, and data quality status.
* Prepared data quality reports and pivot summaries.

---

## Business Rules Applied

* Missing Region values were replaced with **Unknown**.
* Missing Ship Mode values were replaced with **Unknown**.
* Missing Discount values were treated as **0** only when other sales fields were valid.
* Negative and out-of-range discounts were flagged as invalid.
* Ship Dates occurring before Order Dates were flagged.
* Cancelled orders were excluded from completed sales summaries.
* Failed payment orders were excluded from completed sales summaries.
* Refunded orders were reported separately for analysis.

---

## Summary of Data Quality Issues Found

The dataset validation identified the following quality issues:

* Missing values
* Duplicate records
* Duplicate Order IDs with conflicting information
* Invalid discount values
* Missing and invalid dates
* Invalid shipping sequences
* Sales and profit calculation mismatches
* Order and payment status inconsistencies

Appropriate cleaning, validation, and flagging were performed wherever required.

---

## Summary of Final Pivot Reports

The project includes pivot summaries for:

* Sales and Profit by Region
* Sales and Profit by Category and Sub-Category
* Order Count by Ship Mode
* Profit Margin by Customer Segment
* Refunded, Cancelled, and Failed Orders by Region
* Monthly Sales Trend

Selected pivot tables also include sorting and filtering for improved business analysis.

---

## Key Business Insights

* Regional sales performance can be compared using cleaned sales data.
* Product categories with higher profitability can be identified.
* Customer segment profitability is easier to evaluate after data validation.
* Monthly sales trends help understand seasonal business performance.
* Shipping performance can be monitored using calculated shipping delays.
* Refunded, cancelled, and failed payment orders are isolated for better operational monitoring.

---

# Assumptions and Limitations

# Assumptions

* The raw dataset remained unchanged throughout the project.
* Only the specified business rules were applied.
* Missing values were handled only where permitted.
* Conflicting duplicate records were retained and flagged for manual review.

# Limitations

* Business validation was limited to the provided dataset.
* Some flagged records may require manual verification.
* No external business data was used during the cleaning process.

---

## Screenshots Included

The project contains the following screenshots:

* Raw Data Preview
* Cleaned Data Preview
* Pivot Summary 1
* Pivot Summary 2

These screenshots provide visual evidence of the data cleaning process and final business summaries.


