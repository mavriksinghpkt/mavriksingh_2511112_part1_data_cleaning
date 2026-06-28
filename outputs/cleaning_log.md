### Data Cleaning Log

## Project Overview

This document summarizes the data cleaning, validation, and business rule implementation performed on the retail order dataset. The objective was to prepare a clean, consistent, and analysis-ready dataset while preserving the original raw data.

---

## Issues Found

The dataset was checked for the following data quality issues:

* Inconsistent text formatting across categorical fields
* Leading, trailing, and extra spaces
* Missing values
* Duplicate records
* Duplicate Order IDs with conflicting information
* Invalid or inconsistent date values
* Ship dates earlier than order dates
* Missing and invalid discount values
* Sales and profit calculation mismatches
* Order status and payment status inconsistencies

---

## Cleaning Actions Performed

# Text Standardization

* Removed leading and trailing spaces using TRIM.
* Removed unnecessary extra spaces and unwanted special characters where applicable.
* Standardized text case across selected fields.
* Standardized similar category and status names.

# Date Validation

* Standardized Order Date and Ship Date into a consistent date format.
* Identified missing and invalid dates.
* Flagged records where Ship Date occurred before Order Date.
* Calculated Shipping Delay (days).

# Duplicate Handling

* Removed exact duplicate records.
* Identified duplicate Order IDs with conflicting information.
* Conflicting records were retained and flagged for manual review.

# Business Rule Validation

* Filled missing Region values with **Unknown**.
* Filled missing Ship Mode values with **Unknown**.
* Replaced missing Discount values with **0** only when other sales fields were valid.
* Flagged negative or out-of-range discount values.
* Excluded Cancelled orders from completed sales summaries.
* Excluded Failed Payment orders from completed sales summaries.
* Reported Refunded orders separately.

# Calculated Columns

The following calculated fields were created:

* cleaned_discount
* calculated_sales
* calculated_profit
* profit_margin
* shipping_delay_days
* order_month
* order_year
* data_quality_flag

---

# Business Rules Applied

* Missing Region → Filled as **Unknown**
* Missing Ship Mode → Filled as **Unknown**
* Missing Discount → Replaced with **0** only when valid
* Negative Discount → Flagged as Invalid
* Discount above allowed range → Flagged as Invalid
* Ship Date before Order Date → Flagged as Invalid Shipping Record
* Cancelled Orders → Excluded from completed sales summaries
* Failed Payments → Excluded from completed sales summaries
* Refunded Orders → Reported separately

---

## Assumptions Made

* Original raw dataset remained unchanged.
* Only fields specified in the project requirements were modified.
* Existing formatting, column order, and workbook structure were preserved.
* Missing discounts were replaced only when supporting sales data was valid.

---

## Records Removed

* Exact duplicate records were removed.
* Total records removed are documented in the Data Quality Report.

---

## Records Flagged

Records were flagged for review in cases such as:

* Conflicting duplicate Order IDs
* Invalid discounts
* Invalid or missing dates
* Invalid shipping sequence
* Other business rule violations

Final counts are available in the Data Quality Report.

---

## Limitations

* Business decisions were based only on the provided dataset.
* Conflicting duplicate records were not automatically corrected.
* Missing business information was not inferred beyond the defined project rules.
* Manual review may still be required for flagged records.

---

## Outcome

The final cleaned dataset is standardized, validated, analysis-ready, and supported by data quality reports and pivot summaries for business review.
