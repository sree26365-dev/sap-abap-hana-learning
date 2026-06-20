# SAP ABAP Development for HANA — Learning Project

> **Author:** Subasree P | Software Developer  
> **Background:** Java + SQL + REST API Integration (Salesforce ↔ Zoho Books)  
> **Purpose:** Self-study project to learn SAP ABAP on HANA concepts and architecture

---

## 🎯 About This Project

This repository documents my hands-on learning of **SAP ABAP Development for HANA**.  
Coming from a Java + SQL + REST API background, I mapped my existing knowledge to SAP concepts:

| My Experience | SAP Equivalent |
|---|---|
| REST API (Zoho/Salesforce integration) | OData Services |
| Java OOP (classes, interfaces) | ABAP OOP + BAdI |
| SQL queries | Open SQL + CDS Views |
| Batch processing (10,000+ records/day) | ABAP Internal Tables |
| Business rule automation | BAdI Custom Implementations |
| Node.js server-side logic | SAP HANA XSJS |

---

## 📁 Project Structure

```
sap-abap-hana/
├── 01-cds-views/        → Core Data Services Views
├── 02-amdp/             → ABAP Managed Database Procedures
├── 03-odata/            → OData Service Design
├── 04-badi/             → Business Add-In Implementation
├── 05-native-vs-nonnative/ → Architecture Comparison
├── 06-rap-eml/          → RAP Framework + EML
└── diagrams/            → Architecture Diagrams
```

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  SAP ABAP on HANA                   │
│                                                     │
│  Fiori App (SAPUI5)                                 │
│       ↓ OData call                                  │
│  SAP Gateway (OData Router)                         │
│       ↓ Routes to service                           │
│  ABAP Backend                                       │
│  ┌─────────────┐  ┌──────────┐  ┌───────────────┐  │
│  │  CDS Views  │  │   AMDP   │  │     BAdI      │  │
│  │ (Push-down) │  │(SQLScript│  │ (Custom logic)│  │
│  └─────────────┘  └──────────┘  └───────────────┘  │
│       ↓ Push-down to DB layer                       │
│  SAP HANA Database (In-Memory, Column Store)        │
└─────────────────────────────────────────────────────┘
```

---

## 🔑 Key Concepts Covered

### 1. SAP HANA — Why it's different
- **In-Memory** → Data stored in RAM (not disk) → 1000x faster
- **Column Store** → Data stored column-wise → Analytics queries faster
- **Push-Down** → Logic runs in HANA DB layer, not App Server

### 2. CDS Views (Core Data Services)
- Advanced SQL Views with annotations and associations
- `@AbapCatalog.sqlViewName` → mandatory annotation
- `@OData.publish: true` → auto REST API!
- Association → Lazy JOIN (fetch only when needed)

### 3. AMDP (ABAP Managed Database Procedures)
- SQLScript logic inside ABAP class → runs in HANA
- Mandatory: `IF_AMDP_MARKER_HDB` interface
- Mandatory: `BY DATABASE PROCEDURE FOR HDB LANGUAGE SQLSCRIPT`

### 4. OData Services
- SAP's standard REST API protocol
- SEGW transaction → create services
- `$filter`, `$select`, `$orderby`, `$top` → URL-based filtering

### 5. BAdI (Business Add-In)
- SAP standard code → inject custom logic
- Like Java Interface → we implement the class
- Multiple implementations possible (unlike old User Exits)

### 6. Native vs Non-Native
- **Non-Native** → Separate App Server + JDBC/ADBC → HANA
- **Native** → Everything inside HANA (XS + XSJS + SQLScript)

### 7. RAP + EML
- RAP → Modern Fiori/OData development model
- EML → Entity Manipulation Language (like SQL for Business Objects)
- Transactional Buffer → temporary staging before DB commit

---

## 💡 Key Performance Rules (HANA Best Practices)

```
✅ DO:
- Push aggregations to DB layer (CDS/AMDP)
- SELECT specific fields only
- Use associations instead of JOINs
- Use AMDP for complex calculations

❌ DON'T:
- SELECT * (fetches unnecessary columns)
- SELECT inside a loop (performance killer!)
- Fetch millions of records to App Server
- Do heavy calculations in ABAP layer
```

---

## 🔗 Related Experience

This project connects directly to my production work:
- Built **Salesforce ↔ Zoho Books integration** handling 10,000+ records/day
- Implemented batch processing, pagination, deduplication
- Automated business rules (invoice generation, opportunity stage mapping)
- REST API integration using OAuth, webhooks, SOQL

> These skills map directly to SAP ABAP development patterns.

---

## 📚 Topics Studied

- [x] SAP HANA Architecture (In-Memory, Column Store)
- [x] ABAP Basic Syntax + Modern ABAP (Inline declarations)
- [x] Open SQL + HANA Optimization
- [x] CDS Views + Annotations + Associations
- [x] AMDP + SQLScript (Push-Down)
- [x] OData Services + SAP Gateway
- [x] BAdI + Enhancement Framework
- [x] Native vs Non-Native Architecture
- [x] SAP HANA XS + XSJS
- [x] ADT (Eclipse-based ABAP IDE)
- [x] RAP Framework + EML
- [x] ABAP OOP + Design Patterns
- [x] ABAP Unit Testing

---

*Self-study project — Subasree P | 2025*
