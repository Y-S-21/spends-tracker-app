# Work Item Document (WID)
This document contains all engineering tasks required to build Spends Tracker App v1.0.  
Structured into:
- Epics  
- Work Items  
- Assignee: Frontend / Backend / Both  
- Estimation  
- Acceptance Criteria  

---

# Epic List
1. EPIC-00: Project Setup  
2. EPIC-01: Accounts (Alias System)  
3. EPIC-02: Categories  
4. EPIC-03: Transactions  
5. EPIC-04: Auto-Detection & Import  
6. EPIC-05: Friends & Splits  
7. EPIC-06: Loans & EMIs  
8. EPIC-07: Dashboard  
9. EPIC-08: Forecasting  
10. EPIC-09: Export & Backup  
11. EPIC-10: Notifications  
12. EPIC-11: PWA & Multi-Platform Support  
13. EPIC-12: DB, Architecture & Infrastructure  

---

# 🧱 EPIC-00: Project Setup

---

## WID-001 — Repository Initialization  
**Assignee:** Backend  
**Estimate:** XS  
**AC:** Git repo initialized, main/dev branches created, guidelines added.

## WID-002 — Add README.md  
**Assignee:** Both  
**Estimate:** XS  
**AC:** README with vision, setup, stack, and roadmap.

## WID-003 — Add .gitignore, LICENSE, templates  
**Assignee:** Backend  
**Estimate:** XS  
**AC:** Issue templates, PR templates added.

## WID-004 — Setup Vite + React + TS  
**Assignee:** Frontend  
**Estimate:** S  
**AC:** `pnpm create vite`, Tailwind setup, dev server runs.

## WID-005 — Setup Tauri shell  
**Assignee:** Backend  
**Estimate:** M  
**AC:** Desktop app runs via `pnpm tauri dev`.

## WID-006 — Project Structure Setup  
**Assignee:** Frontend  
**Estimate:** XS  
**AC:** `src/app`, `src/features`, `src/lib`, `src/components` scaffolded.

---

# 🧱 EPIC-01: Accounts (Alias System)

---

## WID-100 — Create Accounts DB Table  
**Assignee:** Backend  
**Estimate:** S  
**Fields:** alias, provider, type, masked_last4, metadata.  
**AC:** Migration created + tested.

## WID-101 — Create AccountRepository  
**Assignee:** Backend  
**Estimate:** S  
**AC:** CRUD functions using Kysely.

## WID-102 — Create Account Service Logic  
**Assignee:** Backend  
**Estimate:** S  
**AC:** Business rules: unique alias, validation.

## WID-103 — Create Accounts Page UI  
**Assignee:** Frontend  
**Estimate:** M  
**AC:** List view with cards.

## WID-104 — Add Account Modal  
**Assignee:** Frontend  
**Estimate:** M  
**Fields:** Alias, provider, type, masked_last4.  
**AC:** Validation included.

## WID-105 — Edit/Delete Alias Account  
**Assignee:** Frontend  
**Estimate:** S  
**AC:** Confirm delete, update UI.

## WID-106 — Account Detail Page (Transactions Feed)  
**Assignee:** Frontend  
**Estimate:** M  

---

# 🧱 EPIC-02: Categories

---

## WID-200 — Create Categories DB table  
**Assignee:** Backend  
**Estimate:** S  

## WID-201 — CategoryRepository  
**Assignee:** Backend  
**Estimate:** S  

## WID-202 — CategoryService rules  
**Assignee:** Backend  
**Estimate:** S  

## WID-203 — Category List UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-204 — Add/Edit Category Modal  
**Assignee:** Frontend  
**Estimate:** M  

## WID-205 — Category Color/Icon Picker  
**Assignee:** Frontend  
**Estimate:** S  

---

# 🧱 EPIC-03: Transactions

---

## WID-300 — Transactions DB Table  
**Assignee:** Backend  
**Estimate:** M  
**Fields:** amount, date, type, account_id, category_id, description, metadata.

## WID-301 — Attachment Table  
**Assignee:** Backend  
**Estimate:** S  

## WID-302 — Create TransactionRepository  
**Assignee:** Backend  
**Estimate:** M  

## WID-303 — Add Transaction Modal (UI)  
**Assignee:** Frontend  
**Estimate:** L  
**Fields:** amount, type, account, category, splits, attachments.

## WID-304 — Transaction List Page  
**Assignee:** Frontend  
**Estimate:** M  

## WID-305 — Transaction Detail Modal  
**Assignee:** Frontend  
**Estimate:** M  

## WID-306 — Transfer Transaction Behavior  
**Assignee:** Backend  
**Estimate:** M  

---

# 🧱 EPIC-04: Auto-Detection & Import

---

## WID-400 — File Import UI (CSV/XLSX)  
**Assignee:** Frontend  
**Estimate:** M  

## WID-401 — File Parsing (SheetJS)  
**Assignee:** Backend  
**Estimate:** M  

## WID-402 — Column Mapping UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-403 — Auto-Detect Provider + Masked Last4  
**Assignee:** Backend  
**Estimate:** M  

## WID-404 — Map Parsed Data to Alias Accounts  
**Assignee:** Backend  
**Estimate:** S  

## WID-405 — Auto-Categorization Engine  
**Assignee:** Backend  
**Estimate:** L  

## WID-406 — “Needs Review” UI Tab  
**Assignee:** Frontend  
**Estimate:** S  

## WID-407 — Import Summary Page  
**Assignee:** Frontend  
**Estimate:** S  

---

# 🧱 EPIC-05: Friends & Splits

---

## WID-500 — Friends DB table  
**Assignee:** Backend  
**Estimate:** S  

## WID-501 — Splits DB table  
**Assignee:** Backend  
**Estimate:** S  

## WID-502 — FriendRepository, SplitRepository  
**Assignee:** Backend  
**Estimate:** M  

## WID-503 — Friends List UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-504 — Friend Detail + Ledger UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-505 — Split Builder Widget  
**Assignee:** Frontend  
**Estimate:** L  

## WID-506 — Settlement Flow  
**Assignee:** Backend  
**Estimate:** S  

---

# 🧱 EPIC-06: Loans & EMIs

---

## WID-600 — Loans DB table  
**Assignee:** Backend  
**Estimate:** M  

## WID-601 — EMIs DB table  
**Assignee:** Backend  
**Estimate:** M  

## WID-602 — Loan + EMI Repositories  
**Assignee:** Backend  
**Estimate:** M  

## WID-603 — EMI Import UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-604 — EMI Mapping Processor  
**Assignee:** Backend  
**Estimate:** M  

## WID-605 — Loan Detail Page (EMI Table)  
**Assignee:** Frontend  
**Estimate:** M  

## WID-606 — EMI Payment → Auto-Transaction  
**Assignee:** Backend  
**Estimate:** M  

---

# 🧱 EPIC-07: Dashboard

---

## WID-700 — Dashboard Summary Card UI  
**Assignee:** Frontend  
**Estimate:** S  

## WID-701 — Category Breakdown (Pie Chart)  
**Assignee:** Frontend  
**Estimate:** M  

## WID-702 — Monthly Trend Chart  
**Assignee:** Frontend  
**Estimate:** M  

## WID-703 — Dashboard Data Aggregation  
**Assignee:** Backend  
**Estimate:** M  

---

# 🧱 EPIC-08: Forecasting

---

## WID-800 — Salary Input UI  
**Assignee:** Frontend  
**Estimate:** S  

## WID-801 — Forecast Calculation Engine  
**Assignee:** Backend  
**Estimate:** M  

## WID-802 — Forecast Page UI  
**Assignee:** Frontend  
**Estimate:** M  

## WID-803 — What-if Simulator  
**Assignee:** Frontend  
**Estimate:** M  

---

# 🧱 EPIC-09: Export & Backup

---

## WID-900 — Excel Export (SheetJS)  
**Assignee:** Backend  
**Estimate:** M  

## WID-901 — PDF Export (HTML → PDF)  
**Assignee:** Backend  
**Estimate:** M  

## WID-902 — DB Backup/Restore  
**Assignee:** Backend  
**Estimate:** M  

## WID-903 — Export UI  
**Assignee:** Frontend  
**Estimate:** S  

---

# 🧱 EPIC-10: Notifications

---

## WID-1000 — Notification Service  
**Assignee:** Backend  
**Estimate:** S  

## WID-1001 — System Notification Integration (Tauri)  
**Assignee:** Backend  
**Estimate:** M  

## WID-1002 — Notification List UI  
**Assignee:** Frontend  
**Estimate:** S  

---

# 🧱 EPIC-11: PWA & Multi-Platform

---

## WID-1100 — Add PWA Manifest  
**Assignee:** Frontend  
**Estimate:** S  

## WID-1101 — Service Worker  
**Assignee:** Frontend  
**Estimate:** M  

## WID-1102 — Tauri Build Config  
**Assignee:** Backend  
**Estimate:** M  

---

# 🧱 EPIC-12: DB & Architecture Foundation

---

## WID-1200 — SQLite Setup with WAL  
**Assignee:** Backend  
**Estimate:** S  

## WID-1201 — Kysely + Repositories Framework  
**Assignee:** Backend  
**Estimate:** M  

## WID-1202 — Zustand Architecture Setup  
**Assignee:** Frontend  
**Estimate:** S  

## WID-1203 — Folder Naming Convention Doc  
**Assignee:** Both  
**Estimate:** XS  

---

# 📅 WEEKEND SPRINT PLAN (2–3 hr sessions)

**Sprint 1 (Week 1)**
- WID-004: React Scaffold  
- WID-1203: Structure Doc  
- WID-001 to WID-003  

**Sprint 2**
- WID-005 (Tauri)  
- WID-100 (Accounts DB)  
- WID-103 (Accounts UI)

**Sprint 3**
- WID-200 (Categories DB)  
- WID-203 (Category List UI)

**Sprint 4**
- WID-300 + WID-303 (Transactions)

**Sprint 5**
- WID-400 to WID-404 (Import)

**Sprint 6**
- WID-500 to WID-505 (Friends)

**Sprint 7**
- WID-600 to WID-606 (Loans/EMI)

**Sprint 8**
- WID-700 to 803 (Dashboard + Forecast)

**Sprint 9**
- WID-900 to 903 (Exports)

**Sprint 10**
- Final polish, bug fixes

---

# END OF WID
