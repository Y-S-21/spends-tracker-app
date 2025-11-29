# WID-lite — 1–2 Hour Tasks Version
This version breaks every feature into very small tasks suitable for 1–2 hr weekend sessions.

---

# EPIC-00: Project Setup (Lite)

### WIDL-001 (30 min)
Initialize repo (main/dev branches, default files)

### WIDL-002 (30 min)
Add README skeleton (title + tech stack)

### WIDL-003 (30 min)
Add .gitignore + LICENSE + PR templates

### WIDL-004 (60–90 min)
Create Vite + React + TS setup

### WIDL-005 (60–90 min)
Add Tailwind + configure global styles

### WIDL-006 (30–60 min)
Setup basic folder structure:
`src/app`, `src/features`, `src/components`, `src/lib`

### WIDL-007 (60–90 min)
Setup Tauri shell (desktop environment)

---

# EPIC-01: Alias Accounts (Lite)

### WIDL-100 (45–60 min)
Create `accounts` DB table (alias, provider, type, masked_last4)

### WIDL-101 (45–60 min)
AccountRepository: CRUD functions

### WIDL-102 (45–60 min)
AccountService: validation (unique alias, last4 check)

### WIDL-103 (60–90 min)
Accounts List UI (static mock)

### WIDL-104 (60–90 min)
Add Account Modal UI (fields only)

### WIDL-105 (60–90 min)
Add validation + form state (Zustand or React Hook Form)

### WIDL-106 (45–60 min)
Integrate Add Account API → save into DB

### WIDL-107 (45–60 min)
Account Detail Page (empty shell)

### WIDL-108 (60–90 min)
Transactions-in-that-account view (reuse txn list later)

---

# EPIC-02: Categories (Lite)

### WIDL-200 (30–45 min)
Create `categories` DB table

### WIDL-201 (45–60 min)
CategoryRepository CRUD

### WIDL-202 (60–90 min)
Category List UI (basic list)

### WIDL-203 (60–90 min)
Add Category Modal (UI)

### WIDL-204 (30–45 min)
Add color picker & icon picker

### WIDL-205 (45–60 min)
Integrate CategoryService

---

# EPIC-03: Transactions (Lite)

### WIDL-300 (45–60 min)
Create `transactions` DB table

### WIDL-301 (30 min)
Create `attachments` table

### WIDL-302 (45–60 min)
TransactionRepository

### WIDL-303 (60–90 min)
Add Transaction Modal: base fields

### WIDL-304 (60–90 min)
Transaction Modal: category + account dropdowns

### WIDL-305 (45–60 min)
Attachment upload (local)

### WIDL-306 (60–90 min)
Transaction List Page UI (static)

### WIDL-307 (60–90 min)
Integrate Transaction List with DB

### WIDL-308 (45–60 min)
Transfer transaction: backend logic

---

# EPIC-04: Auto-Detection & Import (Lite)

### WIDL-400 (60–90 min)
Import File UI (drag & drop area)

### WIDL-401 (60–90 min)
Backend: Parse CSV using SheetJS

### WIDL-402 (60–90 min)
Column-mapping UI (dropdowns)

### WIDL-403 (45–60 min)
Detect provider + masked_last4

### WIDL-404 (60–90 min)
Match masked_last4 with alias accounts

### WIDL-405 (60–90 min)
Auto-categorization (keyword rules)

### WIDL-406 (45–60 min)
Needs Review list (simple table)

### WIDL-407 (45–60 min)
Import Summary UI

---

# EPIC-05: Friends & Splits (Lite)

### WIDL-500 (30–45 min)
Create `friends` DB table

### WIDL-501 (30–45 min)
Create `splits` DB table

### WIDL-502 (45–60 min)
FriendRepository

### WIDL-503 (60–90 min)
Friends List UI

### WIDL-504 (60–90 min)
Friend Detail UI (ledger placeholder)

### WIDL-505 (60–90 min)
Split Widget UI (equal split only)

### WIDL-506 (60–90 min)
Split Widget: custom % & custom amount

### WIDL-507 (45–60 min)
Settlement transaction logic

---

# EPIC-06: Loans & EMIs (Lite)

### WIDL-600 (45–60 min)
Loans table

### WIDL-601 (45–60 min)
EMIs table

### WIDL-602 (45–60 min)
LoanRepository + EMIRepository

### WIDL-603 (60–90 min)
EMI Import UI (upload + preview)

### WIDL-604 (60–90 min)
Backend: EMI CSV parsing

### WIDL-605 (60–90 min)
Loan Detail Page (EMI list)

### WIDL-606 (45–60 min)
Mark EMI as paid → create transaction

---

# EPIC-07: Dashboard (Lite)

### WIDL-700 (45–60 min)
Dashboard Card UI (total spent)

### WIDL-701 (60–90 min)
Category Pie Chart UI

### WIDL-702 (60–90 min)
Monthly Trend Line Chart

### WIDL-703 (45–60 min)
Backend: Dashboard summary calculation

---

# EPIC-08: Forecasting (Lite)

### WIDL-800 (45–60 min)
Salary Input Component

### WIDL-801 (60–90 min)
Backend: Forecast engine (basic)

### WIDL-802 (60–90 min)
Forecast Page UI

### WIDL-803 (60–90 min)
What-if slider simulator

---

# EPIC-09: Export & Backup (Lite)

### WIDL-900 (45–60 min)
Excel Export (backend)

### WIDL-901 (45–60 min)
PDF Export

### WIDL-902 (60–90 min)
DB backup (copy SQLite file)

### WIDL-903 (45–60 min)
Export Modal

---

# EPIC-10: Notifications (Lite)

### WIDL-1000 (30–45 min)
Notification service (local queue)

### WIDL-1001 (45–60 min)
Tauri notifications adapter

### WIDL-1002 (45–60 min)
Notifications List UI

---

# EPIC-11: Platform Support (Lite)

### WIDL-1100 (30–45 min)
Add PWA manifest

### WIDL-1101 (45–60 min)
Service worker setup

### WIDL-1102 (45–60 min)
Tauri build profiles

---

# EPIC-12: Architecture & Infra (Lite)

### WIDL-1200 (45–60 min)
Setup SQLite with WAL mode

### WIDL-1201 (60–90 min)
Kysely repository pattern

### WIDL-1202 (45–60 min)
Zustand global stores base

### WIDL-1203 (30 min)
Architecture documentation  
