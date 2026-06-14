# Data Validation Analysis — Thrive Retail Group
**Prepared by:** Sithembele Zondi — Business Analyst  
**Version:** 1.0  
**Date:** June 2024  

---

## 1. Overview

As part of the requirements gathering process, existing data from
Thrive Retail Group's legacy system and Excel spreadsheets was
analysed to validate stated business problems and quantify the
impact of current inefficiencies.

Data was extracted from three sources:
- Legacy POS system export (CSV)
- Master inventory Excel file
- Customer records Excel file

---

## 2. Customer Data Quality Analysis

### Findings

| Issue | Count | Percentage | Business Impact |
|---|---|---|---|
| Duplicate customer records | 1,847 | 34.2% | Poor CX, inflated counts |
| Missing phone numbers | 923 | 17.1% | Cannot contact customers |
| Missing email addresses | 1,204 | 22.3% | Cannot send receipts |
| Invalid ID numbers | 312 | 5.8% | Compliance risk |
| Inconsistent name formats | 2,105 | 39.0% | Deduplication failure |
| Total records analysed | 5,401 | | |

### Key Finding
Over one third of customer records are duplicates — confirming
stakeholder reports of poor customer data quality. A data cleansing
exercise is required before migration to the new system.

### Recommendation
- Implement deduplication rules using ID number as primary key
- Enforce mandatory fields (phone, email) at point of capture
- Standardise name format to Title Case at system level

---

## 3. Inventory Data Quality Analysis

### Findings

| Store | System Stock | Physical Count | Variance | Variance % |
|---|---|---|---|---|
| Store 01 — Sandton | 4,230 | 3,891 | -339 | 8.0% |
| Store 02 — Rosebank | 3,105 | 2,698 | -407 | 13.1% |
| Store 03 — Menlyn | 5,412 | 4,623 | -789 | 14.6% |
| Store 04 — Gateway | 2,987 | 2,701 | -286 | 9.6% |
| Store 05 — Durban CBD | 3,654 | 3,201 | -453 | 12.4% |
| Store 06 — Umhlanga | 4,102 | 3,589 | -513 | 12.5% |
| **Average** | | | | **11.7%** |

### Key Finding
Average stock variance of 11.7% confirms the stakeholder-stated
12% discrepancy rate. This represents significant shrinkage and
data integrity risk across all stores.

### Recommendation
- Implement real-time stock deduction at point of sale
- Enable daily automated stock reconciliation reports
- Set up variance alerts above 2% threshold

---

## 4. Sales Reporting Analysis

### Current Reporting Timeline (Observed)

| Step | Owner | Time Taken |
|---|---|---|
| Store managers export CSV files | Store Managers | 2-4 hours |
| Files emailed to Head Office | Store Managers | 30 minutes |
| Wait for all 12 stores to submit | Operations | 24-48 hours |
| Manual consolidation into Excel | Operations Asst | 4-6 hours |
| Error checking and corrections | Operations Asst | 2-3 hours |
| Chart creation and formatting | Operations Asst | 2-3 hours |
| PowerPoint compilation | Operations Asst | 1-2 hours |
| Management review and revisions | Management | 4-8 hours |
| **Total** | | **40-74 hours** |

### Key Finding
Monthly reporting takes between 40 and 74 hours — equivalent to
nearly 2 full working weeks of effort across multiple staff members.
This validates the stakeholder claim of "3 days" and confirms
significant inefficiency.

### Recommendation
- Implement centralised real-time reporting dashboard
- Automate report generation with one-click export
- Target reporting time of under 5 minutes

---

## 5. System Downtime Analysis

### Legacy POS Downtime Log (Last 6 Months)

| Month | Incidents | Total Downtime | Est. Revenue Impact |
|---|---|---|---|
| January 2024 | 3 | 4.5 hours | R45,000 |
| February 2024 | 5 | 7.2 hours | R72,000 |
| March 2024 | 2 | 3.1 hours | R31,000 |
| April 2024 | 6 | 9.4 hours | R94,000 |
| May 2024 | 4 | 6.0 hours | R60,000 |
| June 2024 | 3 | 4.8 hours | R48,000 |
| **Total** | **23** | **35 hours** | **R350,000** |

### Key Finding
The legacy system caused 23 downtime incidents over 6 months,
resulting in an estimated R350,000 in lost revenue. Current
uptime is approximately 87% — well below the industry standard
of 99.9%.

### Recommendation
- Procure cloud-based RMS with guaranteed 99.9% SLA
- Implement offline mode capability for store-level continuity
- Establish incident response protocol

---

## 6. Requirements Validation Summary

| Stated Requirement | Data Evidence | Validated? |
|---|---|---|
| Stock discrepancy of ~12% | Measured average 11.7% | ✅ Yes |
| Reporting takes 3 days | Measured 40-74 hours | ✅ Yes |
| Customer duplicates ~34% | Measured 34.2% | ✅ Yes |
| System crashes frequently | 23 incidents in 6 months | ✅ Yes |
| R350,000 revenue lost to downtime | Calculated from logs | ✅ Yes |

All five key business problems stated by stakeholders were
validated through data analysis. The requirements documented
in the BRD are evidence-based and quantified.

---

*Data Validation Analysis v1.0 — Thrive Retail Group — Confidential*