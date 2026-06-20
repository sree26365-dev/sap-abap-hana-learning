# OData Services & SAP Gateway

## What is OData?

OData = SAP's standard REST API protocol  
Fiori apps use OData to communicate with SAP ABAP backend — exactly like REST APIs.

**My Experience → SAP Equivalent:**
```
React Native → REST API → Node.js → MongoDB
Fiori App    → OData    → ABAP   → HANA DB
```

---

## OData URL Structure

```
" Get all employees:
GET /sap/opu/odata/SAP/ZEMPLOYEE_SRV/EmployeeSet

" Get one employee:
GET /sap/opu/odata/SAP/ZEMPLOYEE_SRV/EmployeeSet('1001')

" Filter:
GET /EmployeeSet?$filter=salary gt 40000

" Select specific fields:
GET /EmployeeSet?$select=emp_name,salary

" Sort:
GET /EmployeeSet?$orderby=salary desc

" Top 10 only:
GET /EmployeeSet?$top=10

" Skip first 10 (pagination):
GET /EmployeeSet?$skip=10&$top=10

" Expand associated entity:
GET /EmployeeSet?$expand=Department
```

---

## OData vs Normal REST API

| Feature | Normal REST API | OData |
|---|---|---|
| Filtering | Backend code needed | `$filter` in URL |
| Sorting | Backend code needed | `$orderby` in URL |
| Pagination | Backend code needed | `$top` + `$skip` |
| Field selection | Backend code needed | `$select` in URL |
| Related data | Multiple API calls | `$expand` |

> OData is more powerful — URL-based operations without extra backend code!

---

## Entity Type vs Entity Set

```
Entity Type = Single record structure (like Java class)
Entity Set  = Collection of records (like Java ArrayList)

Example:
Entity Type: Employee { emp_id, emp_name, salary }
Entity Set:  EmployeeSet [ emp1, emp2, emp3... ]
```

---

## Two Ways to Create OData Service

### Way 1 — SEGW Transaction (Traditional)

```
Step 1: Open SEGW (SAP Gateway Service Builder)
Step 2: Create Project (ZEMPLOYEE_PROJECT)
Step 3: Define Entity Type (Employee fields)
Step 4: Define Entity Set (EmployeeSet)
Step 5: Implement CRUD methods in DPC class
Step 6: Activate service
→ OData URL ready!
```

### Way 2 — CDS View Annotation (Modern — No SEGW needed!)

```abap
@OData.publish: true              " Just this one line!
define view ZCDS_EMPLOYEES
  as select from zemployees
{
    key emp_id,
        emp_name,
        salary
}
" → Automatically creates OData service! No SEGW needed!
```

---

## CRUD Operations

```
GET    → Read (SELECT)
POST   → Create (INSERT)
PUT    → Update (full)
PATCH  → Update (partial)
DELETE → Delete
```

---

## SAP Gateway

```
SAP Gateway = OData request router (middle layer)

Flow:
Fiori App
    ↓ OData request
SAP Gateway (/IWFND/MAINT_SERVICE to activate)
    ↓ Routes to correct service
ABAP Backend (DPC class handles CRUD)
    ↓ Fetches/processes data
HANA Database
    ↓ Result flows back up
Fiori App shows result!
```

**Key transaction:** `/IWFND/MAINT_SERVICE` — activate and manage OData services  
**Debug:** `/IWFND/ERROR_LOG` — check Gateway errors

---

## IW_PGW Component

- **IW_PGW** = Process Gateway component
- From SAP release **751** → auto-included in SAP_GWFND
- Before 751 (740, 750) → must install separately

---

## Real-World Connection

> In my Salesforce-Zoho integration, I built REST API integrations using OAuth, handling CRUD operations on Zoho Books entities.  
> OData in SAP is the same concept — standardized REST API with URL-based filtering, exactly like the `$filter` and pagination I implemented in production.
