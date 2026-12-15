# W01D01 — Logistics Relational Schema & DB Fiddle Setup

## Overview & Scope
- Synthetic relational data model in PostgreSQL on DB Fiddle covering `carriers`, `routes`, `shipments`, and `shipment_events`.
- Free browser-based tools only; synthetic/demo logistics data only; no paid services or secrets.
- Capstone context: foundational data layer for the Enterprise Logistics & AI Automation Platform (future ERP/TMS/TOS integration and governed RAG/agent workflows).

## DB Fiddle & Evidence Reference
- DB Fiddle session: (https://dbfiddle.dev/postgres?checkpoint=1797371021)
- Editor check: VS Code Web (`vscode.dev`) with `README.md` opened in browser.
- Sanitized test outputs captured for happy-path `INSERT` + `JOIN` and negative constraint checks (`FK`, `UNIQUE`, `NOT NULL`).

## Reproduction Steps
1. Open DB Fiddle on PostgreSQL (`https://dbfiddle.dev/postgres`).
2. Create `carriers`, `routes`, `shipments`, and `shipment_events` tables with primary keys, uniqueness, and foreign keys.
3. Insert synthetic sample records and run the `shipments` + `carriers` + `routes` `JOIN` query.
4. Run negative test inserts to verify constraint enforcement.

## Test Results (Actual Outputs)
- **Happy Path (`INSERT` + `JOIN`):** Succeeded (`14 rows affected`); returned `SHP-1001`, `SHP-1002`, and `SHP-1003` joined with carrier and route details.
- **Foreign Key Violation (`shipment_id = 9999` on `shipment_events`):** Rejected by PostgreSQL (`violates foreign key constraint...`).
- **Unique Violation (`shipment_code = 'SHP-1001'`):** Rejected by PostgreSQL (`duplicate key value violates unique constraint...`).
- **Not-Null Violation (`carrier_name = NULL` on `carriers`):** Rejected by PostgreSQL (`null value in column "carrier_name"... violates not-null constraint`).

## Limitations & Next Step
- Current DDL does not yet enforce `CHECK` constraints on status/mode/timestamps or full 3NF/indexing refinements; these will be expanded in **W01D02** after AI review (`Prompt 1` & `Prompt 2`).
