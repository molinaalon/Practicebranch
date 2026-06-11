# Inbound Shipment Posting - Complete Activity Flow

## Summary

This document provides a comprehensive, step-by-step breakdown of **all activities** that occur when clicking the **Post** button for an **Inbound Load Shipment** (`intPurchaseSale = 1`). The process involves multiple modules, stored procedures, database updates, GL entries, inventory transactions, and integrations.

---

## Overview

**Transaction Type:** Inbound Shipment (`intPurchaseSale = 1`)  
**Main Stored Procedure:** `uspLGPostLoadSchedule`  
**Posting Flow:** Frontend → API → Business Layer → Stored Procedures → Database Updates

---

## Phase 1: Frontend Validation and API Call

### **Step 1: User Clicks Post Button**

**Location:** `ShipmentScheduleViewController.js` - `onPostClick` function (line 12595)

**Activities:**
1. **Button Disabled:** Post button is immediately disabled to prevent double-clicking
2. **Validation Checks:**
   - Validates if currency is selected (if `intTransUsedBy = 1`)
   - Validates if freight terms are selected (for ocean shipments)
   - Validates if BL date matches scheduled date (if company preference `ysnValidateSchedOnBL` is enabled)
   - Validates cost method is not "Per Container" (not yet implemented)
3. **Save Changes:** If there are unsaved changes, saves the record first
4. **API Call:** Makes AJAX request to `/logistics/api/shipmentload/postloadschedule`

**API Parameters:**
```javascript
{
    intLoadId: <Load ID>,
    ysnPosted: true,  // Set to true for posting
    intShipmentType: <Shipment Type>,
    ysnRecap: false,
    dtmPostedDate: new Date()
}
```

---

## Phase 2: API Controller Processing

### **Step 2: API Endpoint Receives Request**

**Location:** `ShipmentLoadController.cs` - `PostLoadSchedule` method

**Activities:**
1. Receives POST request with load ID and posting parameters
2. Calls business layer method: `ShipmentLoadBl.PostLoadSchedule()`
3. Returns success/failure response to frontend

---

## Phase 3: Business Layer Processing

### **Step 3: Business Layer Execution**

**Location:** `ShipmentLoadBl.cs` - `PostLoadSchedule` method

**Activities:**
1. Validates load exists and is not already posted
2. Prepares parameters for stored procedure call
3. Calls stored procedure: `uspLGPostLoadSchedule`
4. Returns result to controller

---

## Phase 4: Main Posting Stored Procedure

### **Step 4: uspLGPostLoadSchedule Execution**

**Location:** `uspLGPostLoadSchedule.sql`

**Initial Validations:**
1. **Check if Already Posted:**
   ```sql
   IF(@ysnPosted = 1 AND @ysnPost = 1) RAISERROR('LS is already posted', 16, 1)
   ```

2. **External Shipment Number Validation:**
   - If company preference `ysnValidateExternalShipmentNo = 1`
   - Validates that `strExternalShipmentNumber` is not empty
   - Error: "External shipment no. has not been received. Cannot continue."

3. **Voucher Validation (for Unposting):**
   - Checks if AP Voucher exists for this load
   - If exists and unposting, error: "Voucher {VoucherNo} has been generated. Cannot unpost."

4. **Receipt Validation (for Unposting):**
   - Checks if Inventory Receipt exists for this load
   - If exists and unposting, error: "Receipt {ReceiptNo} has been generated. Cannot unpost."

---

## Phase 5: Functional Forex Rate Update

### **Step 5: Update Purchase Functional Forex Rate**

**Location:** `uspLGPostLoadSchedule.sql` (lines 48-57)

**Activities:**
```sql
UPDATE LD 
SET dblPFunctionalFxRate = dbo.fnLGGetForexRateFromContract(LD.intPContractDetailId, L.dtmScheduledDate)
FROM tblLGLoadDetail LD
JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId
WHERE LD.intLoadId = @intLoadId
AND L.intPurchaseSale IN (1,3) AND LD.intPContractDetailId IS NOT NULL
```

**What Happens:**
- Updates `dblPFunctionalFxRate` for all load details
- Calculates functional forex rate from contract using `fnLGGetForexRateFromContract`
- Uses load scheduled date for rate lookup
- Only for inbound (`intPurchaseSale = 1`) and drop ship (`intPurchaseSale = 3`)

---

## Phase 6: FOB Point Determination

### **Step 6: Check FOB Point**

**Location:** `uspLGPostLoadSchedule.sql` (line 151)

**Logic:**
- Retrieves FOB Point from freight terms: `tblSMFreightTerms.strFobPoint`
- **If FOB Point = 'Origin':**
  - Proceeds to **In-Transit Costing** (see Phase 7)
- **If FOB Point = 'Destination':**
  - Skips in-transit costing
  - Only updates status and audit log

---

## Phase 7: In-Transit Costing (FOB Origin Only)

### **Step 7: Execute uspLGPostInTransitCosting**

**Location:** `uspLGPostInTransitCosting.sql`

**This is the MAIN posting procedure for inbound shipments with FOB Origin.**

---

### **7.1: Price and Cost Calculations**

**Activities:**

1. **Update Forex Rate:**
   ```sql
   UPDATE LD
   SET dblForexRate = CASE WHEN ISNULL(AD.ysnValidFX,0) = 1 AND AD.intSeqCurrencyId <> DC.intDefaultCurrencyId ...
       THEN CD.dblRate ELSE NULL END
   ```
   - Updates forex rate based on contract FX settings
   - Uses contract rate if FX tab is valid and currencies differ

2. **Update Unit Price for Unpriced Contracts:**
   ```sql
   UPDATE LD
   SET strPriceStatus = PT.strPricingType,
       dblUnitPrice = CASE WHEN ... THEN dbo.fnCTGetSequencePrice(...) ELSE ... END,
       dblAmount = ...,
       dblForexAmount = ...
   ```
   - Updates unit price from contract sequence price
   - Calculates amount and forex amount
   - Handles FX pricing and sub-currency conversions

3. **Validate Pricing:**
   - Checks if all contracts are priced
   - If unpriced contracts exist, error: "One or more contracts is not yet priced. Please price the contracts or provide a provisional price to proceed."

4. **Auto-Correct UOMs:**
   - Auto-corrects weight UOMs (`intWeightItemUOMId`)
   - Auto-corrects cost/price UOMs (`intPriceUOMId`)

---

### **7.2: Build Items for Posting**

**Location:** `uspLGPostInTransitCosting.sql` (lines 200-384)

**Activities:**

1. **Get Batch Number:**
   ```sql
   EXEC dbo.uspSMGetStartingNumber 3, @strBatchId OUT
   ```
   - Generates unique batch number for GL entries

2. **Begin Transaction:**
   ```sql
   BEGIN TRAN @TransactionName
   SAVE TRAN @TransactionName
   ```
   - Creates transaction with unique name
   - Creates save point for rollback capability

3. **Build ItemsToPost Table:**
   - Populates `@ItemsToPost` table variable with:
     - Item ID, Location ID, UOM ID
     - Quantity (from load detail or container)
     - **Cost Calculation:**
       ```sql
       dblCost = dbo.fnDivide(
           dbo.fnMultiply(
               ISNULL(Container.dblLinkNetWt, LD.dblNet),
               dbo.fnCalculateCostBetweenUOM(...)
           ),
           ISNULL(Container.dblQuantity, LD.dblQuantity)
       )
       ```
       - Cost = (Net Weight × Unit Price) / Quantity
       - Uses container net weight if containerized
       - Converts between price UOM and weight UOM
     - Currency ID (from contract invoice currency or main currency)
     - Exchange rate (from contract FX settings)
     - Transaction details (Load ID, Load Number, Transaction Type = 22)
     - FOB Point ID
     - Forex rate and forex rate type

4. **Update Currency Fields:**
   - If currency = functional currency: Sets exchange rate = 1, forex rate = 1
   - If currency ≠ functional currency: Converts cost using forex rate

---

### **7.3: Post In-Transit Costing**

**Location:** `uspLGPostInTransitCosting.sql` (line 442)

**Activities:**

1. **Call uspICPostInTransitCosting:**
   ```sql
   EXEC dbo.uspICPostInTransitCosting 
       @ItemsToPost = @ItemsToPost,
       @strBatchId = @strBatchIdUsed,
       @strAccountToCounterInventory = 'AP Clearing',
       @intEntityUserSecurityId = @intEntityUserSecurityId
   ```

2. **What uspICPostInTransitCosting Does:**
   - Creates inventory transactions in `tblICInventoryTransaction`
   - Transaction Type = 22 (Inbound Shipment)
   - Creates GL entries for:
     - **Inventory In-Transit Account** (Debit)
     - **AP Clearing Account** (Credit)
   - Returns GL entries in `@GLEntries` table

---

### **7.4: Post Inventoried Other Charges**

**Location:** `uspLGPostInTransitCosting.sql` (lines 448-527)

**Activities:**

1. **Build ValueToPost Table:**
   - Collects inventory cost charges from `tblLGLoadCost`
   - Filters: `ysnInventoryCost = 1` AND `ysnAccrue = 1`
   - Includes charges like freight, insurance, handling, etc.

2. **Post Value Adjustments:**
   ```sql
   EXEC dbo.uspICPostInTransitCosting  
       @ItemsForInTransitCosting,
       @strBatchId,
       NULL,
       @intEntityUserSecurityId,
       NULL,
       @ValueToPost
   ```
   - Posts additional value to in-transit inventory
   - Creates GL entries for cost adjustments

3. **Create GL Entries for Value Adjustments:**
   ```sql
   EXEC dbo.uspICCreateGLEntriesOnInTransitValueAdjustment
       @strBatchId = @strBatchId,
       @strTransactionId = @strTransactionId,
       @intEntityUserSecurityId = @intEntityUserSecurityId
   ```
   - Creates GL entries for cost adjustment accounts

---

### **7.5: Post Other Charges (Non-Inventoried)**

**Location:** `uspLGPostInTransitCosting.sql` (line 608)

**Activities:**

1. **Call uspLGPostOtherCharges:**
   ```sql
   EXEC dbo.uspLGPostOtherCharges 
       @intLoadId,
       @strBatchId,
       @intEntityUserSecurityId,
       @INBOUND_SHIPMENT_TYPE,
       @ysnPost
   ```

2. **What uspLGPostOtherCharges Does:**
   - Processes non-inventoried charges (freight, insurance, etc.)
   - Creates GL entries for:
     - **Expense Accounts** (Debit)
     - **AP Clearing Account** (Credit)
   - Returns GL entries in `@GLEntries` table

---

### **7.6: Book GL Entries**

**Location:** `uspLGPostInTransitCosting.sql` (line 855)

**Activities:**

1. **Call uspGLBookEntries:**
   ```sql
   EXEC dbo.uspGLBookEntries @GLEntries, @ysnPost
   ```

2. **What uspGLBookEntries Does:**
   - **Validates GL Entries:**
     - Calls `uspGLValidateGLEntries` - Validates GL entry balances
     - Calls `uspICValidateICAmountVsGLAmount` - Validates IC vs GL amounts match
   - **Books GL Entries:**
     - Inserts into `tblGLDetail`
     - Sets fiscal period, currency, exchange rates
     - Links to transaction ID and batch ID

---

### **7.7: Create AP Clearing Entries**

**Location:** `uspLGPostInTransitCosting.sql` (lines 858-970)

**Activities:**

1. **Build AP Clearing Table:**
   - **Item AP Clearing:**
     - Links GL entries to load details
     - Creates AP clearing for inventory items
     - Transaction Type = 4
   - **Other Charges AP Clearing:**
     - Links GL entries to load costs
     - Creates AP clearing for other charges
     - Transaction Type = 5

2. **Call uspAPClearing:**
   ```sql
   EXEC uspAPClearing @APClearing, @ysnPost
   ```
   - Creates AP clearing records in `tblAPClearing`
   - Links to vendor for payment processing

3. **Log AP Clearing:**
   ```sql
   EXEC uspLGLogAPClearing
       @APClearing,
       @intTransactionId = @intLoadId,
       @ysnPost = @ysnPost
   ```
   - Logs AP clearing entries for tracking

4. **Commit Transaction:**
   ```sql
   COMMIT TRAN @TransactionName
   ```
   - Commits all database changes

---

## Phase 8: Update Inbound In-Transit Quantity

### **Step 8: Execute uspLGUpdateInboundIntransitQty**

**Location:** `uspLGUpdateInboundIntransitQty.sql`

**Activities:**

1. **Build ItemsToIncreaseInTransitInBound Table:**
   - Collects items from load details
   - Includes: Item ID, Location ID, UOM ID, Quantity
   - Quantity is positive for posting, negative for unposting

2. **Call uspICIncreaseInTransitInBoundQty:**
   ```sql
   EXEC dbo.uspICIncreaseInTransitInBoundQty @ItemsToIncreaseInTransitInBound
   ```
   - Increases in-transit inventory quantity
   - Updates `tblICItemLocation` in-transit balances
   - Creates in-transit inventory records

3. **Update Load Posted Status:**
   ```sql
   UPDATE tblLGLoad 
   SET ysnPosted = 1, dtmPostedDate = GETDATE() 
   WHERE intLoadId = @intLoadId
   ```

---

## Phase 9: Load Status and Detail Updates

### **Step 9: Update Load Header and Details**

**Location:** `uspLGPostLoadSchedule.sql` (lines 230-232, 1010-1013)

**Activities:**

1. **Update Load Header:**
   ```sql
   UPDATE tblLGLoad 
   SET intShipmentStatus = 3,  -- In-Transit Inbound
       ysnPosted = @ysnPost,
       dtmPostedDate = ISNULL(@dtmPostedDate, GETDATE())
   WHERE intLoadId = @intLoadId
   ```

2. **Process Reweighs:**
   ```sql
   EXEC uspLGProcessReweighs @intLoadId, NULL, NULL
   ```
   - Processes any reweigh transactions
   - Updates quantities if reweighs exist

3. **Update Load Details (Delivered Quantities):**
   ```sql
   UPDATE Detail
   SET dblDeliveredQuantity = CASE WHEN (@ysnPost = 1) THEN Detail.dblQuantity ELSE 0 END,
       dblDeliveredGross = CASE WHEN (@ysnPost = 1) THEN Detail.dblGross ELSE 0 END,
       dblDeliveredTare = CASE WHEN (@ysnPost = 1) THEN Detail.dblTare ELSE 0 END,
       dblDeliveredNet = CASE WHEN (@ysnPost = 1) THEN Detail.dblNet ELSE 0 END
   FROM dbo.tblLGLoadDetail Detail
   WHERE Detail.intLoadId = @intLoadId
   ```

---

## Phase 10: Process Payables

### **Step 10: Execute uspLGProcessPayables**

**Location:** `uspLGPostLoadSchedule.sql` (line 239)

**Activities:**

1. **Call uspLGProcessPayables:**
   ```sql
   EXEC dbo.uspLGProcessPayables @intLoadId, NULL, @ysnPost, @intEntityUserSecurityId
   ```

2. **What uspLGProcessPayables Does:**
   - Creates or updates AP Bill (Voucher) records
   - Links to vendor for payment
   - Updates payable amounts
   - Handles accrual accounting

---

## Phase 11: Forex Rate Validation

### **Step 11: Validate Forex Rate Consistency**

**Location:** `uspLGPostLoadSchedule.sql` (lines 181-220)

**Activities:**

1. **Check Currency and Forex Rate Match:**
   - Validates that items and inventory cost charges use same currency
   - If same currency, validates they use same forex rate
   - Error if mismatch: "FX Rate for {ItemNo} and the Inventory Cost Charge {ChargeItem} should be the same."

---

## Phase 12: Audit Logging

### **Step 12: Create Audit Log Entry**

**Location:** `uspLGPostLoadSchedule.sql` (lines 171-178, 234)

**Activities:**

1. **Call uspSMAuditLog:**
   ```sql
   EXEC uspSMAuditLog
       @keyValue = @intLoadId,
       @screenName = 'Logistics.view.ShipmentSchedule',
       @entityId = @intEntityUserSecurityId,
       @actionType = 'Posted',
       @actionIcon = 'small-tree-modified',
       @details = ''
   ```
   - Creates audit trail record
   - Tracks who posted and when

---

## Phase 13: Contract Balance Updates (Drop Ship Only)

### **Step 13: Update Contract Received Quantities**

**Location:** `uspLGPostInTransitCosting.sql` (lines 980-1053)

**Note:** This only applies to Drop Ship (`intPurchaseSale = 3`), but included for completeness.

**Activities:**

1. **Build ItemsFromInventoryReceipt Table:**
   - Collects items from load details
   - Links to purchase contracts

2. **Call uspCTReceived:**
   ```sql
   EXEC dbo.uspCTReceived @ItemsFromInventoryReceipt,
       @intEntityUserSecurityId,
       @ysnPost
   ```
   - Updates contract received quantities
   - Updates contract balances
   - Updates scheduled quantities

---

## Summary of Database Changes

### **Tables Updated:**

1. **tblLGLoad:**
   - `ysnPosted = 1`
   - `dtmPostedDate = GETDATE()`
   - `intShipmentStatus = 3` (In-Transit Inbound)

2. **tblLGLoadDetail:**
   - `dblPFunctionalFxRate` (updated)
   - `dblUnitPrice` (updated for unpriced contracts)
   - `dblAmount` (calculated)
   - `dblForexAmount` (calculated)
   - `dblDeliveredQuantity` (set to quantity)
   - `dblDeliveredGross` (set to gross)
   - `dblDeliveredTare` (set to tare)
   - `dblDeliveredNet` (set to net)

3. **tblICInventoryTransaction:**
   - New records created (Transaction Type = 22)
   - Records in-transit inventory movement
   - Includes cost, quantity, currency, forex rate

4. **tblGLDetail:**
   - New GL entries created:
     - **Debit:** Inventory In-Transit Account
     - **Credit:** AP Clearing Account
     - **Debit:** Expense Accounts (for other charges)
   - Linked to batch ID and transaction ID

5. **tblAPClearing:**
   - New AP clearing records created
   - Links to vendor for payment processing
   - Transaction Type = 4 (Item) or 5 (Other Charges)

6. **tblICItemLocation:**
   - In-transit quantity increased
   - Inventory balance updated

---

## GL Entries Created

### **GL Entry Types:**

1. **Inventory In-Transit (Debit):**
   - Account: Item GL Account (Inventory In-Transit category)
   - Amount: Quantity × Cost (in functional currency)
   - Description: "Inbound Shipment - {Load Number}"

2. **AP Clearing (Credit):**
   - Account: Item GL Account (AP Clearing category)
   - Amount: Quantity × Cost (in functional currency)
   - Description: "Inbound Shipment - {Load Number} - AP Clearing"

3. **Expense Accounts (Debit):**
   - Account: Charge Item GL Account
   - Amount: Charge amount (in functional currency)
   - Description: "Inbound Shipment - {Load Number} - {Charge Description}"

4. **AP Clearing (Credit) - Other Charges:**
   - Account: Charge Item GL Account (AP Clearing category)
   - Amount: Charge amount (in functional currency)
   - Description: "Inbound Shipment - {Load Number} - AP Clearing - {Charge Item}"

---

## Inventory Transactions Created

### **Transaction Details:**

- **Transaction Type:** 22 (Inbound Shipment)
- **Transaction ID:** Load ID
- **Transaction Number:** Load Number
- **Quantity:** Positive (inbound)
- **Cost:** Calculated from contract price
- **Currency:** Contract invoice currency or main currency
- **Forex Rate:** Functional forex rate from contract
- **FOB Point:** From freight terms
- **Source Location:** Purchase company location
- **In-Transit Source Location:** Same as source location

---

## Error Handling

### **Common Errors:**

1. **"LS is already posted"**
   - Load is already posted
   - Cannot post again

2. **"External shipment no. has not been received"**
   - External shipment number is required but missing
   - Set `strExternalShipmentNumber` before posting

3. **"Voucher {VoucherNo} has been generated. Cannot unpost."**
   - AP Voucher exists for this load
   - Delete voucher before unposting

4. **"Receipt {ReceiptNo} has been generated. Cannot unpost."**
   - Inventory Receipt exists for this load
   - Delete receipt before unposting

5. **"One or more contracts is not yet priced"**
   - Contract has no price
   - Price the contract or provide provisional price

6. **"FX Rate for {ItemNo} and the Inventory Cost Charge {ChargeItem} should be the same."**
   - Item and charge use same currency but different forex rates
   - Ensure forex rates match

7. **"Inventory and GL mismatch"**
   - IC amount doesn't match GL amount
   - See `Inventory_GL_Mismatch_Outbound_LS_Error_Causes.md` for details

---

## Posting Flow Diagram

```
User Clicks Post
    ↓
Frontend Validation
    ↓
API Call: /logistics/api/shipmentload/postloadschedule
    ↓
Business Layer: ShipmentLoadBl.PostLoadSchedule()
    ↓
Stored Procedure: uspLGPostLoadSchedule
    ↓
├─ Update Functional Forex Rate
├─ Check FOB Point
│  ├─ If FOB = 'Origin':
│  │  ├─ uspLGPostInTransitCosting
│  │  │  ├─ Update Prices and Costs
│  │  │  ├─ Build ItemsToPost
│  │  │  ├─ uspICPostInTransitCosting (Create IC Transactions & GL Entries)
│  │  │  ├─ Post Inventoried Other Charges
│  │  │  ├─ Post Other Charges
│  │  │  ├─ uspGLBookEntries (Validate & Book GL)
│  │  │  ├─ uspAPClearing (Create AP Clearing)
│  │  │  └─ Commit Transaction
│  │  └─ uspLGUpdateInboundIntransitQty
│  │     └─ uspICIncreaseInTransitInBoundQty
│  └─ If FOB = 'Destination':
│     └─ Skip in-transit costing
├─ Update Load Status
├─ Update Load Details (Delivered Qty)
├─ uspLGProcessPayables
├─ Validate Forex Rates
└─ Audit Log
```

---

## Key Points

1. **FOB Point Determines Processing:**
   - **FOB Origin:** Full in-transit costing, GL entries, AP clearing
   - **FOB Destination:** Minimal processing, no in-transit costing

2. **Cost Calculation:**
   - Cost = (Net Weight × Unit Price) / Quantity
   - Unit Price from contract sequence price
   - Converts between price UOM and weight UOM

3. **GL Entries:**
   - Always balanced (Debit = Credit)
   - Inventory In-Transit (Debit) = AP Clearing (Credit)
   - Expense Accounts (Debit) = AP Clearing (Credit)

4. **Inventory Impact:**
   - In-transit quantity increased
   - Inventory balance updated
   - Cost tracked in functional currency

5. **AP Clearing:**
   - Created for vendor payment processing
   - Links to vendor and load
   - Used for voucher creation

6. **Transaction Safety:**
   - All changes in single transaction
   - Rollback on any error
   - Save point for nested transactions

---

*This document provides a complete breakdown of all activities when posting an inbound shipment. Each phase is detailed with code locations, SQL snippets, and explanations of what happens at each step.*


