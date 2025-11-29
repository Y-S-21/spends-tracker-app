# Sprint Plan — Spends Tracker App (8–Weekend Plan)
Each sprint assumes 2–3 hours available per weekend, split between:
- Backend (You)
- Frontend (Your React friend)

All tasks are adjusted to fit inside **1–2 hour chunks**.

---

# 🟩 Sprint 1 — Project Setup
**Goal:** Get repo + frontend + desktop shell running.

### Backend (1 hour)
- Initialize repo with branches and folder structure  
- Add `.gitignore`, LICENSE, templates  
- Setup Tauri shell (desktop app boots)

### Frontend (1–2 hours)
- Create Vite + React + TS app  
- Add Tailwind & global styles  
- Create placeholder Home page  

**Success Criteria**
- Web app loads  
- Tauri desktop window opens  
- Clean folder structure in place  

---

# 🟩 Sprint 2 — Alias Accounts (Provider + Last4)
**Goal:** Enable creation of account aliases (HDFC CC xx1234).

### Backend (1–1.5 hours)
- Create `accounts` table  
- Implement AccountRepository (CRUD)

### Frontend (1.5–2 hours)
- Accounts List UI (static)  
- Add Account Modal (alias, provider, type, masked_last4)

**Success Criteria**
- User can add an alias account  
- Saved into DB successfully  

---

# 🟩 Sprint 3 — Categories
**Goal:** Add basic category management.

### Backend (1 hour)
- Create `categories` table  
- CategoryRepository

### Frontend (1–1.5 hours)
- Category List page  
- Add Category Modal (UI)

**Success Criteria**
- User can add/edit categories  
- Displays in list  

---

# 🟩 Sprint 4 — Transactions
**Goal:** Core manual transaction entry.

### Backend (1–1.5 hours)
- Create `transactions` table  
- TransactionRepository

### Frontend (1.5–2 hours)
- Add Transaction Modal (amount, account, category)  
- Transaction List (static → connected to DB)

**Success Criteria**
- Add → Save → Appears in list  
- Basic spending flow complete  

---

# 🟩 Sprint 5 — Import / Auto-Detection (Phase 1)
**Goal:** CSV upload → provider & masked_last4 detection.

### Backend (1–1.5 hours)
- Parse CSV via SheetJS  
- Extract provider + masked_last4  
- Match with alias accounts

### Frontend (1.5 hours)
- Import File UI  
- Column Mapping UI

**Success Criteria**
- CSV import → Preview → Correct alias mapping  
- Foundation for full auto-detection  

---

# 🟩 Sprint 6 — Friends & Splits
**Goal:** Basic shared expense tracking.

### Backend (1 hour)
- Create `friends` + `splits` tables  
- Split calculation logic

### Frontend (1.5–2 hours)
- Friends List  
- Split Builder UI (equal split)

**Success Criteria**
- Add friend  
- Add transaction with split  
- Ledger basics functional  

---

# 🟩 Sprint 7 — Loans & EMIs
**Goal:** Basic loan + EMI schedule management.

### Backend (1–1.5 hours)
- Loans + EMIs tables  
- Mark EMI paid → auto-create transaction

### Frontend (1.5–2 hours)
- EMI Import UI  
- Loan Detail Page (EMI list)

**Success Criteria**
- Add a loan  
- Show EMI schedule  
- Mark EMI paid → transaction created  

---

# 🟩 Sprint 8 — Dashboard + Forecasting + Export
**Goal:** Final MVP polish.

### Backend (1–2 hours)
- Dashboard summary calculation  
- Forecast engine (salary + trends)  
- Excel/PDF export

### Frontend (1.5–2 hours)
- Dashboard Cards  
- Trend Chart  
- Forecast Page  
- Export Modal

**Success Criteria**
- Monthly dashboard accurate  
- Forecast shows predicted spend  
- Export PDF/Excel functional  

---

# 🎉 MVP COMPLETE
By the end of Sprint 8, you will have:

- Multi-platform Offline Spending App  
- Alias Accounts (provider + masked last4)  
- Categories  
- Transactions  
- CSV Import & Auto-Detection  
- Friends & Splits  
- Loans & EMIs  
- Dashboard + Forecast  
- Export (Excel/PDF)  

This is a complete 1.0 version.  
