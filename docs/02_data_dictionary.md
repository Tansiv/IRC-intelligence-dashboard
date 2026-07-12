# 02_data_dictionary.md

# Data Dictionary

## Project
**Customer Shopping Trends Analysis**

## Purpose
This document defines every field in the dataset used for the Customer Shopping Trends Analysis project. It provides the business meaning, data type, and important data quality observations identified during the Data Quality Audit (DQ_Audit). This documentation helps analysts, recruiters, and future developers understand the dataset before performing analysis or building dashboards.

---

| Column Name | Description | Data Type | Data Quality Notes |
|-------------|-------------|-----------|--------------------|
| **Transaction ID** | Unique identifier for each purchase transaction. | Text | Primary transaction key. No missing values. 10,000 unique records. |
| **Customer ID** | Unique identifier assigned to each customer. | Text | No missing values. 2,581 unique customers indicating repeat purchases. |
| **Purchase Date** | Date when the purchase was completed. | Date | Complete date field ranging from **01-Jan-2023** to **31-Dec-2024**. No missing values. |
| **Age** | Customer's age at the time of purchase. | Number | Values range from **18–59** years. No missing or invalid ages detected. |
| **Gender** | Customer gender. | Text | No missing values. Contains two distinct categories. |
| **Location** | Customer's geographic location or city. | Text | No missing values. Contains 20 unique locations. |
| **Online/Offline** | Indicates whether the purchase was made online or in a physical store. | Text | Complete field with two purchase channels. |
| **Online Store** | Name of the online marketplace or website where the purchase was made. | Text | **22% blank values are expected** because offline/in-store purchases do not have an online store. These are business-rule blanks, not missing data. |
| **Category** | Product category purchased (e.g., Clothing, Electronics, etc.). | Text | Complete field with three product categories. |
| **Item Purchased** | Name of the purchased product. | Text | No missing values. Contains 24 unique products. |
| **Brand** | Brand of the purchased item. | Text | Complete field with 13 distinct brands. |
| **Color** | Color variant of the purchased product. | Text | No missing values. Contains 11 unique color values. |
| **Size** | Product size selected by the customer. | Text | **10% blank values** because some products do not have size attributes (e.g., accessories or electronics). Considered expected missing values. |
| **Quantity** | Number of units purchased in a transaction. | Number | Values range from **1–4**. No missing values. |
| **Purchase Amount (₹)** | Total purchase value of the transaction. | Number | Values range from **₹67–₹22,306**. No missing values or negative amounts detected. |
| **Discount (%)** | Discount percentage applied to the purchase. | Number | Values range from **0–70%**. Includes transactions without discounts (0%). |
| **Festival/Sale** | Promotional campaign, festival, or seasonal sale associated with the purchase. | Text | **68% blank values** because most purchases occurred outside promotional events. These blanks are expected and should not be treated as missing data. |
| **Shipping Charge (₹)** | Shipping cost charged for the order. | Number | Values range from **₹0–₹199**. Zero indicates free shipping. |
| **Delivery Speed** | Delivery service level selected for the order. | Text | **22% blank values** correspond to offline/in-store purchases where delivery was not required. Expected business-rule blanks. |
| **Delivery Time (Days)** | Number of days required to deliver the order. | Number | Values range from **0–8** days. Zero indicates same-day pickup or in-store purchase. |
| **Subscription Status** | Indicates whether the customer has an active membership or subscription. | Text | Complete field with two subscription statuses. |
| **Payment Method** | Payment method used during checkout. | Text | No missing values. Seven payment methods recorded. |
| **Review Rating** | Customer satisfaction rating given after purchase. | Number | Rating scale ranges from **1–5**. No missing values. |
| **Return Status** | Indicates whether the purchased item was returned. | Text | Complete field with two return outcomes. |
| **Previous Purchases** | Number of purchases previously made by the customer before the current transaction. | Number | Values range from **0–28**. No missing values. |
| **Frequency of Purchases** | Customer purchase frequency category (e.g., Weekly, Monthly). | Text | Complete field with five purchase frequency categories. |

---

## Data Quality Summary

### Dataset Overview

- **Total Records:** 10,000
- **Total Columns:** 26
- **Duplicate Transaction IDs:** 0
- **Invalid Purchase Amounts:** None
- **Invalid Age Values:** None

### Business Rule Missing Values

The following fields contain intentional blank values rather than data quality issues:

| Column | Reason |
|--------|--------|
| **Online Store** | Blank for offline/in-store purchases. |
| **Delivery Speed** | Blank for purchases that do not require delivery (offline purchases). |
| **Festival/Sale** | Blank when no promotional event or seasonal campaign was applied. |
| **Size** | Blank for products where size is not applicable. |

These values should **not** be imputed during analysis, as they represent valid business scenarios.

---

## Notes

- All identifier fields are complete and unique where expected.
- No duplicate transactions were identified.
- Numeric fields contain valid business ranges.
- Date values cover a continuous two-year period (2023–2024).
- Missing values observed in selected columns are business-rule driven and should be preserved during analysis rather than treated as data quality errors.

---
**Prepared for:** Customer Shopping Trends Analysis Project  
**Document:** `docs/02_data_dictionary.md`