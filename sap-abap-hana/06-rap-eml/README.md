# RAP Framework & EML

## What is RAP?

RAP = RESTful ABAP Programming Model  
Modern way to create **Fiori apps** and **OData services** in SAP.

```
Traditional way: SEGW → manually create OData services
Modern RAP way:  Define Business Objects → framework handles everything automatically!
```

---

## RAP vs Traditional OData

| Feature | Traditional (SEGW) | Modern (RAP) |
|---|---|---|
| OData creation | Manual in SEGW | Auto from Business Object |
| UI handling | Manual | Framework handles |
| Validations | Manual code | Declarative |
| CRUD methods | Write all manually | Framework generates |
| Effort | High | Low |

---

## What is EML?

EML = Entity Manipulation Language  
Operate on RAP Business Objects — like SQL for database tables.

```
SQL  → operates on → Database Tables
EML  → operates on → RAP Business Objects
```

---

## EML CRUD Operations

```abap
" CREATE — Add new record:
MODIFY ENTITIES OF zi_travel_m
  ENTITY travel
  CREATE FIELDS ( travel_id description begin_date end_date )
  WITH VALUE #(
    ( %cid        = 'CID_001'
      travel_id   = '1001'
      description = 'Trip to Bengaluru'
      begin_date  = '20251201'
      end_date    = '20251205' )
  )
REPORTED DATA(lt_reported)
FAILED   DATA(lt_failed)
MAPPED   DATA(lt_mapped).

" READ — Get records:
READ ENTITIES OF zi_travel_m
  ENTITY travel
  FIELDS ( travel_id description )
  WITH VALUE #( ( travel_id = '1001' ) )
  RESULT DATA(lt_travel)
  FAILED DATA(lt_failed).

" UPDATE — Modify record:
MODIFY ENTITIES OF zi_travel_m
  ENTITY travel
  UPDATE FIELDS ( description )
  WITH VALUE #(
    ( travel_id   = '1001'
      description = 'Updated: Trip to Bengaluru' )
  )
REPORTED DATA(lt_reported)
FAILED   DATA(lt_failed).

" DELETE — Remove record:
MODIFY ENTITIES OF zi_travel_m
  ENTITY travel
  DELETE
  WITH VALUE #( ( travel_id = '1001' ) )
REPORTED DATA(lt_reported)
FAILED   DATA(lt_failed).

" COMMIT — Save buffer to database:
COMMIT ENTITIES
  RESPONSE OF zi_travel_m
  FAILED   DATA(lt_failed)
  REPORTED DATA(lt_reported).
```

---

## Transactional Buffer — Key Concept!

```
RAP uses a Transactional Buffer (temporary memory):

Step 1: MODIFY ENTITIES (CREATE/UPDATE/DELETE)
        → Data goes to TRANSACTIONAL BUFFER
        → NOT saved to DB yet!

Step 2: COMMIT ENTITIES
        → Buffer data → Actual Database
        → Now saved! ✅

Java JPA Analogy:
entityManager.persist(entity)  → buffer
entityManager.flush()          → database

RAP EML:
MODIFY ENTITIES (CREATE)       → buffer
COMMIT ENTITIES                → database
```

---

## %fail-cause = not_found

```
Error: %fail-cause = not_found

Meaning: The instance doesn't exist in Transactional Buffer!
         We haven't done CREATE EML for it yet.

Solution: Always CREATE first, then operate!

Wrong order:
MODIFY ENTITIES ... UPDATE ...     " ❌ Instance not in buffer!

Correct order:
MODIFY ENTITIES ... CREATE ...     " ✅ Create first
MODIFY ENTITIES ... UPDATE ...     " ✅ Now update works!
COMMIT ENTITIES.                   " ✅ Save to DB
```

---

## Business Object Hierarchy

```
Example: Travel Booking System

Travel (Root/Parent)
└── Booking (Child)
    └── Supplement (Grandchild)

Creating child requires parent to exist in buffer first!
(Q10 in assessment — Create by Association fails
 when parent Travel doesn't exist in buffer)
```

---

## RAP Architecture

```
CDS View (Data Model)
    ↓
Behavior Definition (CRUD rules)
    ↓
Behavior Implementation (Custom logic)
    ↓
Service Definition (what to expose)
    ↓
Service Binding (OData V2 or V4)
    ↓
Fiori App consumes OData!
```

---

## Real-World Connection

> In my Salesforce-Zoho integration, I implemented create-or-update patterns (upsert logic) with staging before final sync.  
> RAP's Transactional Buffer is the same concept — stage changes in buffer, then commit to database.  
> My batch processing maps directly to EML batch operations on Business Objects.
