# BAdI (Business Add-In)

## What is BAdI?

BAdI = Business Add-In  
Inject **custom logic** into SAP standard code **without modifying** it.

**Java Interface analogy:**
```
Java:  interface → we implement our class
BAdI:  definition → we implement our class

Same concept — different SAP terminology!
```

---

## BAdI vs User Exit

| Feature | User Exit (Old) | BAdI (Modern) |
|---|---|---|
| Style | Function Module (procedural) | Class/Interface (OOP) |
| Implementations | Only 1 | Multiple possible |
| SAP version | Old SAP | Modern SAP/HANA |
| Flexibility | Less | More |
| Method separator | N/A | `~` (tilde) |

---

## 3 Steps of BAdI

```
Step 1: Definition  (SAP defines — like Interface — we cannot change)
Step 2: Implementation (We write our class — custom logic here)
Step 3: Call (SAP standard code triggers our implementation)
```

---

## BAdI Code Example — Festival Bonus

```abap
" ─────────────────────────────────────────
" STEP 1: BAdI Definition (SAP defines this)
" ─────────────────────────────────────────
INTERFACE zif_bonus_badi
  METHODS calculate_bonus
    IMPORTING iv_emp_id  TYPE i
              iv_emp_name TYPE string
    EXPORTING ev_bonus   TYPE p.

" ─────────────────────────────────────────
" STEP 2: BAdI Implementation (We write this)
" ─────────────────────────────────────────
CLASS zcl_festival_bonus DEFINITION
  PUBLIC FINAL CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES zif_bonus_badi.             " implements (like Java!)
ENDCLASS.

CLASS zcl_festival_bonus IMPLEMENTATION.

  METHOD zif_bonus_badi~calculate_bonus.  " ~ = dot (.) in Java

    " Our custom bonus logic:
    IF iv_emp_id > 1000.
      ev_bonus = 5000.     " Senior employee → 5000 bonus
    ELSEIF iv_emp_id > 500.
      ev_bonus = 3000.     " Mid-level → 3000 bonus
    ELSE.
      ev_bonus = 2000.     " Junior → 2000 bonus
    ENDIF.

  ENDMETHOD.

ENDCLASS.

" ─────────────────────────────────────────
" STEP 3: BAdI Call (SAP standard code does this)
" ─────────────────────────────────────────
DATA lo_badi TYPE REF TO zif_bonus_badi.
DATA lv_bonus TYPE p.

" Get BAdI instance (like 'new' in Java):
GET BADI lo_badi.

" Call BAdI method:
CALL BADI lo_badi->calculate_bonus
  EXPORTING iv_emp_id   = 1001
            iv_emp_name = 'Subasree'
  IMPORTING ev_bonus    = lv_bonus.

WRITE: / 'Bonus:', lv_bonus.
```

---

## Real Scenario

```
SAP Standard Code:
→ Processes payroll for all employees
→ We CANNOT modify this code

Our Company Requirement:
→ Add festival bonus calculation
→ Different bonus for senior/junior employees

Solution: BAdI Implementation
→ SAP runs standard payroll
→ Triggers our BAdI at the right point
→ Our custom bonus logic runs!
→ No SAP standard code touched! ✅
```

---

## Enhancement Framework (BAdI's Big Brother)

```
BAdI = Custom logic at specific SAP-defined spots
Enhancement Framework = Custom logic almost anywhere in SAP code

3 Types:
1. Pre-Exit  → Before SAP standard code runs
2. Post-Exit → After SAP standard code runs  
3. Override  → Completely replace SAP code

Example:
ENHANCEMENT 1 zmy_enhancement.
  " My code runs BEFORE SAP standard:
  lv_validated = validate_employee( iv_emp_id ).
ENDENHANCEMENT.
```

---

## ABAP Naming Convention — Parameter Prefixes

```
iv_  = Importing Value  (single input)
it_  = Importing Table  (table input)
ev_  = Exporting Value  (single output)
et_  = Exporting Table  (table output)
cv_  = Changing Value   (input + output)
rv_  = Returning Value  (return)
lv_  = Local Value      (local single)
lt_  = Local Table      (local table)
ls_  = Local Structure  (local single row)
```

---

## Real-World Connection

> In my Zoho/Salesforce integration, I implemented custom business rules — invoice generation based on opportunity stage, country normalization, duplicate prevention.  
> BAdI in SAP is the same concept — injecting custom business logic into SAP standard processes without modifying the core code.
