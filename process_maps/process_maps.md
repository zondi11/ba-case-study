# Process Maps — Thrive Retail Group
**Prepared by:** Sithembele Zondi — Business Analyst  
**Version:** 1.0  
**Date:** June 2024  

---

## 1. As-Is Process — Current Stock Management

### Process: Stock Replenishment (Current State)
**Problem:** Manual, slow, error-prone — takes up to 5 days
```
START
  │
  ▼
Store Manager notices low stock
  │
  ▼
Manually counts stock on shelves
  │
  ▼
Records count in Excel spreadsheet
  │
  ▼
Emails spreadsheet to Head Office
  │
  ▼
Head Office receives email
  │
  ▼
Operations Manager reviews Excel
  │
  ▼
Manually compares to previous week
  │
  ▼
Types purchase order in Word document
  │
  ▼
Emails PO to supplier
  │
  ▼
Supplier confirms order (1-2 days)
  │
  ▼
Stock delivered to store (3-5 days)
  │
  ▼
Store Manager manually updates Excel
  │
  ▼
END
```

### Pain Points Identified
- Manual counting causes errors — average 12% discrepancy rate
- Email chain creates delays — no single source of truth
- No real-time visibility — Head Office unaware of stockouts
- Process takes 5 days from detection to replenishment
- Excel files get overwritten — no audit trail

---

## 2. As-Is Process — End of Month Reporting (Current State)

### Process: Monthly Sales Report
**Problem:** Takes 3 days, involves 14 manual steps

```
START
  │
  ▼
Each store exports POS data to CSV
  │
  ▼
Store Manager emails CSV to Head Office
  │
  ▼ (wait for all 12 stores — 1-2 days)
  │
  ▼
Operations Assistant collects all 12 files
  │
  ▼
Manually copies data into Master Excel
  │
  ▼
Checks for duplicates and errors manually
  │
  ▼
Calculates totals using Excel formulas
  │
  ▼
Creates charts manually in Excel
  │
  ▼
Copies charts into PowerPoint
  │
  ▼
Sends report to Management (Day 3)
  │
  ▼
Management reviews — often requests changes
  │
  ▼
Process repeated for corrections
  │
  ▼
END
```

### Pain Points Identified
- 3 days to produce report — decisions delayed
- Human errors in copy-paste — data integrity risk
- No drill-down capability — management cannot explore data
- Report is always historical — no real-time view
- Version control issues — multiple Excel versions circulating

---

## 3. To-Be Process — Future Stock Management

### Process: Stock Replenishment (Future State)
**Improvement:** Automated, real-time — same day replenishment
```
START
  │
  ▼
Sale processed at POS
  │
  ▼
System automatically deducts stock
  │
  ▼
System checks stock against reorder threshold
  │
  ▼
[Stock below threshold?]
  ├── NO → Continue normal operations
  └── YES ↓
      │
      ▼
  System generates automatic reorder alert
      │
      ▼
  Alert sent to Operations Manager dashboard
      │
      ▼
  Operations Manager approves PO (1 click)
      │
      ▼
  System sends PO directly to supplier
      │
      ▼
  Supplier confirms via system integration
      │
      ▼
  Stock delivered and scanned into system
      │
      ▼
  System updates stock levels automatically
      │
      ▼
      END
```
### Improvements Achieved
- Stock discrepancy reduced from 12% to below 2%
- Replenishment cycle reduced from 5 days to same day
- Full audit trail maintained automatically
- Real-time visibility across all 12 stores
- Zero manual data entry required

---

## 4. To-Be Process — End of Month Reporting (Future State)

### Process: Monthly Sales Report
**Improvement:** Real-time dashboard — report available instantly
```
START
  │
  ▼
Sales processed at POS (all stores)
  │
  ▼
Data flows automatically to central database
  │
  ▼
Dashboard updates in real time
  │
  ▼
Management accesses dashboard anytime
  │
  ▼
[Need monthly report?]
  │
  ▼
Click "Generate Report" in system
  │
  ▼
System compiles data automatically
  │
  ▼
Report generated in under 5 minutes
  │
  ▼
Export to PDF or Excel (one click)
  │
  ▼
Share via email directly from system
  │
  ▼
END
```
### Improvements Achieved
- Reporting time reduced from 3 days to under 5 minutes
- Real-time dashboard always available
- No manual data consolidation required
- Drill-down by store, region, product, and time period
- Single source of truth — no version control issues

---

## 5. Process Improvement Summary

| Process | As-Is Time | To-Be Time | Improvement |
|---|---|---|---|
| Stock replenishment | 5 days | Same day | 100% faster |
| Monthly reporting | 3 days | 5 minutes | 99% faster |
| Customer record lookup | 10 minutes | 30 seconds | 97% faster |
| Stock discrepancy rate | 12% | Below 2% | 83% reduction |
| System uptime | 87% | 99.9% | 15% improvement |

---

*Process Maps v1.0 — Thrive Retail Group — Confidential*