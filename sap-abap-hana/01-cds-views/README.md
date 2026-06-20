# CDS Views (Core Data Services)

## What is a CDS View?

CDS = Core Data Services  
Advanced SQL View with **annotations** and **associations** — runs directly in HANA DB layer (push-down).

**Normal SQL View vs CDS View:**

| Feature | SQL View | CDS View |
|---|---|---|
| Annotations | No | Yes (`@OData`, `@UI`, `@Analytics`) |
| Associations | No | Yes (lazy JOIN) |
| Runs in | DB layer | HANA DB layer (push-down) |
| OData expose | Manual (SEGW) | `@OData.publish: true` |

---

## Basic CDS View

```abap
@AbapCatalog.sqlViewName: 'ZEMP_V'          " MANDATORY!
@AccessControl.authorizationCheck: #NOT_REQUIRED
@OData.publish: true                         " Auto REST API!

define view ZCDS_EMPLOYEES
  as select from zemployees
{
    key emp_id,
        emp_name,
        salary,
        dept_id
}
```

---

## CDS View with Association (Lazy JOIN)

```abap
@AbapCatalog.sqlViewName: 'ZEMP_DEPT_V'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@OData.publish: true

define view ZCDS_EMP_WITH_DEPT
  as select from zemployees as emp

  " Association = Lazy JOIN (fetches only when needed!)
  association [1..1] to zdepartments as _dept
    on emp.dept_id = _dept.dept_id          " ON keyword!

{
    key emp.emp_id,
        emp.emp_name,
        emp.salary,
        _dept.dept_name                      " used only when requested
}
```

**Association Cardinality:**
- `[1..1]` → One employee = exactly one department
- `[0..1]` → Department is optional
- `[1..*]` → One employee = many projects

---

## CDS View with Aggregation (Push-Down!)

```abap
@AbapCatalog.sqlViewName: 'ZDEPT_SAL_V'
@AccessControl.authorizationCheck: #NOT_REQUIRED

define view ZCDS_DEPT_SALARY
  as select from zemployees
{
    dept_id,
    @DefaultAggregation: #SUM
    salary as total_salary,                  " SUM in HANA!
    @DefaultAggregation: #COUNT
    emp_id as emp_count
}
group by dept_id
```

---

## Key Annotations

```abap
" Mandatory:
@AbapCatalog.sqlViewName: 'ZVIEW_NAME'      " DB view name

" OData:
@OData.publish: true                         " Auto REST API

" UI (Fiori):
@UI.lineItem: [{ position: 10 }]            " Show in table
@UI.selectionField: [{ position: 10 }]      " Show as filter

" Analytics:
@Analytics.dataCategory: #FACT              " Reporting/BI

" Authorization:
@AccessControl.authorizationCheck: #NOT_REQUIRED  " dev/test only
```

---

## Using CDS View in ABAP

```abap
" Use CDS view like a normal table!
SELECT emp_id, emp_name, salary
  FROM zcds_emp_with_dept              " CDS view name
  INTO TABLE @DATA(lt_result)
  WHERE salary > 40000.

LOOP AT lt_result INTO DATA(ls_emp).
  WRITE: / ls_emp-emp_name, ls_emp-salary.
ENDLOOP.
```

---

## Performance Rules

```
✅ Association  → Lazy fetch (faster than JOIN)
✅ Push-down    → Aggregation in HANA, not App Server
✅ Specific fields → Never use SELECT *
❌ SELECT *     → Avoid! Fetches unnecessary columns
```

---

## Real-World Scenario

**Problem:** Report running slow — fetching 20 lakh records to App Server  
**Solution:** CDS View with GROUP BY aggregation → only totals come to App Server!

```abap
" Before (slow - 20 lakh records to App Server):
SELECT * FROM zemployees INTO TABLE @lt_all.
LOOP AT lt_all INTO DATA(ls).
  lv_total += ls-salary.
ENDLOOP.

" After (fast - only totals from HANA):
SELECT dept_id, SUM( salary ) AS total
  FROM zcds_dept_salary
  INTO TABLE @DATA(lt_totals)
  GROUP BY dept_id.
```
