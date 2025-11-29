# Feature Specification Document (FSD) — Spends Tracker App (v1.0)

This document defines feature behavior, rules, inputs, outputs, and edge cases.

---

# 0. Structure
Each module includes:
- Description  
- Functional Requirements  
- Inputs / Outputs  
- Rules & Behaviors  
- Edge Cases  
- UI Components  
- Data Schema Requirements  

---

# 1. Accounts Module (Updated to Alias Accounts)

## 1.1 Description
Accounts are *aliases*, not real bank/card numbers.  
Purpose: maintain privacy, support detection via provider + masked last4.

## 1.2 Functional Requirements
- Create/Edit/Delete alias accounts
- Fields:
  - alias (string): “HDFC CC xx1234”
  - provider (string): “HDFC”
  - type: enum (“bank”, “credit_card”, “wallet”, “cash”)
  - masked_last4: string (e.g., “1234”)
  - metadata (JSON)
- View all accounts and balances
- Account details show transactions

## 1.3 Inputs
- alias  
- provider  
- type  
- masked_last4  

## 1.4 Outputs
Account object with metadata.

## 1.5 Rules
- alias must be unique  
- masked_last4 must be 4 digits  
- provider must be known or user-typed  
- Cannot delete account with transactions → soft delete  

## 1.6 Edge Cases
- User enters wrong last4 → detection mismatch  
- Multiple accounts from same provider  
- Duplicate alias names → prevented  

## 1.7 UI Components
- Add/Edit Account Modal  
- Accounts List  
- Account Detail Page  

## 1.8 Data Schema
Table: `accounts`
```
id PK
alias TEXT
provider TEXT
type TEXT
masked_last4 TEXT
metadata JSON
created_at
updated_at
```

---

# 2. Categories Module (No Change)
(kept identical)

---

# 3. Transactions Module (No Change to structure)

---

# 4. Auto-Detection & Categorization Module (UPDATED)

## 4.1 Description
Detects transactions from SMS/CSV based on:

- provider  
- masked last4  
- merchant  
- amount  
- date  

## 4.2 Functional Requirements
- Parse SMS:
  - Detect: provider (“HDFC”), account/card (“XX1234”), amount, merchant
- Extract masked_last4  
- Map to alias account  
- If match NOT found:
  - Suggest alias creation:  
    “Create alias: HDFC CC xx1234”
- Auto-categorization using merchant rules
- Import CSV/XLSX with masked fields
- Save mapping templates

## 4.3 Inputs
- File or SMS object  
- Mapping template  

## 4.4 Outputs
- Detected transactions  
- Detected account mapping  
- Import summary  

## 4.5 Rules
- Match rule:  
  ```
  provider == alias.provider 
  AND masked_last4 == alias.masked_last4
  ```
- If multiple aliases match → user selects manually  
- If none match → suggest alias creation  
- Unmapped transactions flagged “Needs Review”

## 4.6 Edge Cases
- SMS format variations  
- Bank uses “XXXX1234” vs “xx1234” → normalize  
- Negative values in CSV (banks invert signs)  
- Duplicate detection based on (date + amount + description + provider)

## 4.7 UI Components
- Import Wizard  
- Column Mapping Step  
- Suggested Account Popup  
- “Needs Review” Tab  
- Auto-categorization explanation UI  

## 4.8 Data Schema
Tables:
- `transactions`  
- `import_mappings`  
- `accounts` (updated with provider + masked_last4)

---

# 5. Friends & Splits Module  
(No structural changes)

---

# 6. Loans & EMI Module  
(No structural changes)

---

# 7. Dashboard Module  
(No structural changes)

---

# 8. Forecasting Module  
(No structural changes)

---

# 9. Notifications Module  
(No structural changes)

---

# 10. Export Module  
(No structural changes)

---

# 11. Settings Module  
(No structural changes)

---

# 12. Acceptance Criteria
- Alias account + detection mapping works  
- Auto-detection maps to correct alias  
- CSV imports correctly recognize masked_last4  
- User can create alias on-the-fly  
- No sensitive data stored anywhere  
