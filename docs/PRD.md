# Product Requirements Document (PRD) — Spends Tracker App (v1.0)

## 1. Product Overview
**Name:** Spends Tracker App  
**Summary:**  
An offline-first, privacy-forward spending tracker supporting Desktop (Tauri), Web (PWA), and Mobile (PWA/RN later). Features include alias-based account management (no sensitive banking info), automated transaction detection, friend-wise splits, loans & EMI management, forecasting, dashboards, and exports.  
Data is stored locally in SQLite.

---

## 2. Objectives
- Build a secure, private financial tracker without storing sensitive bank details.
- Reduce manual entry using SMS/CSV-based transaction detection.
- Provide a clean, premium UI for modern financial clarity.
- Support friend splits & settlements seamlessly.
- Deliver powerful monthly summaries and next-month forecasts.

---

## 3. Target Users
- Users with multiple bank accounts/credit cards who value privacy.
- Users who prefer offline-first apps with local data storage.
- Users who manage shared expenses frequently.
- Users tracking EMIs and monthly commitments.

---

## 4. Success Metrics
- 80%+ auto-category accuracy
- 100 beta users after release
- <300ms dashboard render time
- Crash-free sessions > 99.5%
- 20%+ monthly active retention

---

## 5. Core Features (MVP v1.0)

### 5.1 Alias Accounts (No sensitive data stored)
Instead of real account/card numbers, users create **alias accounts**, e.g.:

- “HDFC Credit Card xx1234”
- “ICICI Salary xx9182”
- “SBI Savings xx2288”

**Fields:**
- alias name  
- provider (HDFC/SBI/ICICI/etc.)  
- type (bank/credit card/cash/wallet)  
- masked_last4  
- metadata  

**Benefits:**
- Safe, privacy-first  
- Perfect for SMS/CSV auto-detection  
- Supports multiple cards from same bank  

---

### 5.2 Auto-Detection & Categorization
- Import CSV/XLSX bank statements  
- SMS/Notification parsing (Android & later RN shell)
- Extract: provider + last4 + amount + merchant  
- Auto-map imported transactions to the correct alias account  
- Confidence-based auto-categorization  
- Notifications: “Transaction added → tap to edit”

---

### 5.3 Categories
- Nested category system  
- Custom icons/colors  
- Default category pack  
- Rule-based auto suggestions

---

### 5.4 Transactions
- Add/Edit/Delete  
- Expense, Income, Transfer  
- Attach receipts  
- Split among friends  
- Category assignment  
- Reconciliation flag  

---

### 5.5 Friends & Splits
- Manage friends list  
- Equal/unequal split  
- Ledger: who owes whom  
- Settlement flow  

---

### 5.6 Loans & EMIs
- Track loans in/out  
- Create EMI schedule  
- Import EMI table  
- Mark EMI as paid → auto-create transaction  

---

### 5.7 Dashboards
- Monthly spending summary  
- Category breakdown  
- Trend chart  
- Upcoming EMIs  
- Friend balances  

---

### 5.8 Forecasting
Predict next month spending using:

- Last 3 months of spending  
- Trend analysis  
- Fixed payments (EMIs)  
- User salary  

---

### 5.9 Export & Backup
- Excel export (multi-sheet)  
- PDF export  
- DB backup (.db file)  
- Restore DB  

---

### 5.10 Offline-first
Entire app works offline using SQLite (WAL mode).

---

## 6. Future Features (Post-MVP)
- Machine Learning category prediction  
- Recurring expenses automation  
- Cloud sync with encryption  
- Android SMS-based live detection  
- UPI-based settlement flow  
- Multi-user shared accounts  

---

## 7. Non-functional Requirements
- Offline-first  
- Zero sensitive banking data stored  
- PWA + Tauri multi-platform  
- Accessibility for major flows  
- Responsive UI  
- <300ms summary queries  

---

## 8. User Flows (Updated for Alias Accounts)

### Add Account (Alias)
1. User clicks “Add Account”  
2. Inputs:  
   - Alias name: “HDFC CC xx1234”  
   - Provider: “HDFC”  
   - Type: “Credit Card”  
   - Masked last4: “1234”  
3. Account saved  

---

### Auto-detected transaction flow
1. App parses SMS/CSV → extracts provider + last4  
2. Matches alias account  
3. Auto-categorizes  
4. Logs transaction  
5. Notification → tap → user edits if needed  

---

### Import EMI
1. User uploads EMI sheet  
2. Column mapping  
3. Preview  
4. Import schedule → auto-generate EMIs  

---

## 9. Constraints & Risks
- Varying SMS and CSV formats  
- No live banking APIs → depends on user imports  
- Time budget (weekend-only development)  
- Android-only SMS detection later  

---

## 10. Acceptance Criteria
- Alias account system fully functional  
- Auto-detection maps to alias correctly  
- Import + category assignment works  
- Splits + ledger functional  
- Loans/EMIs functional  
- Dashboard + forecast functional  
- Exports functional  
- App runs on Desktop (Tauri) and Web/Mobile (PWA)

---

## 11. References
- SQLite (local)  
- Tauri shell  
- PWA support  
- React + TS + Tailwind + Zustand
