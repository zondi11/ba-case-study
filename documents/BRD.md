# Business Requirements Document (BRD)

**Project:** Retail Management System Upgrade  
**Company:** Thrive Retail Group  
**Prepared by:** Sithembele Zondi — Business Analyst  
**Version:** 1.0  
**Date:** June 2024  
**Status:** Draft  

---

## 1. Executive Summary

Thrive Retail Group is a mid-sized South African retail chain operating
12 stores across Gauteng and KwaZulu-Natal. The organisation currently
relies on a legacy point-of-sale system implemented in 2010 and a
combination of Microsoft Excel spreadsheets for inventory tracking,
customer records, and sales reporting.

This approach has resulted in significant operational inefficiencies —
stock discrepancies, delayed reporting, duplicate customer records, and
an inability to generate real-time business insights. Leadership has
approved a project to evaluate and implement a modern, integrated
Retail Management System (RMS) to replace the current environment.

This Business Requirements Document captures the business objectives,
stakeholder needs, functional and non-functional requirements, and
constraints that will guide the selection and implementation of the
new system.

---

## 2. Business Objectives

| # | Objective |
|---|---|
| BO-01 | Eliminate manual stock tracking and reduce inventory discrepancies by 90% |
| BO-02 | Enable real-time sales reporting across all 12 store locations |
| BO-03 | Centralise customer data into a single, deduplicated database |
| BO-04 | Reduce end-of-month reporting time from 3 days to 4 hours |
| BO-05 | Improve stock replenishment cycle from 5 days to same-day |
| BO-06 | Support data-driven decision-making at executive level |

---

## 3. Project Scope

### In Scope
- Point-of-sale (POS) system replacement across all 12 stores
- Inventory management module
- Customer relationship management (CRM) module
- Sales reporting and analytics dashboard
- Staff management and access control
- Integration with existing accounting system (Sage)

### Out of Scope
- E-commerce platform development
- Warehouse management beyond store level
- HR and payroll systems
- Mobile application development

---

## 4. Stakeholder Register

| Stakeholder | Role | Interest | Influence | Engagement |
|---|---|---|---|---|
| CEO | Executive Sponsor | High | High | Inform monthly |
| CFO | Financial Approver | Medium | High | Inform monthly |
| Operations Manager | Process Owner | High | High | Consult weekly |
| Store Managers (x12) | End Users | High | Medium | Consult weekly |
| IT Manager | Technical Lead | High | High | Collaborate daily |
| Cashiers | End Users | High | Low | Inform |
| Customers | Indirect | Low | Low | Monitor |
| Vendor/Supplier | External | Medium | Low | Inform |

---

## 5. Current State Problems (As-Is Pain Points)

| # | Problem | Impact | Frequency |
|---|---|---|---|
| P-01 | Stock counts done manually — errors common | Lost sales, overstock | Daily |
| P-02 | Sales data captured in Excel per store — not consolidated | Delayed decisions | Weekly |
| P-03 | Customer records duplicated across stores | Poor customer experience | Ongoing |
| P-04 | No real-time visibility into stock levels | Stockouts undetected | Daily |
| P-05 | End-of-month reporting takes 3 days manually | Management delays | Monthly |
| P-06 | Legacy POS crashes frequently | Operational downtime | Weekly |
| P-07 | No integration between POS and accounting | Double data entry | Daily |

---

## 6. Functional Requirements

### 6.1 Point of Sale
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | System must process sales transactions in under 3 seconds | Must Have |
| FR-02 | System must support multiple payment methods (cash, card, voucher) | Must Have |
| FR-03 | System must print and email receipts | Must Have |
| FR-04 | System must apply discounts and promotions automatically | Should Have |
| FR-05 | System must support barcode scanning | Must Have |

### 6.2 Inventory Management
| ID | Requirement | Priority |
|---|---|---|
| FR-06 | System must update stock levels in real time after each sale | Must Have |
| FR-07 | System must trigger reorder alerts when stock falls below threshold | Must Have |
| FR-08 | System must support stock transfers between stores | Should Have |
| FR-09 | System must generate stock variance reports | Must Have |
| FR-10 | System must support bulk stock imports via CSV | Could Have |

### 6.3 Customer Management
| ID | Requirement | Priority |
|---|---|---|
| FR-11 | System must maintain a centralised customer database | Must Have |
| FR-12 | System must prevent duplicate customer records | Must Have |
| FR-13 | System must track customer purchase history | Should Have |
| FR-14 | System must support a loyalty points programme | Could Have |
| FR-15 | System must allow customer segmentation for marketing | Won't Have |

### 6.4 Reporting & Analytics
| ID | Requirement | Priority |
|---|---|---|
| FR-16 | System must generate daily, weekly, and monthly sales reports | Must Have |
| FR-17 | System must provide a real-time executive dashboard | Must Have |
| FR-18 | System must support export to Excel and PDF | Should Have |
| FR-19 | System must track KPIs against targets | Should Have |
| FR-20 | System must support drill-down by store, region, and product | Could Have |

---

## 7. Non-Functional Requirements

| ID | Requirement | Category |
|---|---|---|
| NFR-01 | System must have 99.9% uptime during trading hours | Availability |
| NFR-02 | System must process transactions in under 3 seconds | Performance |
| NFR-03 | System must comply with POPIA for customer data | Security |
| NFR-04 | System must support up to 500 concurrent users | Scalability |
| NFR-05 | System must encrypt all customer and financial data | Security |
| NFR-06 | System must be accessible via web and desktop | Usability |
| NFR-07 | System must provide role-based access control | Security |
| NFR-08 | New users must be trained within 4 hours | Usability |

---

## 8. MoSCoW Prioritisation Summary

### Must Have (launch blockers)
- Real-time POS with barcode scanning
- Live inventory tracking and reorder alerts
- Centralised customer database
- Daily/weekly/monthly sales reports
- Sage accounting integration

### Should Have (important but not launch blockers)
- Loyalty programme
- Stock transfers between stores
- Executive dashboard drill-down
- Email receipts

### Could Have (nice to have)
- Bulk CSV stock imports
- Customer segmentation
- Mobile app access

### Won't Have (out of scope for this phase)
- E-commerce integration
- Marketing automation
- HR/payroll integration

---

## 9. Assumptions & Constraints

### Assumptions
- All 12 stores have reliable internet connectivity
- Sage accounting system will remain in use
- Store managers will champion adoption among their teams
- Vendor will provide training and go-live support

### Constraints
- Budget cap of R2.5 million for implementation
- Go-live deadline of Q1 2025
- Must comply with POPIA regulations
- Cannot disrupt trading operations during implementation

---

## 10. Success Criteria

| Metric | Current | Target |
|---|---|---|
| Stock discrepancy rate | 12% | Below 2% |
| Reporting time | 3 days | 4 hours |
| System uptime | 87% | 99.9% |
| Customer duplicate records | 34% | Below 1% |
| Stock replenishment cycle | 5 days | Same day |

---

## 11. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Business Analyst | Sithembele Zondi | | June 2024 |
| Operations Manager | | | |
| IT Manager | | | |
| Executive Sponsor | | | |

---

*Document Version 1.0 — Thrive Retail Group — Confidential*