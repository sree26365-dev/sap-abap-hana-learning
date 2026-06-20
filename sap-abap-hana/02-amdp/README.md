# AMDP (ABAP Managed Database Procedures)

## What is AMDP?

AMDP = ABAP Managed Database Procedures  
Write SQLScript logic **inside an ABAP class** that runs directly in **HANA DB layer** (push-down).

**When to use AMDP vs CDS View:**

| Scenario | Use |
|---|---|
| Simple query, join, aggregation | CDS View |
| Complex procedural logic (loops, conditions, multi-step calculations) | AMDP |
| Bonus calculation for 50 lakh employees | AMDP |

---

## 3 Mandatory Rules (Must Remember!)

```
Rule 1: INTERFACES if_amdp_marker_hdb   → Mandatory interface
Rule 2: BY DATABASE PROCEDURE FOR HDB   → Mandatory declaration
Rule 3: LANGUAGE SQLSCRIPT              → Mandatory language
```

---

## Basic AMDP Example

```abap
CLASS zcl_salary_amdp DEFINITION
  PUBLIC FINAL CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_amdp_marker_hdb.         " MANDATORY! (marker interface)

    TYPES: BEGIN OF ty_emp_result,
             emp_id   TYPE i,
             emp_name TYPE string,
             salary   TYPE p LENGTH 10 DECIMALS 2,
           END OF ty_emp_result.
    TYPES tt_emp_result TYPE TABLE OF ty_emp_result.

    CLASS-METHODS get_high_salary          " Must be CLASS-METHODS (static)!
      IMPORTING VALUE(iv_limit)  TYPE i
      EXPORTING VALUE(et_result) TYPE tt_emp_result.

ENDCLASS.

CLASS zcl_salary_amdp IMPLEMENTATION.

  METHOD get_high_salary
    BY DATABASE PROCEDURE              " MANDATORY!
    FOR HDB                            " MANDATORY! (HDB = HANA Database)
    LANGUAGE SQLSCRIPT.                " MANDATORY!

    " Inside here = SQLScript (NOT ABAP!)
    " Parameter prefix = : (colon) — NOT @ like ABAP!

    et_result = SELECT emp_id,
                       emp_name,
                       salary
                FROM zemployees
                WHERE salary > :iv_limit;    " :iv_limit with colon!

  ENDMETHOD.

ENDCLASS.
```

---

## Calling AMDP from ABAP Program

```abap
DATA lt_result TYPE zcl_salary_amdp=>tt_emp_result.

" Call AMDP method (static call):
zcl_salary_amdp=>get_high_salary(
  EXPORTING iv_limit  = 40000
  IMPORTING et_result = lt_result ).

" lt_result now has data calculated in HANA!
LOOP AT lt_result INTO DATA(ls_emp).
  WRITE: / ls_emp-emp_name, ls_emp-salary.
ENDLOOP.
```

---

## Complex AMDP — Bonus Calculation

```abap
" Real scenario: Calculate festival bonus for 50 lakh employees
" Normal ABAP = fetch all to App Server = SLOW
" AMDP = calculate in HANA = FAST!

METHOD calculate_festival_bonus
  BY DATABASE PROCEDURE
  FOR HDB
  LANGUAGE SQLSCRIPT.

  " Complex logic inside HANA:
  et_result = SELECT
    emp_id,
    emp_name,
    salary,
    CASE
      WHEN salary > 50000 THEN salary * 0.20    " Senior: 20% bonus
      WHEN salary > 30000 THEN salary * 0.15    " Mid: 15% bonus
      ELSE salary * 0.10                        " Junior: 10% bonus
    END AS bonus_amount
  FROM zemployees
  WHERE active = 'X';

ENDMETHOD.
```

---

## ABAP vs SQLScript — Key Differences

| | ABAP (App Server) | SQLScript (AMDP/HANA) |
|---|---|---|
| Runs in | Application Server | HANA Database |
| Parameter prefix | `@` (at sign) | `:` (colon) |
| Result assignment | `INTO TABLE` | `=` direct |
| Statement end | `.` (period) | `;` (semicolon) |
| Loops | `LOOP AT ... ENDLOOP` | SQL-based |

---

## Push-Down Architecture

```
Without AMDP (slow):
50 lakh records → App Server → Calculate → Result
                  ↑
              bottleneck!

With AMDP (fast):
HANA → Calculate inside → Only result → App Server
         ↑
    push-down! ⚡
```

---

## Real-World Connection

> In my Salesforce-Zoho integration, I processed 10,000+ records with batch processing on the application layer.  
> In SAP HANA, the equivalent is AMDP — pushing that processing directly into the HANA database layer for maximum performance.
