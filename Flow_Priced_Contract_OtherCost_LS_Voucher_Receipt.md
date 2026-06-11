# Flow: Priced Purchase Contract with Other Cost → Inbound Load Shipment → Voucher → Inventory Receipt

**Document Version:** 1.0  
**Date:** February 12, 2025  
**Scope:** FOB Origin flow – Voucher created before physical receipt  

---

## Overview

This document defines the process flow when a user creates:
1. **Priced Purchase Contract with Other Cost** (Contract + Contract Costs)
2. **Inbound Load Shipment** (from contract)
3. **Voucher** (from LS payables – before receipt)
4. **Inventory Receipt** (when goods physically arrive)

**Note:** This flow applies to **FOB Origin** shipments. For FOB Destination, voucher is typically created from the receipt.

---

## End-to-End Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 1: PRICED PURCHASE CONTRACT WITH OTHER COST                          │
└─────────────────────────────────────────────────────────────────────────────┘

  Step 1.1: Create Contract           Step 1.2: Add Other Costs
  ┌──────────────────────┐            ┌──────────────────────┐
  │  Contracts Module     │            │  Contract Costs       │
  │  - Vendor, Item, Qty  │ ────────► │  tblCTContractCost    │
  │  - Pricing (1 or 2)   │            │  - Freight, Insurance │
  │  - Location, Terms    │            │  - Per Unit or Amount │
  └──────────────────────┘            │  - ysnAccrue, ysnInv  │
                                      └──────────────────────┘
                                              │
                    ★ CHECKPOINT 1 ★
                    Contract + costs ready
                                              │
┌─────────────────────────────────────────────┴────────────────────────────────┐
│  PHASE 2: INBOUND LOAD SHIPMENT                                              │
└──────────────────────────────────────────────────────────────────────────────┘

  Step 2.1: Create LS from Contract
  ┌──────────────────────┐
  │  Load Schedule        │
  │  - Link to contract   │
  │  - Contract costs →   │
  │    tblLGLoadCost      │
  └──────────┬────────────┘
             │
  Step 2.2: Complete LS Details
  - Weights, containers, costs
             │
  Step 2.3: LS Post (FOB Origin)
  uspLGPostLoadSchedule
  → uspLGPostInTransitCosting
  → uspLGProcessPayables
             │
                    ★ CHECKPOINT 2 ★
                    LS posted, payables created
                                              │
┌─────────────────────────────────────────────┴────────────────────────────────┐
│  PHASE 3: VOUCHER                                                            │
└──────────────────────────────────────────────────────────────────────────────┘

  Step 3.1: Create Voucher from LS
  uspLGCreateVoucher
  - Main items: uspLGCreateVoucher
  - Other charges: uspLGCreateVoucherForOtherCharges
             │
  Step 3.2: Post Voucher
             │
                    ★ CHECKPOINT 3 ★
                    Voucher created and posted
                                              │
┌─────────────────────────────────────────────┴────────────────────────────────┐
│  PHASE 4: INVENTORY RECEIPT                                                 │
└──────────────────────────────────────────────────────────────────────────────┘

  Step 4.1: Create Receipt from LS
  - Add from Inbound Shipment
  - Link to load (intSourceId, intSourceType=2)
             │
  Step 4.2: Enter Received Qty/Weights
             │
  Step 4.3: Post Receipt
  uspICPostInventoryReceipt
             │
                    ★ CHECKPOINT 4 ★
                    Receipt posted, inventory updated
```

---

## PHASE 1: Priced Purchase Contract with Other Cost

### Step 1.1: Create Purchase Contract

**Location:** `Contracts → Purchase Contracts`

| Action | Details |
|--------|---------|
| Create contract | New purchase contract with vendor |
| Set pricing type | `intPricingTypeId` = 1 (Outright) or 2 (Basis) |
| Define terms | Item, quantity, location, delivery terms, freight terms |
| **FOB** | Set to **Origin** for this flow (voucher before receipt) |

### Step 1.2: Add Other Costs (Contract Costs)

**Location:** `Contracts → Purchase Contract → Costs` tab

| Action | Details |
|--------|---------|
| Add costs | `tblCTContractCost` – freight, insurance, handling, etc. |
| Cost method | Per Unit or Amount |
| Vendor | Assign vendor for each cost |
| Flags | `ysnAccrue`, `ysnInventoryCost`, `ysnMTM` |

**Key Fields:**
- `intContractDetailId` – links to contract detail
- `intItemId` – other charge item
- `strCostMethod` – 'Per Unit' or 'Amount'
- `dblRate` – rate or amount
- `ysnInventoryCost` – 1 = landed cost, 0 = expense only
- `ysnAccrue` – 1 = create payable at LS Post

---

### Checkpoint 1: Contract Ready for LS

| # | Checkpoint | Validation | Pass Criteria |
|---|------------|------------|---------------|
| CP1.1 | Contract exists | `tblCTContractHeader` | `intContractHeaderId` > 0 |
| CP1.2 | Contract has details | `tblCTContractDetail` | At least one detail with `dblBalance` > 0 |
| CP1.3 | Basis: Fully priced | `fnCTGetSeqPriceFixationInfo` | `dblLotsFixed = dblTotalLots` (if basis) |
| CP1.4 | Other costs valid | `tblCTContractCost` | Vendor, Item, Rate defined |
| CP1.5 | Freight terms | `intFreightTermId` | FOB Origin for voucher-before-receipt flow |

---

## PHASE 2: Inbound Load Shipment

### Step 2.1: Create Load Schedule from Contract

**Location:** `Logistics → Load Schedule`

| Action | Details |
|--------|---------|
| Create LS | New inbound load (`intPurchaseSale = 1`) |
| Link contract | Select purchase contract → `intPContractDetailId` |
| Contract costs | Copied to `tblLGLoadCost` from `tblCTContractCost` |

**Data Flow:**
- `tblCTContractCost` → `tblLGLoadCost` (on LS create/save)
- Load cost fields: `intItemId`, `intVendorId`, `strCostMethod`, `dblRate`, `ysnAccrue`, `ysnInventoryCost`

### Step 2.2: Complete LS Details

| Action | Details |
|--------|---------|
| Orders tab | Quantity, weights (Gross, Tare, Net) |
| Containers tab | Container info if containerized |
| Costs tab | Review/adjust other charges from contract |
| Freight terms | Must be FOB Origin |

### Step 2.3: Post Load Schedule

**Procedure:** `uspLGPostLoadSchedule` → `uspLGPostInTransitCosting` (FOB Origin)

| Sub-Step | Procedure | Activity |
|----------|------------|----------|
| 7.1 | Price/cost calc | Update unit price, validate pricing |
| 7.2 | Build items | Build `@ItemsToPost` for in-transit |
| 7.3 | Post in-transit | `uspICPostInTransitCosting` – inventory txns, GL |
| 7.4 | Inventoried other charges | Post value adjustments to in-transit |
| 7.5 | Other charges | `uspLGPostOtherCharges` – expense + AP clearing |
| 7.6 | Book GL | `uspGLBookEntries` |
| 7.7 | AP Clearing | `uspAPClearing` – create clearing entries |
| 10 | Process payables | `uspLGProcessPayables` – create `tblAPVoucherPayable` |

---

### Checkpoint 2: LS Posted Successfully

| # | Checkpoint | Validation | Pass Criteria |
|---|------------|------------|---------------|
| CP2.1 | LS posted | `tblLGLoad.ysnPosted` | = 1 |
| CP2.2 | Status | `intShipmentStatus` | = 3 (In-Transit Inbound) |
| CP2.3 | Payables created | `tblAPVoucherPayable` | Records for load items + other charges |
| CP2.4 | In-transit inventory | `tblICInventoryTransaction` | Type 22 (Inbound Shipment) |
| CP2.5 | AP Clearing | `tblAPClearing` | Entries for vendor |

---

## PHASE 3: Voucher

### Step 3.1: Create Voucher from LS

**Location:** `Logistics → Load Schedule → Costing` or `AP → Create Voucher from Payables`

| Procedure | Purpose |
|-----------|---------|
| `uspLGCreateVoucher` | Main contract items from load detail |
| `uspLGCreateVoucherForOtherCharges` | Other charges from `tblLGLoadCost` |

**Creates:**
- `tblAPBill` (voucher header)
- `tblAPBillDetail` (voucher lines)
- Links to `intLoadId`, `intLoadDetailId`, `intContractCostId`

### Step 3.2: Post Voucher

| Action | Details |
|--------|---------|
| Post | AP → Post Voucher |
| GL | `uspGLBookEntries` – final GL entries |
| AP Clearing | Offsets clearing, updates vendor balance |

---

### Checkpoint 3: Voucher Created Successfully

| # | Checkpoint | Validation | Pass Criteria |
|---|------------|------------|---------------|
| CP3.1 | Bill created | `tblAPBill` | `intBillId` > 0 |
| CP3.2 | Main items | `tblAPBillDetail` | Lines from load detail |
| CP3.3 | Other charges | `tblAPBillDetail` | Lines from load cost (`intContractCostId`) |
| CP3.4 | Contract linkage | `intContractHeaderId`, `intContractDetailId` | Populated |
| CP3.5 | Basis: Fully priced | Before create | Error if not: "Contract No. X/Y is not fully priced" |

---

## PHASE 4: Inventory Receipt

### Step 4.1: Create Receipt from LS

**Location:** `Inventory → Inventory Receipt → Add from Inbound Shipment`

| Action | Details |
|--------|---------|
| Source | Select posted load schedule |
| Creates | `tblICInventoryReceipt` with `intSourceType = 2`, `intSourceId` = load detail |
| Lines | `tblICInventoryReceiptItem` from load detail |

### Step 4.2: Enter Received Quantities and Weights

| Action | Details |
|--------|---------|
| Location | Set `intLocationId`, `intSubLocationId` |
| Quantities | Enter `dblReceived` per line |
| Weights | Gross, Tare, Net if applicable |
| Lots | Assign lot numbers if lot-tracked |

### Step 4.3: Post Receipt

**Procedure:** `uspICPostInventoryReceipt`

| Activity | Details |
|----------|---------|
| Validate | `uspICBeforePostValidateInventoryReceipt` (basis pricing) |
| Post | Create inventory transactions, move from in-transit to on-hand |
| GL | Inventory asset, offset in-transit |
| Lots | Create/update lot records |

---

### Checkpoint 4: Receipt Posted Successfully

| # | Checkpoint | Validation | Pass Criteria |
|---|------------|------------|---------------|
| CP4.1 | Receipt posted | `tblICInventoryReceipt.ysnPosted` | = 1 |
| CP4.2 | Inventory updated | `tblICItemLocation` | On-hand increased, in-transit decreased |
| CP4.3 | Lots created | `tblICLot` | If lot-tracked |
| CP4.4 | Basis: Fully priced | Before post | Blocked if `ysnPriceFixWarningInReceipt = 1` |

---

## Step-by-Step Summary Table

| Phase | Step | Location | Key Procedure |
|-------|------|----------|---------------|
| 1 | 1.1 Create contract | Contracts | - |
| 1 | 1.2 Add other costs | Contract Costs tab | - |
| 2 | 2.1 Create LS | Logistics | Link to contract |
| 2 | 2.2 Complete LS | LS screen | Weights, costs |
| 2 | 2.3 Post LS | LS → Post | `uspLGPostLoadSchedule` |
| 3 | 3.1 Create voucher | LS Costing / AP | `uspLGCreateVoucher`, `uspLGCreateVoucherForOtherCharges` |
| 3 | 3.2 Post voucher | AP | `uspGLBookEntries` |
| 4 | 4.1 Create receipt | Inventory Receipt | Add from LS |
| 4 | 4.2 Enter received | Receipt screen | Qty, weights |
| 4 | 4.3 Post receipt | Receipt → Post | `uspICPostInventoryReceipt` |

---

## Key Tables and Linkages

| Table | Purpose |
|-------|---------|
| `tblCTContractHeader` | Purchase contract |
| `tblCTContractDetail` | Contract line items |
| `tblCTContractCost` | Contract other costs |
| `tblLGLoad` | Load shipment header |
| `tblLGLoadDetail` | Load line items (→ contract detail) |
| `tblLGLoadCost` | Load other costs (← contract cost) |
| `tblAPVoucherPayable` | Pending payables from LS |
| `tblAPBill` | Voucher (created from payables) |
| `tblAPBillDetail` | Voucher lines |
| `tblICInventoryReceipt` | Receipt header |
| `tblICInventoryReceiptItem` | Receipt lines (→ load detail) |

---

## Critical Validations

| Stage | Validation | Error / Block |
|-------|------------|---------------|
| Contract | Basis not fully priced | Block receipt post; block voucher create |
| LS Post | Unpriced contract | "One or more contracts is not yet priced" |
| LS Post | Missing other charge vendor | "Vendor for {Item} is required to accrue" |
| Voucher | AP account not configured | "Please configure AP Account for company location" |
| Receipt | Basis not priced | Block post if `ysnPriceFixWarningInReceipt = 1` |

---

## Stored Procedures Reference

| Procedure | Purpose |
|-----------|---------|
| `uspLGPostLoadSchedule` | Main LS post entry |
| `uspLGPostInTransitCosting` | In-transit inventory, GL, other charges |
| `uspLGProcessPayables` | Create voucher payables from LS |
| `uspLGCreateVoucher` | Create voucher for main items |
| `uspLGCreateVoucherForOtherCharges` | Create voucher for other charges |
| `uspICPostInventoryReceipt` | Post receipt |
| `uspICBeforePostValidateInventoryReceipt` | Validate basis pricing before receipt post |
