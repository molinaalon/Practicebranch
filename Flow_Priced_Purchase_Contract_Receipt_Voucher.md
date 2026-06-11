# Flow: Priced Purchase Contract → Inventory Receipt → Voucher

**Document Version:** 1.0  
**Date:** February 12, 2025  
**Scope:** End-to-end process with steps and validation checkpoints  

---

## Overview

This document defines the process flow, steps, and checkpoints when a user creates:
1. **Priced Purchase Contract** (Outright or Basis)
2. **Inventory Receipt** (from contract)
3. **Voucher** (from receipt)

---

## Process Paths

| Path | Description | Entry Point |
|------|-------------|-------------|
| **Path A** | Direct: Contract → Receipt → Voucher | Contracts → Add to Inventory Receipt |
| **Path B** | Via LS: Contract → Load Schedule → Receipt → Voucher | Logistics → Load Schedule → Post → Receipt |

---

## PHASE 1: Priced Purchase Contract

### Step 1.1: Create Purchase Contract

**Location:** `Contracts → Purchase Contracts`

| Action | Details |
|--------|---------|
| Create contract | New purchase contract with vendor |
| Set pricing type | `intPricingTypeId` = 1 (Outright) or 2 (Basis) |
| Define terms | Item, quantity, location, delivery terms |

### Step 1.2: Price Contract (Basis Only)

**Location:** `Contracts → Price Fixation`  
**Applies to:** Basis contracts (`intPricingTypeId = 2`)

| Action | Details |
|--------|---------|
| Execute fixation | Set futures price + basis for contract lots |
| Complete pricing | All lots must be fixed before voucher creation |

---

### Checkpoint 1: Contract Ready for Receipt

| # | Checkpoint | Validation | Pass Criteria | Fail Action |
|---|------------|------------|---------------|-------------|
| CP1.1 | Contract exists | `tblCTContractHeader` record | `intContractHeaderId` > 0 | Cannot proceed |
| CP1.2 | Contract has details | `tblCTContractDetail` records | At least one detail with `dblBalance` > 0 | Cannot add to receipt |
| CP1.3 | Item is stock-tracking | `fnIsStockTrackingItem()` | Returns 1 | Detail excluded from receipt |
| CP1.4 | Outright: Price set | `CD.dblCashPrice` | Not NULL, > 0 | Receipt line may have $0 cost |
| CP1.5 | Basis: Fully priced | `fnCTGetSeqPriceFixationInfo` | `dblLotsFixed = dblTotalLots` | Block receipt post / voucher |

---

## PHASE 2: Inventory Receipt

### Step 2.1: Create Receipt from Contract

**Path A – Direct from Contract**  
**Procedure:** `uspCTAddPurchaseContractToInventoryReceipt`

| Action | Details |
|--------|---------|
| Trigger | Contracts → Add to Inventory Receipt |
| Creates | `tblICInventoryReceipt` header |
| Creates | `tblICInventoryReceiptItem` lines (from contract details) |
| Source | `intSourceType = 0`, `strReceiptType = 'Purchase Contract'` |

**Path B – From Inbound Shipment**  
**Procedure:** `uspLGAddInboundShipmentToInventoryReceipt` or `uspLGProcessToInventoryReceipt`

| Action | Details |
|--------|---------|
| Trigger | Load Schedule → Receive, or Inventory Receipt → Add from LS |
| Creates | Receipt linked to load via `intSourceId`, `intSourceType = 2` |

### Step 2.2: Complete Receipt Details

| Action | Details |
|--------|---------|
| Location | Set `intLocationId`, `intSubLocationId` |
| Quantities | Enter `dblReceived` per line |
| Weights | Enter Gross, Tare, Net if applicable |
| Lots | Assign lot numbers if lot-tracked |
| Other charges | Allocate charges if applicable |

### Step 2.3: Post Receipt

**Procedure:** `uspICPostInventoryReceipt` → calls `uspICBeforePostValidateInventoryReceipt`

| Action | Details |
|--------|---------|
| Post | Inventory Receipt → Post |
| Creates | Inventory transactions, lots, GL entries |

---

### Checkpoint 2: Receipt Ready for Post

| # | Checkpoint | Validation | Pass Criteria | Fail Action |
|---|------------|------------|---------------|-------------|
| CP2.1 | Receipt exists | `tblICInventoryReceipt` | `intInventoryReceiptId` > 0 | Cannot post |
| CP2.2 | Location set | `intLocationId` | Not NULL | Block post |
| CP2.3 | Receipt lines | `tblICInventoryReceiptItem` | At least one line with `dblReceived` > 0 | Block post |
| CP2.4 | Basis contracts priced | `uspICBeforePostValidateInventoryReceipt` | No basis (intPricingTypeId=2) with incomplete fixation | Block post if `ysnPriceFixWarningInReceipt = 1` |
| CP2.5 | Fiscal period open | `isOpenAccountingDateByModule` | Inventory module open for receipt date | Block post |
| CP2.6 | Lot weights valid | Lot Gross/Tare/Net | Net = Gross - Tare, no negative | Block post |

---

### Checkpoint 3: Receipt Posted Successfully

| # | Checkpoint | Validation | Pass Criteria | Fail Action |
|---|------------|------------|---------------|-------------|
| CP3.1 | Receipt posted | `tblICInventoryReceipt.ysnPosted` | = 1 | Cannot create voucher |
| CP3.2 | Inventory transactions | `tblICInventoryTransaction` | Created for receipt | Investigate posting |
| CP3.3 | Lots created | `tblICLot` | If lot-tracked | Investigate posting |

---

## PHASE 3: Voucher Creation

### Step 3.1: Create Voucher from Receipt

**Path A – From Inventory Receipt Screen**  
**Procedure:** `uspICProcessToBill` → `uspICConvertReceiptToVoucher`

| Action | Details |
|--------|---------|
| Trigger | Inventory Receipt → Process to Bill / Create Voucher |
| Creates | `tblAPBill` (voucher header) |
| Creates | `tblAPBillDetail` (voucher lines) |
| Creates | `tblAPVoucherPayable` (payables) |

**Path B – From Load Schedule (Inbound)**  
**Procedure:** `uspLGCreateVoucherForInbound`

| Action | Details |
|--------|---------|
| Trigger | LS Post or Create Voucher from posted load |
| Creates | Voucher from load detail + receipt linkage |

### Step 3.2: Voucher Posting

| Action | Details |
|--------|---------|
| Post voucher | AP → Post Voucher |
| Creates | `tblGLDetail` entries, AP clearing |

---

### Checkpoint 4: Voucher Ready to Create

| # | Checkpoint | Validation | Pass Criteria | Fail Action |
|---|------------|------------|---------------|-------------|
| CP4.1 | Receipt posted | `tblICInventoryReceipt.ysnPosted` | = 1 | Must post receipt first |
| CP4.2 | Basis: Fully priced | `fnCTGetSeqPriceFixationInfo` | `dblLotsFixed = dblTotalLots` | Error: "Contract No. X/Y is not fully priced. Unable to create Voucher." |
| CP4.3 | AP account configured | `tblSMCompanyLocation.intAPAccount` | > 0 | Error: "Please configure AP Account for company location." |
| CP4.4 | Vendor valid | `tblEMEntity` | Active vendor | Block voucher |
| CP4.5 | No duplicate voucher | `tblAPBill` + receipt link | No existing voucher for same receipt | Block or warn |

---

### Checkpoint 5: Voucher Created Successfully

| # | Checkpoint | Validation | Pass Criteria | Fail Action |
|---|------------|------------|---------------|-------------|
| CP5.1 | Bill created | `tblAPBill` | `intBillId` > 0 | Investigate voucher creation |
| CP5.2 | Bill details | `tblAPBillDetail` | Lines match receipt items | Verify amounts |
| CP5.3 | Voucher payables | `tblAPVoucherPayable` | Created for each line | Verify AP clearing |
| CP5.4 | Contract linkage | `intContractHeaderId`, `intContractDetailId` | Populated on detail | Required for contract tracking |

---

## End-to-End Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 1: PRICED PURCHASE CONTRACT                                          │
└─────────────────────────────────────────────────────────────────────────────┘

  Step 1.1: Create Contract          Step 1.2: Price Contract (Basis)
  ┌──────────────────────┐           ┌──────────────────────┐
  │  Contracts Module     │           │  Price Fixation       │
  │  - Vendor, Item, Qty  │ ────────► │  - Fix all lots       │
  │  - intPricingTypeId   │           │  - dblLotsFixed =     │
  │    1 or 2             │           │    dblTotalLots       │
  └──────────────────────┘           └──────────────────────┘
           │                                    │
           └────────────────┬──────────────────┘
                             │
                    ★ CHECKPOINT 1 ★
                    Contract ready for receipt
                             │
┌────────────────────────────┴───────────────────────────────────────────────┐
│  PHASE 2: INVENTORY RECEIPT                                                 │
└─────────────────────────────────────────────────────────────────────────────┘

  Path A: Direct                    Path B: Via Load Schedule
  ┌──────────────────────┐         ┌──────────────────────┐
  │ Add to Inventory      │         │ LS → Receive         │
  │ Receipt               │         │ or Add from LS        │
  │ uspCTAddPurchase...    │         │ uspLGAddInbound...   │
  └──────────┬────────────┘         └──────────┬───────────┘
             │                                  │
             └────────────────┬─────────────────┘
                              │
  Step 2.2: Complete Receipt
  - Location, Qty, Weights, Lots
                              │
                    ★ CHECKPOINT 2 ★
                    Receipt ready for post
                              │
  Step 2.3: Post Receipt
  uspICBeforePostValidateInventoryReceipt
  (Basis: block if not fully priced)
                              │
                    ★ CHECKPOINT 3 ★
                    Receipt posted
                              │
┌─────────────────────────────┴────────────────────────────────────────────────┐
│  PHASE 3: VOUCHER                                                            │
└──────────────────────────────────────────────────────────────────────────────┘

  Path A: From Receipt             Path B: From Load Schedule
  ┌──────────────────────┐         ┌──────────────────────┐
  │ Process to Bill       │         │ uspLGCreateVoucher    │
  │ uspICConvertReceipt   │         │ ForInbound            │
  │ ToVoucher             │         │                       │
  └──────────┬────────────┘         └──────────┬────────────┘
             │                                  │
             └────────────────┬─────────────────┘
                              │
                    ★ CHECKPOINT 4 ★
                    Voucher ready to create
                    (Basis: must be fully priced)
                              │
  Create Voucher → tblAPBill, tblAPBillDetail, tblAPVoucherPayable
                              │
                    ★ CHECKPOINT 5 ★
                    Voucher created
                              │
  Post Voucher → GL entries, AP Clearing
```

---

## Summary: Critical Checkpoints by Phase

| Phase | Critical Checkpoints |
|-------|----------------------|
| **Contract** | CP1.2 Detail balance > 0; CP1.5 Basis fully priced |
| **Receipt** | CP2.2 Location set; CP2.4 Basis priced (if warning enabled); CP3.1 Posted |
| **Voucher** | CP4.1 Receipt posted; CP4.2 Basis fully priced; CP5.1 Bill created |

---

## Key Stored Procedures Reference

| Procedure | Purpose |
|-----------|---------|
| `uspCTAddPurchaseContractToInventoryReceipt` | Create receipt from purchase contract |
| `uspICBeforePostValidateInventoryReceipt` | Validate receipt before post (basis pricing) |
| `uspICConvertReceiptToVoucher` | Create voucher from posted receipt |
| `uspLGCreateVoucherForInbound` | Create voucher from inbound load |
| `fnCTGetSeqPriceFixationInfo` | Check if basis contract is fully priced |

---

## Company Preferences

| Preference | Impact |
|------------|--------|
| `ysnPriceFixWarningInReceipt` | When 1: Block receipt post if basis contract not fully priced |
| `ysnEnableOutrightPricing` | Affects price calculation for FX and outright contracts |

---

## Appendix: UOM Error 80186 – Picked Lot → Ship → Change Gross Weight → Post

### Error Message
> "The UOM bags of 60 kg is used for RC-AB and not for RC-PB. Please assign the correct UOM ID"

### Root Cause

1. **Where the error is raised**  
   Stored procedure `uspICCreateUpdateLotNumber` (error 80186). The procedure checks that `intItemUOMId` and `intWeightUOMId` belong to the lot’s item. If a UOM is for another item, it fails.

2. **Configuration**  
   - "Bags of 60 kg" exists as an **Item UOM for RC-AB** in `tblICItemUOM`  
   - "Bags of 60 kg" is **not** defined as an Item UOM for **RC-PB**

3. **What goes wrong in the flow**  
   During Create Picked Lot → Ship → Change Gross Weight → Post:
   - The scale ticket or load uses **RC-AB’s** Item UOM "Bags of 60 kg" (`intItemUOMIdTo`)
   - When the ticket/load is distributed to **RC-PB** (e.g. split/grade distribution), the system passes that UOM ID for RC-PB lot creation/update
   - `uspICCreateUpdateLotNumber` finds that the UOM belongs to RC-AB, not RC-PB, and raises 80186

4. **Code paths**  
   - `uspSCAddScaleTicketToItemShipment`: `intItemUOMId` and `intWeightUOMId` come from `LI.intItemUOMId` or `ICL.intItemUOMId` (lot). If the ticket UOM is from RC-AB but the line item is RC-PB, the mismatch occurs.  
   - `uspSCGetScaleItemForItemShipment`: joins on `ScaleTicket.intItemUOMIdTo = ItemUOM.intItemUOMId` without mapping to the target item via `fnGetMatchingItemUOMId`.  
   - `uspSCInsertDestinationInventoryShipment`: uses `SC.intItemUOMIdTo` directly for each item without item-specific mapping.

5. **Fix (configuration)**  
   Add "Bags of 60 kg" as an Item UOM for RC-PB in **Item Master → RC-PB → Item UOM**.

6. **Fix (code)**  
   Use `fnGetMatchingItemUOMId(TargetItemId, SourceItemUOMId)` when assigning UOM to a line item whose item differs from the ticket/load item, so the UOM is resolved for the correct item.

---

### Detailed Replication Steps

| Step | Action | Screen / Location | Notes |
|------|--------|-------------------|-------|
| 1 | **Item setup** | Inventory → Item Master | Ensure RC-AB has "Bags of 60 kg" as Item UOM. RC-PB must NOT have "Bags of 60 kg". |
| 2 | **Load / Scale ticket** | Scale or Logistics → Load Schedule | Create load or scale ticket using RC-AB’s item/UOM ("Bags of 60 kg"). |
| 3 | **Create picked lot** | Scale Ticket or Load Shipment | Create a picked lot linked to the ticket/load (e.g. Ship, Add Scale Ticket to Shipment, or similar). The lot/distribution should be for **RC-PB**. |
| 4 | **Ship** | Same screen | Confirm ship/process to shipment so the shipment record and lot links are created. |
| 5 | **Change gross weight** | Scale Ticket or Shipment | Edit `dblGrossWeight` on the ticket or shipment lot line. |
| 6 | **Post** | Inventory Shipment → Post (or Load Schedule → Post) | Post the shipment. This triggers lot creation/update and `uspICCreateUpdateLotNumber`. |
| 7 | **Expected result** | Error dialog | Error 80186: "The UOM bags of 60 kg is used for RC-AB and not for RC-PB. Please assign the correct UOM ID" |

**Prerequisites**

- RC-AB and RC-PB set up as lot-tracked items  
- RC-AB has "Bags of 60 kg" in Item UOM  
- RC-PB does **not** have "Bags of 60 kg" in Item UOM  
- Scale ticket/load using "Bags of 60 kg" and distributed to RC-PB

**Quick configuration fix**

1. Open **Item Master** for RC-PB  
2. Add **Item UOM** "Bags of 60 kg" (same unit measure as RC-AB’s)  
3. Retry the Post
