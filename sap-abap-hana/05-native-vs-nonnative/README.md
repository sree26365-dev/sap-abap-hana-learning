# Native vs Non-Native SAP HANA Applications

## Quick Summary

```
Non-Native: Logic OUTSIDE HANA (separate App Server)
Native:     Logic INSIDE HANA (everything in one place)
```

---

## Real Life Analogy

```
🏪 Non-Native = Restaurant with kitchen 2km away
   Customer orders → Waiter goes to kitchen → Food comes back
   Data travels back and forth 🐢

🏪 Native = Restaurant with kitchen inside
   Customer orders → Chef right there → Food ready!
   Logic and data in same place ⚡
```

---

## Non-Native Architecture

```
👤 User (Fiori / Browser)
      ↓ HTTP request
🖥️  App Server (ABAP or Java)    ← Business logic here
      ↓ JDBC / ADBC connection
🗄️  SAP HANA                     ← Database only!
```

**Key Points:**
- Separate App Server required (ABAP or Java)
- HANA = database only (data store)
- Connect via JDBC (Java) or ADBC (ABAP)
- Dev tool: ABAP Workbench (SE80) or ADT
- Traditional SAP ERP on HANA = Non-Native

---

## Native Architecture

```
👤 User (Browser)
      ↓ HTTP request
┌─────────────────────────────────────┐
│            SAP HANA                 │
│                                     │
│  🌐 HANA XS (Built-in Web Server)   │
│       ↓ routes request              │
│  ⚡ XSJS (Server-side JavaScript)   │
│       ↓ calls data                  │
│  📊 SQLScript (DB Logic)            │
│       ↓ stores/fetches              │
│  🗄️  HANA Repository (Data)         │
│                                     │
└─────────────────────────────────────┘
      ↓ Result only!
👤 User gets answer ⚡
```

**Key Points:**
- No separate App Server needed!
- Everything inside HANA
- HANA XS = built-in web server
- XSJS = server-side JS (like Node.js, but inside HANA)
- SQLScript = HANA's scripting language
- Data stored in HANA Repository
- Dev tool: HANA Studio

---

## Comparison Table

| Feature | Non-Native | Native |
|---|---|---|
| App Server | Required | Not needed! |
| Logic runs in | App Server | HANA itself |
| HANA role | Database only | DB + Logic + Server |
| Connect via | JDBC / ADBC | Direct (XS) |
| Dev tool | ABAP Workbench / ADT | HANA Studio |
| Language | ABAP / Java | SQLScript + XSJS |
| UI | Fiori / BSP | SAPUI5 + Client JS |
| Data stored | HANA DB tables | HANA Repository |
| Performance | Good | Maximum ⚡ |

---

## HANA XS vs XSJS — Clear Difference

```
XS   = Extended Application Services
     = HANA's built-in WEB SERVER
     = "I receive HTTP requests"
     = Like Apache/Nginx — but INSIDE HANA!

XSJS = Extended Application Services JavaScript
     = Server-side JavaScript INSIDE HANA
     = "I handle HTTP requests + run business logic"
     = Like Node.js — but INSIDE HANA!

Flow:
Browser → XS (receives) → XSJS (handles) → SQLScript (data) → Repository
```

---

## Node.js Comparison (My Background)

```
My React Native experience:
React Native → REST API → Node.js → MongoDB
                          ↑
                   (separate server)

SAP Native:
Browser → HANA XS → XSJS → SQLScript → HANA Repository
                     ↑
              (inside HANA — no separate server!)

Same concept — XSJS is like Node.js but embedded in HANA!
```

---

## Native App Security — .xsprivileges

```
Application privileges in Native HANA apps:
→ Defined in .xsprivileges file
→ Within the application package

Example .xsprivileges:
{
  "privileges": [
    { "name": "Admin", "description": "Full admin access" },
    { "name": "Viewer", "description": "Read-only access" }
  ]
}
```

---

## HANA Repository Role Grant

```sql
-- Grant role to user in HANA:
CALL _SYS_REPO.GRANT_ACTIVATED_ROLE(
  'ROLE_NAME',    -- Required parameter 1: which role
  'USERNAME'      -- Required parameter 2: who gets it
);
```

---

## When to Use Which?

```
Non-Native:
→ Existing ABAP applications migrating to HANA
→ Traditional business processes
→ Complex ABAP logic already exists

Native:
→ New applications built from scratch
→ Maximum performance required
→ Real-time analytics
→ Embedded apps within HANA
```
