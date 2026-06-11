# Product Requirements Document (PRD)

## Outbound Pickup After Free Date — Extended Days Tracking, Billing Control & Report

| Field | Value |
|-------|-------|
| **Document ID** | PRD-LG-OB-PICKUP-EXT-001 |
| **Module** | Logistics — Outbound Shipment, Warehouse, Delivery, AR |
| **Status** | Draft |
| **Version** | 1.0 |
| **Date** | 2026-05-19 |
| **Author** | Product / Logistics |
| **Related systems** | Contract Management, Warehouse Rate Matrix, AP, AR, Reporting |

---

## 1. Executive Summary

When a **customer picks up goods after the allowed free period**, the business must:

1. **Maintain** key dates (goods release, free date, delivery date, pickup date).
2. **Calculate** the number of **extended days** beyond the maximum allowed pickup date.
3. **Ensure** related warehouse/storage charges are **captured** and **recharged to the customer** (billed on AR).
4. Provide a **control report** so operations and finance can see late pickups, expected charges, captured charges, and billing status.

Today, related date fields exist in multiple places (Load Schedule warehouse tab, load detail pickup window, Delivery module, Shipping Instruction) but there is **no single business rule** that defines **Goods Release Date** as the outbound post date, **no standardized extended-days calculation**, and **no reconciliation report** linking late pickup → charges → customer invoice.

---

## 2. Problem Statement

### 2.1 Business pain

| Pain | Impact |
|------|--------|
| Customer pickup occurs **after Last Free Date** or after **goods release** | Demurrage / storage / handling charges apply but are missed or billed late |
| **Goods release date** is not consistently defined in the system | Free-period math differs between warehouse, delivery, and finance |
| Pickup, delivery, and free dates live on **different screens/tables** | Data entry gaps; hard to audit |
| No report ties **extended days** to **warehouse charges** and **AR recharge** | Revenue leakage; manual spreadsheet control |
| Warehouse Rate Matrix and Storage Costs exist but are not driven by **late pickup days** | Manual recalculation; inconsistent customer billing |

### 2.2 Requirement statement (source)

> If customer picks up goods after free date or goods release date:
>
> - **Goods release date** is the **posting date of the outbound shipment**.
> - **Delivery date**, **pick up date**, and **free date** should be maintained.
> - System must calculate **number of days extended** from **max pickup date**.
> - A **report** must control that extra-day-related charges have been **captured** and **billed (recharged to customer)**.

### 2.3 Current state (as-is in i21 Logistics)

| Concept | Existing storage | Gap |
|---------|------------------|-----|
| Outbound post date | `tblLGLoad.dtmPostedDate` (set on post via `uspLGPostLoadSchedule`) | Not labeled or used as **Goods Release Date** |
| Last free date | `tblLGLoadWarehouse.dtmLastFreeDate`, `tblLGShipment.dtmLastFreeDate` | Not tied to outbound post date rule |
| Pickup date | `tblLGLoadWarehouse.dtmPickupDate`, `tblLGLoadDetail.dtmPickUpFrom` / `dtmPickUpTo`, Delivery / Shipment fields | Multiple sources; no “actual pickup” standard for extension calc |
| Delivery date | `tblLGLoad.dtmDeliveredDate`, `tblLGLoadWarehouse.dtmDeliveryDate`, `tblLGDeliveryHeader.dtmDeliveryDate` | Not enforced as required for late-pickup workflow |
| Free time | `tblLGDeliveryHeader.dtmFreeTime`, `tblICInventoryShipment.dtmFreeTime` | Separate modules; not unified with LS warehouse tab |
| Warehouse charging | `tblLGLoadWarehouseServices`, `tblLGLoadStorageCosts`, `tblLGWarehouseRateMatrixDetail` | Manual; no auto extended-days qty |
| Customer recharge | AR Invoice from outbound LS / warehouse services | No visibility report for “captured vs billed” |

**Relevant UI today:** Logistics → Load / Shipment Schedules (Outbound) → **Warehouse** tab (`dtmPickupDate`, `dtmDeliveryDate`, `dtmLastFreeDate`), **Pick Up / Delivery Dates** grid on load detail, **Storage Costs** tab (outbound), **Costs / Warehouse Services**.

---

## 3. Goals & Non-Goals

### 3.1 Goals

1. Define and persist **Goods Release Date** = **outbound LS posted date** (`dtmPostedDate`).
2. Require maintenance of **Free Date**, **Delivery Date**, and **Pickup Date** on the standard outbound workflow path.
3. Calculate **Max Pickup Date** and **Extended Days** when actual pickup is after the allowed window.
4. Drive or suggest **extended-day charges** from Warehouse Rate Matrix / configured charge item(s).
5. Provide a **control report** showing extended days, expected charge, captured charge (warehouse/AP), and **AR recharge / invoice** status.
6. Support audit: who changed dates, when charges were created, when customer was billed.

### 3.2 Non-Goals (v1)

- Automated dunning or customer portal notifications.
- Carrier demurrage claim filing to third parties (only internal recharge tracking).
- Inbound shipment free-time logic (unless same date fields reused later).
- Full rewrite of Warehouse Rate Matrix engine (extend existing calculation hooks).
- Mobile POD capture / GPS proof of pickup.

---

## 4. Stakeholders & Users

| Role | Need |
|------|------|
| **Warehouse / Logistics Coordinator** | Enter/maintain pickup, delivery, free dates; see extended days |
| **Customer Service** | Explain late pickup charges to customers |
| **Finance / AR** | Recharge customer; confirm invoice matches extended days |
| **Finance / AP** | Match vendor warehouse invoice to extended-day charges |
| **Operations Manager** | Monitor unbilled late pickups via report |
| **Implementation / Support** | Clear rules, one report, configurable free-day source |

---

## 5. Definitions & Business Rules

### 5.1 Date definitions

| Term | Definition | System source (proposed) |
|------|------------|---------------------------|
| **Goods Release Date** | Date goods are released to customer for pickup | **`tblLGLoad.dtmPostedDate`** when `intPurchaseSale = 2` (Outbound) and `ysnPosted = 1`. Read-only; set at post. |
| **Free Date (Last Free Date)** | Last calendar day before storage/demurrage charges begin | `tblLGLoadWarehouse.dtmLastFreeDate` (primary). May be **derived** if blank: see FR-20. |
| **Max Pickup Date** | Last day customer may pick up without extended-day charges | `MAX(Free Date, Pick Up To)` where Pick Up To = `tblLGLoadDetail.dtmPickUpTo` (header-level or detail-level rule per FR-21). |
| **Delivery Date** | Date goods were delivered to warehouse / availability point | `tblLGLoadWarehouse.dtmDeliveryDate` (primary); fallback `tblLGLoad.dtmDeliveredDate`. |
| **Pickup Date (Actual)** | Date customer actually picked up goods | `tblLGLoadWarehouse.dtmPickupDate` (primary). Required when closing pickup workflow. |
| **Extended Days** | Calendar days late beyond Max Pickup Date | `DATEDIFF(day, Max Pickup Date, Actual Pickup Date)` if Actual Pickup Date > Max Pickup Date; else `0`. |

### 5.2 Charge definitions

| Term | Definition |
|------|------------|
| **Expected Extended-Day Charge** | Extended Days × rate from Warehouse Rate Matrix (or contract free-day rule) × qty basis (MT, container, etc.) |
| **Captured Charge** | Charge recorded on LS — `tblLGLoadWarehouseServices` and/or `tblLGLoadStorageCosts`, or AP voucher linked to load |
| **Billed to Customer** | AR invoice line linked to load / warehouse service / storage cost with recharge flag |

### 5.3 Trigger condition

Extended-day logic applies when:

```
Actual Pickup Date > Max Pickup Date
```

Also flag when:

```
Actual Pickup Date > Free Date
OR Actual Pickup Date > Goods Release Date + Allowed Free Days
```

(for reporting visibility even if Max Pickup Date differs).

---

## 6. User Stories

| ID | Story | Priority |
|----|-------|----------|
| US-01 | As a warehouse user, when an **outbound LS is posted**, I want **Goods Release Date** auto-set to the **post date** so free-period calculations have a consistent start. | P0 |
| US-02 | As a warehouse user, I want to maintain **Delivery Date**, **Last Free Date**, and **Pickup Date** on the outbound LS warehouse tab so late pickups can be identified. | P0 |
| US-03 | As a logistics user, I want the system to **calculate Extended Days** when pickup is after Max Pickup Date so I do not use spreadsheets. | P0 |
| US-04 | As a finance user, I want **expected extended-day charges** proposed from the **Warehouse Rate Matrix** so warehouse costs are not under-billed. | P0 |
| US-05 | As a finance user, I want a **report** showing extended days, captured charges, and **AR recharge status** per load/container/customer. | P0 |
| US-06 | As a logistics user, I want a **warning** if Pickup Date is entered without Delivery Date or Free Date so data is complete before billing. | P1 |
| US-07 | As a finance user, I want to filter the report for **extended days with no AR invoice** to chase unbilled recharges. | P1 |
| US-08 | As an auditor, I want date and charge changes logged so I can trace disputes. | P1 |

---

## 7. Functional Requirements

### 7.1 Goods Release Date (outbound post)

| FR-ID | Requirement |
|-------|-------------|
| FR-01 | On **successful post** of Outbound Load Schedule (`intPurchaseSale = 2`), system MUST set **Goods Release Date** = post date. |
| FR-02 | Implementation: persist as `tblLGLoad.dtmPostedDate` (existing). UI MUST display label **Goods Release Date** on Outbound LS (read-only after post). |
| FR-03 | On **unpost**, Goods Release Date MUST clear (existing `dtmPostedDate` behavior). Extended-day charges linked to post MUST be blocked or flagged (see FR-50). |
| FR-04 | Goods Release Date MUST NOT be user-editable after post (only unpost/re-post changes it). |

### 7.2 Maintain delivery, free, and pickup dates

| FR-ID | Requirement |
|-------|-------------|
| FR-10 | Outbound LS **Warehouse** tab MUST expose and persist: **Delivery Date**, **Last Free Date**, **Pickup Date** (`tblLGLoadWarehouse`). |
| FR-11 | **Pick Up / Delivery Dates** grid on load detail (`dtmPickUpFrom`, `dtmPickUpTo`) MUST remain supported; system MUST document precedence vs warehouse dates (FR-21). |
| FR-12 | When **Pickup Date** is saved and LS is posted, system MUST validate: **Delivery Date** and **Last Free Date** (or derivable free days) are present — else warning (P1) or error (configurable, P0 for strict sites). |
| FR-13 | **Delivery module** (`tblLGDeliveryHeader.dtmFreeTime`, `dtmDeliveryDate`) SHOULD sync or drill-down to LS warehouse dates (phase 2 if not in v1). |
| FR-14 | Dates MUST be visible on Load Schedule search/list columns: Goods Release Date, Last Free Date, Pickup Date, Extended Days (computed). |

### 7.3 Free days & Max Pickup Date

| FR-ID | Requirement |
|-------|-------------|
| FR-20 | If **Last Free Date** is blank, system MAY derive it as: `Goods Release Date + Free Days Allowance` where Free Days Allowance comes from (priority order): (1) Sales contract `intClaimValidTill` / weight-grade free days, (2) Warehouse Rate Matrix header rule, (3) company preference default. |
| FR-21 | **Max Pickup Date** = `MAX(Last Free Date, Pick Up To)`. If multiple load details, use **latest** `dtmPickUpTo` on outbound lines (configurable: earliest vs latest — default **latest**). |
| FR-22 | System MUST store computed **Max Pickup Date** and **Extended Days** (persisted or view-computed; persisted recommended for reporting performance). |
| FR-23 | Extended Days formula: calendar days; **exclude** Goods Release Date from count if company preference “start counting day after release” is enabled (configurable). |

### 7.4 Extended-day charges — capture

| FR-ID | Requirement |
|-------|-------------|
| FR-30 | When Extended Days > 0, system MUST calculate **Expected Charge Amount** using linked `tblLGWarehouseRateMatrixHeader` on `tblLGLoadWarehouse.intWarehouseRateMatrixHeaderId`. |
| FR-31 | Rate line MUST be identifiable in Warehouse Rate Matrix (new **Activity** category e.g. `Extended Storage` / `Late Pickup` with `intCalculateQty` = days or manual entry). |
| FR-32 | System MUST offer **Generate Extended-Day Charges** action on Warehouse tab (or auto on Pickup Date save) creating/updating `tblLGLoadWarehouseServices` rows. |
| FR-33 | Generated charge MUST include: Extended Days as qty (or days basis), rate from matrix, vendor = warehouse, **recharge to customer** flag (new or reuse storage cost recharge pattern). |
| FR-34 | If charge already exists for same load + activity + period, system MUST **update** qty/amount, not duplicate (idempotent). |
| FR-35 | Negative or zero Extended Days MUST NOT create charges. |

### 7.5 Customer recharge — bill

| FR-ID | Requirement |
|-------|-------------|
| FR-40 | Extended-day charges MUST be eligible for **AR recharge** using existing outbound invoice / warehouse billing path (same as Storage Costs / Warehouse Services billing). |
| FR-41 | Report MUST show **Billed Amount** and **Invoice #** when AR invoice line exists and links to load warehouse service or storage cost. |
| FR-42 | Variance columns: **Expected vs Captured**, **Captured vs Billed** (amount and days). |
| FR-43 | Finance MUST be able to mark row **Waived** / **Disputed** with reason (optional v1.1). |

### 7.6 Validations & messages

| VR-ID | Condition | Message (user-facing) |
|-------|-----------|------------------------|
| VR-01 | Post outbound LS | *(Info)* Goods Release Date set to {date}. |
| VR-02 | Pickup Date < Delivery Date | Pickup Date cannot be earlier than Delivery Date. |
| VR-03 | Pickup Date blank but Extended Days report run | Pickup Date is required to calculate extended days. |
| VR-04 | Extended Days > 0, no warehouse rate matrix | Warehouse Rate Matrix is not assigned. Cannot calculate extended-day charges. |
| VR-05 | Extended Days > 0, no charge item on matrix line | Extended-day charge item is not configured on Warehouse Rate Matrix. |
| VR-06 | Generate charge on unposted outbound LS | Load must be posted before generating extended-day charges. |
| VR-07 | Unpost LS with billed extended-day AR invoice | Cannot unpost. AR invoice {number} exists for extended-day charges. |

### 7.7 Control report

| FR-ID | Requirement |
|-------|-------------|
| FR-50 | New report: **Outbound Late Pickup & Extended Days Control** (name configurable). |
| FR-51 | **Entry menu:** Logistics → Reports (or Reports → Logistics). |
| FR-52 | **Grain:** one row per Outbound LS + Warehouse delivery notice (`tblLGLoadWarehouse`), optional container expand. |
| FR-53 | **Filters:** Customer, Contract, Load #, Date range (Goods Release / Pickup / Delivery), Extended Days > 0 only, Not billed only, Commodity, Location, Warehouse. |
| FR-54 | **Columns (minimum):** |

| Column | Source / logic |
|--------|----------------|
| Load # | `tblLGLoad.strLoadNumber` |
| Customer | Sales contract customer |
| Sales Contract # / Seq | `tblLGLoadDetail` sales side |
| Goods Release Date | `tblLGLoad.dtmPostedDate` |
| Delivery Date | `tblLGLoadWarehouse.dtmDeliveryDate` |
| Last Free Date | `tblLGLoadWarehouse.dtmLastFreeDate` |
| Pick Up From / To | `tblLGLoadDetail.dtmPickUpFrom` / `dtmPickUpTo` |
| Max Pickup Date | Computed (FR-21) |
| Actual Pickup Date | `tblLGLoadWarehouse.dtmPickupDate` |
| Extended Days | Computed (FR-22) |
| Free Days Allowance | Contract / matrix / derived |
| Expected Charge | Matrix calc (FR-30) |
| Captured Charge | Sum warehouse services + storage costs for extended-day activity |
| Captured Charge Doc # | Voucher / internal ref if AP |
| Billed to Customer | AR invoice amount |
| AR Invoice # | `tblARInvoice.strInvoiceNumber` |
| Billing Status | `Not Applicable` / `Pending Capture` / `Captured Not Billed` / `Billed` / `Variance` |
| Variance (Days) | Extended Days − billed days basis |
| Variance (Amount) | Expected − Billed |

| FR-ID | Requirement |
|-------|-------------|
| FR-55 | Report MUST support export (Excel/CSV) and server-side paging for large datasets. |
| FR-56 | Report view: `vyuLGOutboundLatePickupControl` (proposed) backed by SQL view + stored procedure for aggregates. |
| FR-57 | **Billing Status** rules: |

| Status | Rule |
|--------|------|
| Not Applicable | Extended Days = 0 |
| Pending Capture | Extended Days > 0 and Captured Charge = 0 |
| Captured Not Billed | Captured Charge > 0 and AR Invoice = null |
| Billed | AR Invoice exists and Billed ≥ Expected (tolerance configurable) |
| Variance | Billed < Expected or days mismatch beyond tolerance |

---

## 8. Process Flow

### 8.1 Happy path

```mermaid
flowchart TD
    A[Create Outbound LS from sales contract / allocation] --> B[Complete warehouse + order details]
    B --> C[Post Outbound LS]
    C --> D[Goods Release Date = Post Date]
    D --> E[Enter Delivery Date + Last Free Date]
    E --> F[Customer picks up — enter Pickup Date]
    F --> G{Pickup Date > Max Pickup Date?}
    G -->|No| H[Extended Days = 0 — report: Not Applicable]
    G -->|Yes| I[Calculate Extended Days]
    I --> J[Generate warehouse extended-day charges]
    J --> K[Capture on LS Warehouse Services / Storage Costs]
    K --> L[Create AR invoice — recharge customer]
    L --> M[Report: Billed]
```

### 8.2 Control report usage

```mermaid
flowchart LR
    R[Run Late Pickup Control Report] --> F1[Filter: Extended Days > 0]
    F1 --> F2[Filter: Billing Status = Captured Not Billed]
    F2 --> A1[Finance creates AR invoice]
    A1 --> R2[Re-run report to confirm Billed]
```

---

## 9. Data Model Changes (proposed)

### 9.1 Option A — Minimal (v1 recommended)

No new tables. Add computed/persisted fields:

| Object | Change |
|--------|--------|
| `tblLGLoadWarehouse` | Add `dtmMaxPickupDate`, `intExtendedDays`, `dblExpectedExtendedCharge` (nullable, updated on pickup save) |
| `tblLGCompanyPreference` | Add `intDefaultFreeDaysAfterRelease`, `ysnExtendedDaysExcludeReleaseDate`, `dblExtendedDayBillingTolerancePct` |
| `vyuLGOutboundLatePickupControl` | New view for report |
| UI labels | Rename/display `dtmPostedDate` as **Goods Release Date** for outbound |

### 9.2 Option B — Audit extension (v1.1)

| Object | Change |
|--------|--------|
| `tblLGLoadWarehouseDateAudit` | Audit trail for date changes (field, old, new, user, timestamp) |
| `tblLGLoadExtendedDayChargeLink` | Link warehouse service row ↔ expected days ↔ AR invoice line |

---

## 10. UI / UX Requirements

| Screen | Change |
|--------|--------|
| **Load Schedule (Outbound)** — Warehouse tab | Show **Goods Release Date** (read-only, from post). Highlight **Extended Days** when > 0. Button: **Calculate / Generate Extended-Day Charges**. |
| **Load Schedule** — Pick Up / Delivery Dates grid | Tooltip: Pick Up To feeds Max Pickup Date. |
| **Load Schedule** — Storage Costs / Warehouse Services | Show link to extended-day generated lines. |
| **Shipment Schedule Search** | Columns: Goods Release Date, Last Free Date, Pickup Date, Extended Days, Billing Status. |
| **Reports** | New Late Pickup Control report with filters above. |

---

## 11. Integration Points

| System | Interaction |
|--------|-------------|
| **Post Load** (`uspLGPostLoadSchedule`) | Sets `dtmPostedDate` → Goods Release Date |
| **Warehouse Rate Matrix** | Extended-day rate line; optional free-days in header/comments |
| **Sales Contract** | `intClaimValidTill` / weight grade — free days (existing pattern in `uspLGGetDeliveryOrderReport`) |
| **AP** | Warehouse vendor voucher for captured cost (existing warehouse voucher flow) |
| **AR** | Customer invoice recharge from warehouse services / storage costs |
| **Audit** | Standard LS audit + optional date audit table |

---

## 12. Acceptance Criteria

| # | Criteria |
|---|----------|
| AC-01 | Posting outbound LS sets **Goods Release Date** equal to post date on screen and in DB. |
| AC-02 | User can save **Delivery Date**, **Last Free Date**, and **Pickup Date** on warehouse tab for posted outbound LS. |
| AC-03 | When Pickup Date > Max Pickup Date, **Extended Days** displays correctly (manual test: release 1-May, free 5-May, pickup 10-May → 5 extended days if max = 5-May). |
| AC-04 | **Generate Extended-Day Charges** creates exactly one charge row per load/activity; qty = Extended Days (or configured basis). |
| AC-05 | Control report lists the load with **Pending Capture** before charge, **Captured Not Billed** after charge, **Billed** after AR invoice. |
| AC-06 | Report filter **Not billed only** returns only rows with Extended Days > 0 and no AR invoice. |
| AC-07 | Unpost blocked when AR invoice exists for extended-day recharge (VR-07). |
| AC-08 | Outbound drop ship / inbound loads do not show Goods Release Date rule (scope = outbound only). |

---

## 13. Phased Delivery

### Phase 1 — MVP (P0)

- Goods Release Date display + rule on outbound post
- Date maintenance validations on warehouse tab
- Extended Days + Max Pickup Date calculation (persisted on warehouse row)
- Manual **Generate Extended-Day Charges** from matrix
- Control report (view + UI + export)

### Phase 2 — Enhancement (P1)

- Auto-generate charges on Pickup Date save
- Delivery module date sync
- Waived / Disputed status on report
- Email alert: “Captured Not Billed > N days”

### Phase 3 — Optional (P2)

- Contract-level default free days maintenance screen
- Container-level extended days
- API endpoint for report data (`GET /logistics/api/reports/outbound-late-pickup`)

---

## 14. Dependencies & Assumptions

| Item | Assumption |
|------|------------|
| Scope | **Outbound** Load Schedule (`intPurchaseSale = 2`) only |
| Goods Release Date | Always `dtmPostedDate` at post time (user cannot backdate in v1) |
| Primary date entry | **Warehouse** tab per delivery notice |
| Charge path | Reuse Warehouse Services + existing AR billing; no new GL module |
| Free days source | Contract `intClaimValidTill` is authoritative unless warehouse overrides Last Free Date manually |
| Calendar days | Extended days = calendar days unless company preference says business days (future) |

---

## 15. Risks & Open Questions

| # | Question | Proposed default |
|---|----------|------------------|
| OQ-01 | Is Max Pickup Date = Last Free Date or Pick Up To when both exist? | **MAX** of both |
| OQ-02 | Calendar vs business days for Extended Days? | **Calendar** in v1 |
| OQ-03 | Should extended-day charges auto-post AP accrual on LS post recap? | **No** — generate on pickup save |
| OQ-04 | Per-container vs per-load extended days? | **Per warehouse delivery notice** in v1 |
| OQ-05 | Which AR path bills customer (invoice from LS vs separate AR invoice)? | Same as existing **Storage Costs** recharge |
| OQ-06 | Backdated post date for Goods Release? | **Not in v1** — use actual post timestamp |

---

## 16. Success Metrics

| Metric | Target (6 months post go-live) |
|--------|--------------------------------|
| Late pickups with zero captured charge | < 5% of Extended Days > 0 rows |
| Late pickups captured but not billed > 30 days | < 10% |
| Manual spreadsheet tracking for extended days | Eliminated |
| Report adoption | Warehouse + AR run weekly |

---

## 17. Related Artifacts

| Artifact | Path / reference |
|----------|------------------|
| Outbound post | `uspLGPostLoadSchedule.sql` |
| Warehouse dates | `tblLGLoadWarehouse.sql` |
| Load detail pickup window | `tblLGLoadDetail.dtmPickUpFrom` / `dtmPickUpTo` |
| Delivery free time | `tblLGDeliveryHeader.dtmFreeTime` |
| Warehouse rate matrix | `tblLGWarehouseRateMatrixDetail.sql` |
| Delivery order report (free time expires) | `uspLGGetDeliveryOrderReport.sql` |
| LS UI warehouse columns | `ShipmentScheduleViewController.js` (Warehouse grid) |

---

## 18. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-19 | Product / Logistics | Initial draft |
