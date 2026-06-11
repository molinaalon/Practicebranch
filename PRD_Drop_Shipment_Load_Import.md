# Product Requirements Document (PRD)

## Drop Shipment Load Creation via CSV Import

| Field | Value |
|-------|-------|
| **Document ID** | PRD-LG-DS-IMPORT-001 |
| **Module** | Logistics — Load / Shipment Schedules |
| **Status** | Draft |
| **Version** | 1.0 |
| **Date** | 2026-05-19 |
| **Author** | Product / Logistics |
| **Related systems** | Contract Management, Allocations, Inventory, AP/AR |

---

## 1. Executive Summary

Operations teams need to create **Drop Ship** load shipments in bulk from external planning files (Excel/CSV). Today, **Load / Shipment Schedules → Import from CSV** only creates **Inbound** loads tied to a **purchase contract**. Columns labeled **Transaction Type** and **Source Type** exist in the import template but are **not applied** during create.

This PRD defines the product requirements to extend (or replace) the current import so users can **reliably create Drop Ship loads** from a CSV file, with clear field labels, validation, and error reporting—matching what is possible today through the UI (**New**, **Add Orders**, or **Generate Load**).

---

## 2. Problem Statement

### 2.1 Current pain

| Pain | Impact |
|------|--------|
| Import template lists **Transaction Type** and **Source Type** but create logic ignores them | Users believe they imported Drop Ship; system creates Inbound |
| Drop Ship requires **purchase + sales** side (contract or allocation) | Manual entry is slow and error-prone at volume |
| No **Sales Contract** or **Allocation Reference** columns in template | Cannot express drop-ship order pairing in CSV |
| Multi-container rows only sum qty for **purchase** contract | Drop-ship container logic may differ |
| Import result screen does not surface created **Transaction Type** vs intended type | Hard to detect misconfiguration |

### 2.2 Evidence (as-is code behavior)

On CSV **create**, `ImportLoadSchedule` hardcodes:

- `intPurchaseSale = 1` → **Inbound**
- `intSourceType = 2` → **Contracts**
- `intTransUsedBy = 1` → **None**

Required create validation only checks:

- **Purchase Contract Number**
- **Purchase Contract Seq.**
- **Quantity**

`Transaction Type`, `Source Type`, `Trans. Used By`, `Quantity UOM`, and `Owner` are read from CSV but not mapped on create.

---

## 3. Goals & Non-Goals

### 3.1 Goals

1. Allow bulk **creation** of **Drop Ship** load shipments via CSV import.
2. Align CSV column labels with **UI field labels** on Load / Shipment Schedules.
3. Support both Drop Ship source patterns used in UI:
   - **Contracts** (purchase + sales contract lines)
   - **Allocations** (allocation reference linking P + S)
4. Preserve existing **Inbound** import behavior (backward compatible).
5. Provide row-level validation and import result feedback consistent with current Import Result screen.

### 3.2 Non-Goals (v1)

- Importing **Outbound**, **Transfer**, or **Shipping Instructions-only** records (unless explicitly scoped in a later phase).
- Posting, invoicing, receipt, or voucher creation via import.
- Pick Lot / Picked Lots source types via import.
- Replacing **Generate Load** wizard for complex multi-load generation rules.
- Custom WaMa legacy integration (`uspLGImportLoadSchedule` / galdsmst migration path).

---

## 4. Stakeholders & Users

| Role | Need |
|------|------|
| **Logistics Coordinator** | Bulk-create drop-ship LS from planner spreadsheet |
| **Trader / Commercial** | Tie LS to correct P + S contracts or allocation |
| **Operations Manager** | Reduce manual re-keying and wrong transaction type |
| **Support / Implementation** | Clear template, validation messages, audit trail |
| **Finance (AP/AR)** | Correct transaction type for downstream invoice/voucher flows |

---

## 5. User Stories

| ID | Story | Priority |
|----|-------|----------|
| US-01 | As a logistics user, I want to import a CSV with **Transaction Type = Drop Ship** so that loads are created as drop shipments, not inbound. | P0 |
| US-02 | As a logistics user, I want to specify **purchase and sales contract** on each row so that both sides of a drop ship are linked. | P0 |
| US-03 | As a logistics user, I want to import using an **Allocation Reference** so that I do not manually pick P + S lines. | P0 |
| US-04 | As a logistics user, I want invalid contracts, qty, or master data to fail with a **clear row message** in Import Result. | P0 |
| US-05 | As a logistics user, I want **Inbound** import to keep working unchanged when Transaction Type is blank or Inbound. | P0 |
| US-06 | As a logistics user, I want to download an updated **Template** that documents required vs optional columns per transaction type. | P1 |
| US-07 | As a support user, I want import create/update actions written to **audit log** (existing `uspLGAddImportLoadAuditLog`). | P1 |
| US-08 | As a logistics user, I want multiple container rows under one Load # to roll up qty correctly for drop ship. | P1 |

---

## 6. Current State vs Target State

### 6.1 Current import entry point

**Menu:** Logistics → Load / Shipment Schedules → **Import from CSV**  
**API:** `POST .../logistics/api/shipmentload/importloadschedule`  
**Template:** `GET .../logistics/api/shipmentload/getimportloadtemplate`

### 6.2 Target behavior summary

```mermaid
flowchart TD
    A[User uploads CSV] --> B{Load # exists?}
    B -->|Yes| C[Update existing LS - non-blank fields only]
    B -->|No| D{Transaction Type}
    D -->|Inbound or blank| E[Create Inbound LS - current behavior]
    D -->|Drop Ship| F{Source Type}
    F -->|Contracts| G[Validate P + S contracts, create Drop Ship LS]
    F -->|Allocations| H[Validate allocation ref, create Drop Ship LS]
    G --> I[Import Result per row]
    H --> I
    E --> I
```

---

## 7. Functional Requirements

### 7.1 Transaction Type handling

| FR-ID | Requirement |
|-------|-------------|
| FR-01 | **Transaction Type** column MUST be honored on create. |
| FR-02 | Accepted values (case-insensitive, trim): `Inbound`, `Drop Ship` (alias: `Dropship`, `Drop-Ship`). |
| FR-03 | If blank, default to **Inbound** (backward compatible). |
| FR-04 | `Outbound`, `Transfer` MUST return row error: *"Transaction Type '{value}' is not supported for import create."* |
| FR-05 | Created load MUST set `intPurchaseSale`: Inbound = 1, Drop Ship = 3. |

### 7.2 Source Type handling

| FR-ID | Requirement |
|-------|-------------|
| FR-10 | **Source Type** MUST be honored when Transaction Type = Drop Ship. |
| FR-11 | Supported values: `Contracts`, `Allocations`. |
| FR-12 | If Transaction Type = Inbound and Source Type blank → default **Contracts** (current). |
| FR-13 | If Transaction Type = Drop Ship and Source Type blank → row error: *"Source Type is required for Drop Ship import."* |
| FR-14 | Unsupported source types (Picked Lots, Pick Lots, etc.) MUST fail with explicit message. |

### 7.3 Drop Ship — Contracts source

| FR-ID | Requirement |
|-------|-------------|
| FR-20 | CSV MUST include **Purchase Contract Number**, **Purchase Contract Seq.**, **Sales Contract Number**, **Sales Contract Seq.**, **Quantity**. |
| FR-21 | System MUST validate both contracts exist, are approved, open for scheduling, and compatible (commodity/book/company rules per `vyuLGLoadOpenContracts` / sales equivalent). |
| FR-22 | Load detail MUST populate purchase fields (`intPContractDetailId`, vendor, P location) and sales fields (`intSContractDetailId`, customer, S location) mirroring manual **Add Orders** behavior. |
| FR-23 | Quantity MUST NOT exceed available open qty on **both** sides (or follow same rules as UI when one side is limiting). |

### 7.4 Drop Ship — Allocations source

| FR-ID | Requirement |
|-------|-------------|
| FR-30 | CSV MUST include **Allocation Reference** (UI label; maps to allocation number or external ref used in Generate Load / Add Orders search). |
| FR-31 | System MUST resolve allocation to linked purchase + sales contract details. |
| FR-32 | **Quantity** required; MUST respect allocation available qty (`dblPAllocatedQty`, drop-shipped qty rules). |
| FR-33 | Optional: **P Customer Reference**, **S Customer Reference** (maps to vendor/customer reference on detail). |

### 7.5 Header fields (shared)

| FR-ID | Requirement |
|-------|-------------|
| FR-40 | **Load #** — optional on create (system assigns LS number); required for grouping multi-container rows and for update. |
| FR-41 | **Date** → `dtmScheduledDate`; default today if blank. |
| FR-42 | **Shipment Type** → `Shipment` (1) or `Shipping Instructions` (2); default company preference. |
| FR-43 | **Freight Terms**, **Transport Mode**, **Weight UOM** — validate if provided; else company defaults (same as today). |
| FR-44 | **Trans. Used By** — honor values: `None`, `Scale Ticket`, `Transport Load`; default `None`. |
| FR-45 | Vessel/logistics columns (BL, ports, shipping line, ETA/ETS, containers) — same validation as current update/create enrichment. |

### 7.6 Container rows

| FR-ID | Requirement |
|-------|-------------|
| FR-50 | Multiple rows with same **Load #**, same contract/allocation keys, and different **Container Number** MUST roll up header qty and create container records (extend current multi-row logic to drop ship keys). |
| FR-51 | Container fields: **Container Number**, **Marks**, **Lot No.**, **Seal No.**, **Container Comments**, **Gross**, **Tare**, **Net**, **Quantity** (per container). |

### 7.7 Update behavior (unchanged scope)

| FR-ID | Requirement |
|-------|-------------|
| FR-60 | If **Load #** exists, import performs **update only** for non-blank fields (vessel, BL, ports, containers, etc.). |
| FR-61 | Update MUST NOT change Transaction Type or Source Type on existing load (prevent accidental conversion via file). |

### 7.8 Import result & audit

| FR-ID | Requirement |
|-------|-------------|
| FR-70 | Each row returns: line number, result (SUCCESS/FAILED), message, assigned **Load #**, **Transaction Type**, **Source Type**. |
| FR-71 | Create actions MUST call existing audit log with action = Created. |
| FR-72 | Template download MUST version header (e.g. `ImportLoad_v2_...csv`) when new columns added. |

---

## 8. CSV Field Specification (UI Labels)

### 8.1 Template columns — all transaction types

| CSV column (UI label) | Inbound create | Drop Ship create | Update | Notes |
|----------------------|:--------------:|:----------------:|:------:|-------|
| Load # | Optional | Optional | Key | Groups containers |
| Date | Optional | Optional | Optional | Scheduled date |
| Shipment Type | Optional | Optional | No | Shipment / Shipping Instructions |
| **Transaction Type** | Optional (default Inbound) | **Required** | No | Inbound / Drop Ship |
| **Source Type** | Optional (default Contracts) | **Required** | No | Contracts / Allocations |
| Freight Terms | Optional | Optional | Optional | Master validated |
| Transport Mode | Optional | Optional | Optional | Truck / Ocean / … |
| Weight UOM | Optional | Optional | Optional | Weight unit master |
| Trans. Used By | Optional | Optional | No | None / Scale Ticket / Transport Load |
| Purchase Contract Number | **Required** | **Required** (Contracts) | No | |
| Purchase Contract Seq. | **Required** | **Required** (Contracts) | No | |
| **Sales Contract Number** | N/A | **Required** (Contracts) | No | **New column** |
| **Sales Contract Seq.** | N/A | **Required** (Contracts) | No | **New column** |
| **Allocation Reference** | N/A | **Required** (Allocations) | No | **New column** |
| Container Number | Optional | Optional | Optional | |
| Marks | Optional | Optional | Optional | |
| Lot No. | Optional | Optional | Optional | |
| Seal No. | Optional | Optional | Optional | |
| Container Comments | Optional | Optional | Optional | |
| Quantity | **Required** | **Required** | Optional | Order qty |
| Quantity UOM | Optional | Optional | No | Default from contract |
| Gross | Optional | Optional | Optional | |
| Tare | Optional | Optional | Optional | |
| Net | Optional | Optional | Optional | |
| Loading Port | Optional | Optional | Optional | City master |
| Destination Port | Optional | Optional | Optional | City master |
| BL Number | Optional | Optional | Optional | |
| BL Date | Optional | Optional | Optional | |
| Destination City | Optional | Optional | Optional | |
| MV Name | Optional | Optional | Optional | |
| MV Voyage No. | Optional | Optional | Optional | |
| Shipping Line | Optional | Optional | Optional | Entity master |
| Service Contract No. | Optional | Optional | Optional | |
| Owner | Optional | Optional | Optional | Service contract owner |
| Shipping Mode | Optional | Optional | Optional | |
| Forwarding Agent | Optional | Optional | Optional | |
| Container Type | Optional | Optional | Optional | |
| No. of Containers | Optional | Optional | Optional | |
| ETA POL | Optional | Optional | Optional | |
| ETS POL | Optional | Optional | Optional | |
| ETA POD | Optional | Optional | Optional | |
| General Comments | Optional | Optional | Optional | |
| P Customer Reference | N/A | Optional | No | **New** — vendor ref |
| S Customer Reference | N/A | Optional | No | **New** — customer ref |

### 8.2 Example — Drop Ship via Contracts (single row)

```csv
Load #,Date,Shipment Type,Transaction Type,Source Type,Freight Terms,Transport Mode,Weight UOM,Trans. Used By,Purchase Contract Number,Purchase Contract Seq.,Sales Contract Number,Sales Contract Seq.,Allocation Reference,Container Number,Marks,Lot No.,Seal No.,Container Comments,Quantity,Quantity UOM,Gross,Tare,Net,Loading Port,Destination Port,BL Number,BL Date,Destination City,MV Name,MV Voyage No.,Shipping Line,Service Contract No.,Owner,Shipping Mode,Forwarding Agent,Container Type,No. of Containers,ETA POL,ETS POL,ETA POD,General Comments,P Customer Reference,S Customer Reference
DS-PLAN-001,2026-05-20,Shipment,Drop Ship,Contracts,FOB,Ocean,MT,None,P248,1,S112,1,,CONT001,,,,,500,MT,502,2,500,Santos,Rotterdam,,,,,,MAERSK,,,FCL,,40HC,1,2026-06-01,2026-06-05,2026-07-01,Drop ship import test,VREF1,CREF1
```

### 8.3 Example — Drop Ship via Allocations

```csv
Load #,Date,Shipment Type,Transaction Type,Source Type,...,Allocation Reference,...,Quantity,...
DS-PLAN-002,2026-05-20,Shipment,Drop Ship,Allocations,,,,,,,,,P254,,,,,320,MT,...
```

---

## 9. Validation Rules

| Rule ID | Condition | Error message (example) |
|---------|-----------|-------------------------|
| VR-01 | Transaction Type = Drop Ship, Source Type empty | Source Type is required for Drop Ship import. |
| VR-02 | Source Type = Contracts, Sales Contract Number empty | Sales Contract Number is required for Drop Ship (Contracts). |
| VR-03 | Source Type = Allocations, Allocation Reference empty | Allocation Reference is required for Drop Ship (Allocations). |
| VR-04 | Purchase contract not in open contracts view | Contract {P}/{seq} does not exist or is not valid for scheduling. |
| VR-05 | Sales contract not valid for drop ship | Sales contract {S}/{seq} does not exist or is not valid for scheduling. |
| VR-06 | Allocation not found or zero available qty | Allocation '{ref}' not found or has insufficient quantity. |
| VR-07 | Quantity null or ≤ 0 | Contract quantity is not specified. |
| VR-08 | Master data invalid (port, shipping line, etc.) | Same messages as current import |
| VR-09 | Load exists and is cancelled | Unable to update. Load/Shipment Schedule is already cancelled. |
| VR-10 | Sales contract not approved | Sales Contract not approved. Cannot save. (align with UI) |

---

## 10. Business Rules (Drop Ship)

1. Drop Ship load (`intPurchaseSale = 3`) MUST create load details with **both** purchase and sales contract references when Source Type = Contracts.
2. When Source Type = Allocations, purchase/sales details MUST be derived from allocation (same as **Generate Load** with Allocation Reference).
3. Initial shipment status: **Scheduled** (1) for Shipment type; **Shipping Instruction Created** (7) if Shipment Type = Shipping Instructions.
4. Contract schedule qty updates MUST follow same stored procedures as manual save (`uspCTUpdateScheduleQuantityUsingUOM` or equivalent paths in `AddLoad`).
5. Downstream flows (post, AP voucher, AR invoice, receipt) remain unchanged; this PRD covers **load creation only**.

---

## 11. Acceptance Criteria

### 11.1 Drop Ship — Contracts

- [ ] Given a valid CSV row with Transaction Type = Drop Ship, Source Type = Contracts, valid P + S contracts and Quantity, when imported, then a new LS is created with `intPurchaseSale = 3` and both contract details on the order line.
- [ ] Given Transaction Type = Drop Ship but missing Sales Contract Number, when imported, then row fails with VR-02 and no load is created.
- [ ] Given the same Load # on two rows with different Container Number, when imported, then one LS is created with summed quantity and two containers.

### 11.2 Drop Ship — Allocations

- [ ] Given Transaction Type = Drop Ship, Source Type = Allocations, valid Allocation Reference and Quantity, when imported, then LS is created with allocation-linked P + S details.
- [ ] Given allocation qty exceeded, when imported, then row fails with clear message.

### 11.3 Backward compatibility

- [ ] Given CSV with no Transaction Type (legacy file), when imported, then Inbound load is created exactly as today.
- [ ] Given CSV with Transaction Type = Inbound, when imported, then behavior matches current import.

### 11.4 Template & UX

- [ ] Template downloaded from UI includes new columns and a readme sheet or header comment documenting required fields by type.
- [ ] Import Result grid shows Transaction Type and Source Type for each row.

---

## 12. Technical Notes (for Engineering)

| Area | Current | Proposed |
|------|---------|----------|
| Backend | `ShipmentLoadBl.ImportLoadSchedule` | Map Transaction Type / Source Type; branch create logic |
| Model | `ImportLoadData` | Add sales contract + allocation + P/S reference fields |
| Template | `GetImportLoadTemplate` | Append new columns; version file name |
| UI | `ImportFromCsvViewController` | Extend result store fields if needed |
| Reuse | `AddLoad` | Prefer reusing existing save path after building `tblLGLoad` graph |
| Tests | None for drop ship import | Add API/integration tests for P0 scenarios |

**Key files:**

- `ShipmentLoadBl.cs` — `ImportLoadSchedule`, `GetImportLoadTemplate`, `AddLoad`
- `ImportFromCsvViewController.js` — import UI
- `ShipmentScheduleViewModel.js` — authoritative UI labels / enums

---

## 13. Phased Delivery

| Phase | Scope | Outcome |
|-------|-------|---------|
| **Phase 0** | Document as-is gap; fix template/help text to state "Inbound only" until Phase 1 ships | Stop user confusion |
| **Phase 1 (MVP)** | Drop Ship + Contracts source; new sales columns; honor Transaction/Source Type | Bulk drop ship from P+S contracts |
| **Phase 2** | Drop Ship + Allocations source; P/S customer reference columns | Parity with Generate Load |
| **Phase 3** | Optional: Generate-multiple-loads pattern (Units per load × Number of loads) | High-volume planning |

---

## 14. Success Metrics

| Metric | Target (90 days post-release) |
|--------|-------------------------------|
| Drop ship LS created via import | ≥ 30% of drop ship LS volume (where CSV source exists) |
| Wrong transaction type incidents (Inbound created instead of Drop Ship) | 0 for import path |
| Average time to create 20 drop ship LS | Reduce by ≥ 50% vs manual |
| Import row failure rate due to ambiguous errors | < 10% of failed rows require support ticket |

---

## 15. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Users run old templates without new columns | Template versioning + validation messages; Phase 0 doc update |
| P + S contract pairing invalid in CSV | Strict validation against open contract views |
| Divergence from manual save rules | Reuse `AddLoad` / same SPs as UI |
| Performance on large files | Keep row-by-row processing; batch limit documented (e.g. 5,000 rows) |

---

## 16. Open Questions

1. Should **Shipping Instructions** drop ship be importable in v1, or **Shipment** only?
2. Exact match key for **Allocation Reference** — allocation number, external ref, or both?
3. Should import allow **partial qty** split across multiple LS with same contract pair?
4. Is **Convert to Drop Ship** on existing Inbound LS in scope for import update (currently out of scope)?
5. Do WaMa customers need a separate legacy column mapping sheet?

---

## 17. Appendix A — UI Reference (Manual Drop Ship Today)

Manual creation paths not replaced by import:

| Path | Key UI fields |
|------|----------------|
| **New → Drop Ship** | Type = Drop Ship; Source Type = Contracts or Allocations; Add Orders |
| **Generate Load** | Transaction Type = Drop Ship; Allocation Reference; Trans. Used By; P Ship From; S Ship To; Units Per Load; Number of Loads |

---

## 18. Appendix B — As-Is Import Template Header (v1)

```
Load #,Date,Shipment Type,Transaction Type,Source Type,Freight Terms,
Transport Mode,Weight UOM,Trans. Used By,Purchase Contract Number,Purchase Contract Seq.,
Container Number,Marks,Lot No.,Seal No.,Container Comments,Quantity,Quantity UOM,Gross,Tare,
Net,Loading Port,Destination Port,BL Number,BL Date,Destination City,MV Name,MV Voyage No.,
Shipping Line,Service Contract No.,Owner,Shipping Mode,Forwarding Agent,Container Type,
No. of Containers,ETA POL,ETS POL,ETA POD,General Comments
```

**Note:** In v1 code, Transaction Type and Source Type are **not honored on create**.

---

*End of document*
