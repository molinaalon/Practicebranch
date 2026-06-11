# LS Inbound Posting - Sample Data

## Summary

This document provides **sample data** showing the state of database tables before and after posting an **Inbound Load Shipment** (`intPurchaseSale = 1`).

---

## Scenario

**Load Shipment Details:**
- **Load Number:** LS-2024-001
- **Load ID:** 1001
- **Transaction Type:** Inbound (`intPurchaseSale = 1`)
- **FOB Point:** Origin
- **Vendor:** ABC Trading Co. (Entity ID: 500)
- **Location:** Main Warehouse (Location ID: 10)
- **Commodity:** Cotton
- **Currency:** USD (Functional Currency)
- **Contract Currency:** EUR
- **Forex Rate:** 1.10 (EUR to USD)

---

## Before Posting - Sample Data

### **1. tblLGLoad (Load Header)**

```sql
intLoadId          = 1001
strLoadNumber      = 'LS-2024-001'
intPurchaseSale    = 1                    -- Inbound
intCompanyLocationId = 10
intVendorEntityId  = 500
intFreightTermId   = 5                    -- FOB Origin
strFOBPoint        = 'Origin'
intShipmentStatus  = 1                    -- Open
ysnPosted          = 0                     -- Not Posted
dtmPostedDate      = NULL
dtmScheduledDate   = '2024-01-15'
strExternalShipmentNumber = 'EXT-2024-001'
intSourceType      = 2                    -- Contracts
ysnCancelled       = 0
```

---

### **2. tblLGLoadDetail (Load Details)**

```sql
-- Detail 1: Cotton Bales
intLoadDetailId        = 2001
intLoadId              = 1001
intPContractDetailId   = 3001             -- Purchase Contract Detail ID
intItemId              = 100              -- Cotton Bales Item
dblQuantity            = 100.00           -- 100 bales
dblNet                 = 50000.00         -- 50,000 lbs net weight
dblGross               = 52000.00         -- 52,000 lbs gross weight
dblTare                = 2000.00          -- 2,000 lbs tare weight
dblUnitPrice           = 0.85             -- $0.85 per lb (in contract currency)
dblAmount              = 42500.00          -- 50,000 × 0.85
dblForexRate           = NULL             -- Not set yet
dblForexAmount         = NULL              -- Not calculated yet
dblPFunctionalFxRate   = NULL             -- Will be calculated on posting
intPriceCurrencyId     = 2                -- EUR
intPriceUOMId          = 15               -- Per Pound
intWeightItemUOMId     = 15               -- Pounds
dblDeliveredQuantity   = 0.00             -- Not delivered yet
dblDeliveredNet        = 0.00
dblDeliveredGross      = 0.00
dblDeliveredTare       = 0.00

-- Detail 2: Cotton Bales (Different Contract)
intLoadDetailId        = 2002
intLoadId              = 1001
intPContractDetailId   = 3002             -- Different Purchase Contract
intItemId              = 100              -- Same item
dblQuantity            = 50.00            -- 50 bales
dblNet                 = 25000.00         -- 25,000 lbs net weight
dblGross               = 26000.00         -- 26,000 lbs gross weight
dblTare                = 1000.00          -- 1,000 lbs tare weight
dblUnitPrice           = 0.90             -- $0.90 per lb
dblAmount              = 22500.00         -- 25,000 × 0.90
dblForexRate           = NULL
dblForexAmount         = NULL
dblPFunctionalFxRate   = NULL
intPriceCurrencyId     = 2                -- EUR
intPriceUOMId          = 15               -- Per Pound
intWeightItemUOMId     = 15               -- Pounds
dblDeliveredQuantity   = 0.00
dblDeliveredNet        = 0.00
dblDeliveredGross      = 0.00
dblDeliveredTare       = 0.00
```

---

### **3. tblLGLoadCost (Other Charges)**

```sql
-- Freight Charge
intLoadCostId          = 4001
intLoadId              = 1001
intItemId              = 200              -- Freight Charge Item
strEntityType          = 'Vendor'
dblAmount              = 5000.00          -- $5,000 freight
intCurrencyId          = 1                -- USD
ysnInventoryCost       = 1                -- Inventoried cost
ysnAccrue              = 1                -- Accrue for AP
dblFX                  = 1.00             -- USD to USD = 1.0

-- Insurance Charge
intLoadCostId          = 4002
intLoadId              = 1001
intItemId              = 201              -- Insurance Charge Item
strEntityType          = 'Vendor'
dblAmount              = 1000.00          -- $1,000 insurance
intCurrencyId          = 1                -- USD
ysnInventoryCost       = 0                -- Non-inventoried cost
ysnAccrue              = 1
dblFX                  = 1.00
```

---

### **4. tblCTContractDetail (Purchase Contract)**

```sql
-- Contract Detail 1
intContractDetailId    = 3001
intContractHeaderId    = 5001
intContractSeq         = 1
intItemId              = 100              -- Cotton Bales
dblQuantity            = 1000.00          -- 1,000 bales total
dblAppliedQuantity     = 0.00            -- Not applied yet
dblBalance             = 1000.00         -- Full balance available
dblCashPrice           = 0.85             -- $0.85 per lb
intCurrencyId          = 2                -- EUR
intInvoiceCurrencyId   = 2                -- EUR
intPriceItemUOMId      = 15               -- Per Pound
dblRate                 = 1.10            -- EUR to USD rate
intRateTypeId          = 1                -- Spot Rate

-- Contract Detail 2
intContractDetailId    = 3002
intContractHeaderId    = 5002
intContractSeq         = 1
intItemId              = 100              -- Cotton Bales
dblQuantity            = 500.00          -- 500 bales total
dblAppliedQuantity     = 0.00
dblBalance             = 500.00
dblCashPrice           = 0.90             -- $0.90 per lb
intCurrencyId          = 2                -- EUR
intInvoiceCurrencyId   = 2                -- EUR
intPriceItemUOMId      = 15               -- Per Pound
dblRate                 = 1.10
intRateTypeId          = 1
```

---

### **5. tblICItemLocation (Inventory Balances)**

```sql
intItemLocationId      = 1001
intItemId              = 100              -- Cotton Bales
intLocationId          = 10               -- Main Warehouse
dblQty                 = 5000.00          -- Current on-hand quantity
dblInTransitInBoundQty = 0.00             -- No in-transit yet
dblLastCost            = 0.80             -- Last cost per lb
```

---

### **6. tblGLAccount (GL Accounts)**

```sql
-- Inventory In-Transit Account
intAccountId           = 1200
strAccountId           = '1200'
strDescription         = 'Inventory In-Transit'
intAccountCategoryId  = 15               -- Inventory In-Transit Category

-- AP Clearing Account
intAccountId           = 2100
strAccountId           = '2100'
strDescription         = 'AP Clearing'
intAccountCategoryId  = 8                -- AP Clearing Category

-- Freight Expense Account
intAccountId           = 5100
strAccountId           = '5100'
strDescription         = 'Freight Expense'
intAccountCategoryId  = 12               -- Expense Category
```

---

## After Posting - Sample Data

### **1. tblLGLoad (Load Header) - UPDATED**

```sql
intLoadId          = 1001
strLoadNumber      = 'LS-2024-001'
intPurchaseSale    = 1
intCompanyLocationId = 10
intVendorEntityId  = 500
intFreightTermId   = 5
strFOBPoint        = 'Origin'
intShipmentStatus  = 3                    -- ✅ In-Transit Inbound (CHANGED)
ysnPosted          = 1                    -- ✅ Posted (CHANGED)
dtmPostedDate      = '2024-01-15 10:30:00' -- ✅ Posted Date (CHANGED)
dtmScheduledDate   = '2024-01-15'
strExternalShipmentNumber = 'EXT-2024-001'
intSourceType      = 2
ysnCancelled       = 0
```

---

### **2. tblLGLoadDetail (Load Details) - UPDATED**

```sql
-- Detail 1: Cotton Bales
intLoadDetailId        = 2001
intLoadId              = 1001
intPContractDetailId   = 3001
intItemId              = 100
dblQuantity            = 100.00
dblNet                 = 50000.00
dblGross               = 52000.00
dblTare                = 2000.00
dblUnitPrice           = 0.85
dblAmount              = 42500.00
dblForexRate           = 1.10             -- ✅ Updated (EUR to USD)
dblForexAmount         = 46750.00          -- ✅ Calculated (42,500 × 1.10)
dblPFunctionalFxRate   = 1.10             -- ✅ Updated (CHANGED)
intPriceCurrencyId     = 2                -- EUR
intPriceUOMId          = 15
intWeightItemUOMId     = 15
dblDeliveredQuantity   = 100.00           -- ✅ Updated (CHANGED)
dblDeliveredNet        = 50000.00         -- ✅ Updated (CHANGED)
dblDeliveredGross      = 52000.00         -- ✅ Updated (CHANGED)
dblDeliveredTare       = 2000.00          -- ✅ Updated (CHANGED)

-- Detail 2: Cotton Bales
intLoadDetailId        = 2002
intLoadId              = 1001
intPContractDetailId   = 3002
intItemId              = 100
dblQuantity            = 50.00
dblNet                 = 25000.00
dblGross               = 26000.00
dblTare                = 1000.00
dblUnitPrice           = 0.90
dblAmount              = 22500.00
dblForexRate           = 1.10             -- ✅ Updated
dblForexAmount         = 24750.00          -- ✅ Calculated (22,500 × 1.10)
dblPFunctionalFxRate   = 1.10             -- ✅ Updated (CHANGED)
intPriceCurrencyId     = 2
intPriceUOMId          = 15
intWeightItemUOMId     = 15
dblDeliveredQuantity   = 50.00            -- ✅ Updated (CHANGED)
dblDeliveredNet        = 25000.00         -- ✅ Updated (CHANGED)
dblDeliveredGross      = 26000.00         -- ✅ Updated (CHANGED)
dblDeliveredTare       = 1000.00          -- ✅ Updated (CHANGED)
```

---

### **3. tblICInventoryTransaction (NEW RECORDS)**

```sql
-- Transaction 1: Detail 1 - Cotton Bales
intInventoryTransactionId = 5001
intTransactionTypeId     = 22             -- Inbound Shipment
strTransactionId         = '1001'         -- Load ID
strTransactionNumber     = 'LS-2024-001'  -- Load Number
intItemId                = 100
intItemLocationId         = 1001
intItemUOMId             = 15            -- Pounds
dblQty                   = 50000.00      -- Net weight in lbs
dblCost                  = 0.935         -- Cost per lb (calculated: 46,750 / 50,000)
dblValue                 = 46750.00      -- Total cost in functional currency
intCurrencyId            = 1             -- USD (functional)
dblExchangeRate          = 1.00
intFOBPointId           = 1              -- Origin
intSourceLocationId      = 10
intInTransitSourceLocationId = 10
dtmDate                  = '2024-01-15'
ysnPosted                = 1

-- Transaction 2: Detail 2 - Cotton Bales
intInventoryTransactionId = 5002
intTransactionTypeId     = 22
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intItemId                = 100
intItemLocationId         = 1001
intItemUOMId             = 15
dblQty                   = 25000.00      -- Net weight in lbs
dblCost                  = 0.99          -- Cost per lb (calculated: 24,750 / 25,000)
dblValue                 = 24750.00      -- Total cost
intCurrencyId            = 1
dblExchangeRate          = 1.00
intFOBPointId           = 1
intSourceLocationId      = 10
intInTransitSourceLocationId = 10
dtmDate                  = '2024-01-15'
ysnPosted                = 1

-- Transaction 3: Freight Charge (Inventoried)
intInventoryTransactionId = 5003
intTransactionTypeId     = 22
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intItemId                = 200            -- Freight Charge Item
intItemLocationId         = 1001
intItemUOMId             = 15
dblQty                   = 75000.00      -- Total net weight (50,000 + 25,000)
dblCost                  = 0.0667        -- Freight cost per lb (5,000 / 75,000)
dblValue                 = 5000.00        -- Total freight
intCurrencyId            = 1
dblExchangeRate          = 1.00
intFOBPointId           = 1
intSourceLocationId      = 10
intInTransitSourceLocationId = 10
dtmDate                  = '2024-01-15'
ysnPosted                = 1
```

---

### **4. tblGLDetail (NEW GL ENTRIES)**

```sql
-- Batch ID: BATCH-2024-001-001

-- Entry 1: Inventory In-Transit (Debit) - Detail 1
intGLDetailId            = 6001
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 1200          -- Inventory In-Transit Account
dblDebit                 = 46750.00      -- Cost of Detail 1
dblCredit                = 0.00
strDescription           = 'Inbound Shipment - LS-2024-001 - Cotton Bales'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1             -- USD
dblExchangeRate          = 1.00

-- Entry 2: AP Clearing (Credit) - Detail 1
intGLDetailId            = 6002
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 2100          -- AP Clearing Account
dblDebit                 = 0.00
dblCredit                = 46750.00      -- Cost of Detail 1
strDescription           = 'Inbound Shipment - LS-2024-001 - AP Clearing - Cotton Bales'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 3: Inventory In-Transit (Debit) - Detail 2
intGLDetailId            = 6003
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 1200
dblDebit                 = 24750.00      -- Cost of Detail 2
dblCredit                = 0.00
strDescription           = 'Inbound Shipment - LS-2024-001 - Cotton Bales'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 4: AP Clearing (Credit) - Detail 2
intGLDetailId            = 6004
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 2100
dblDebit                 = 0.00
dblCredit                = 24750.00      -- Cost of Detail 2
strDescription           = 'Inbound Shipment - LS-2024-001 - AP Clearing - Cotton Bales'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 5: Inventory In-Transit (Debit) - Freight
intGLDetailId            = 6005
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 1200
dblDebit                 = 5000.00       -- Freight cost
dblCredit                = 0.00
strDescription           = 'Inbound Shipment - LS-2024-001 - Freight'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 6: AP Clearing (Credit) - Freight
intGLDetailId            = 6006
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 2100
dblDebit                 = 0.00
dblCredit                = 5000.00       -- Freight cost
strDescription           = 'Inbound Shipment - LS-2024-001 - AP Clearing - Freight'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 7: Freight Expense (Debit) - Insurance (Non-Inventoried)
intGLDetailId            = 6007
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 5100          -- Freight Expense Account
dblDebit                 = 1000.00       -- Insurance expense
dblCredit                = 0.00
strDescription           = 'Inbound Shipment - LS-2024-001 - Insurance'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- Entry 8: AP Clearing (Credit) - Insurance
intGLDetailId            = 6008
strBatchId               = 'BATCH-2024-001-001'
strTransactionId         = '1001'
strTransactionNumber     = 'LS-2024-001'
intAccountId             = 2100
dblDebit                 = 0.00
dblCredit                = 1000.00       -- Insurance expense
strDescription           = 'Inbound Shipment - LS-2024-001 - AP Clearing - Insurance'
dtmDate                  = '2024-01-15'
intFiscalYearPeriodId    = 1
intCurrencyId            = 1
dblExchangeRate          = 1.00

-- GL Summary:
-- Total Debit:  46,750 + 24,750 + 5,000 + 1,000 = 77,500
-- Total Credit: 46,750 + 24,750 + 5,000 + 1,000 = 77,500
-- ✅ Balanced
```

---

### **5. tblAPClearing (NEW AP CLEARING RECORDS)**

```sql
-- AP Clearing 1: Detail 1
intAPClearingId         = 7001
intTransactionType      = 4               -- Item
intLoadId               = 1001
intLoadDetailId         = 2001
intEntityVendorId       = 500             -- ABC Trading Co.
intAccountId            = 2100            -- AP Clearing Account
dblAmount               = 46750.00        -- Cost in functional currency
intCurrencyId           = 1               -- USD
dblExchangeRate         = 1.00
dtmDate                 = '2024-01-15'
ysnPosted               = 1

-- AP Clearing 2: Detail 2
intAPClearingId         = 7002
intTransactionType      = 4               -- Item
intLoadId               = 1001
intLoadDetailId         = 2002
intEntityVendorId       = 500
intAccountId            = 2100
dblAmount               = 24750.00
intCurrencyId           = 1
dblExchangeRate         = 1.00
dtmDate                 = '2024-01-15'
ysnPosted               = 1

-- AP Clearing 3: Freight Charge
intAPClearingId         = 7003
intTransactionType      = 5               -- Other Charges
intLoadId               = 1001
intLoadCostId           = 4001            -- Freight
intEntityVendorId       = 500
intAccountId            = 2100
dblAmount               = 5000.00
intCurrencyId           = 1
dblExchangeRate         = 1.00
dtmDate                 = '2024-01-15'
ysnPosted               = 1

-- AP Clearing 4: Insurance Charge
intAPClearingId         = 7004
intTransactionType      = 5               -- Other Charges
intLoadId               = 1001
intLoadCostId           = 4002            -- Insurance
intEntityVendorId       = 500
intAccountId            = 2100
dblAmount               = 1000.00
intCurrencyId           = 1
dblExchangeRate         = 1.00
dtmDate                 = '2024-01-15'
ysnPosted               = 1

-- Total AP Clearing: 46,750 + 24,750 + 5,000 + 1,000 = 77,500
```

---

### **6. tblICItemLocation (UPDATED INVENTORY BALANCES)**

```sql
intItemLocationId      = 1001
intItemId              = 100              -- Cotton Bales
intLocationId          = 10               -- Main Warehouse
dblQty                 = 5000.00          -- On-hand (unchanged until receipt)
dblInTransitInBoundQty = 75000.00         -- ✅ Updated: 50,000 + 25,000 (CHANGED)
dblLastCost            = 0.80             -- Last cost (unchanged)
```

---

### **7. tblAPBill (AP Voucher) - NEW RECORD**

```sql
intBillId              = 8001
strBillId              = 'VOUCHER-2024-001'
intTransactionType     = 1                -- Voucher
intEntityVendorId      = 500              -- ABC Trading Co.
intLocationId          = 10
intCurrencyId          = 1                -- USD
dblAmount              = 77500.00          -- Total: 46,750 + 24,750 + 5,000 + 1,000
dtmDate                = '2024-01-15'
ysnPosted              = 0                 -- Not posted yet (user can post separately)
intLoadId              = 1001             -- Linked to load
```

---

### **8. tblAPBillDetail (AP Voucher Details) - NEW RECORDS**

```sql
-- Voucher Detail 1: Detail 1
intBillDetailId        = 9001
intBillId              = 8001
intLoadId              = 1001
intLoadDetailId        = 2001
intItemId              = 100              -- Cotton Bales
dblQuantity            = 100.00           -- Bales
dblNetWeight           = 50000.00         -- Lbs
dblCost                = 46750.00         -- Total cost
intCurrencyId          = 1

-- Voucher Detail 2: Detail 2
intBillDetailId        = 9002
intBillId              = 8001
intLoadId              = 1001
intLoadDetailId        = 2002
intItemId              = 100
dblQuantity            = 50.00
dblNetWeight           = 25000.00
dblCost                = 24750.00
intCurrencyId          = 1

-- Voucher Detail 3: Freight
intBillDetailId        = 9003
intBillId              = 8001
intLoadId              = 1001
intLoadCostId          = 4001
intItemId              = 200              -- Freight Charge
dblAmount              = 5000.00
intCurrencyId          = 1

-- Voucher Detail 4: Insurance
intBillDetailId        = 9004
intBillId              = 8001
intLoadId              = 1001
intLoadCostId          = 4002
intItemId              = 201              -- Insurance Charge
dblAmount              = 1000.00
intCurrencyId          = 1
```

---

### **9. tblCTContractDetail (UPDATED CONTRACT BALANCES)**

```sql
-- Contract Detail 1
intContractDetailId    = 3001
intContractHeaderId    = 5001
intContractSeq         = 1
intItemId              = 100
dblQuantity            = 1000.00
dblAppliedQuantity     = 100.00           -- ✅ Updated: Applied 100 bales (CHANGED)
dblBalance             = 900.00           -- ✅ Updated: 1,000 - 100 = 900 (CHANGED)
dblCashPrice           = 0.85
intCurrencyId          = 2
intInvoiceCurrencyId   = 2
intPriceItemUOMId      = 15
dblRate                 = 1.10
intRateTypeId          = 1

-- Contract Detail 2
intContractDetailId    = 3002
intContractHeaderId    = 5002
intContractSeq         = 1
intItemId              = 100
dblQuantity            = 500.00
dblAppliedQuantity     = 50.00            -- ✅ Updated: Applied 50 bales (CHANGED)
dblBalance             = 450.00           -- ✅ Updated: 500 - 50 = 450 (CHANGED)
dblCashPrice           = 0.90
intCurrencyId          = 2
intInvoiceCurrencyId   = 2
intPriceItemUOMId      = 15
dblRate                 = 1.10
intRateTypeId          = 1
```

---

### **10. tblSMAuditLog (NEW AUDIT RECORD)**

```sql
intAuditLogId          = 10001
intKeyValue            = 1001             -- Load ID
strScreenName          = 'Logistics.view.ShipmentSchedule'
intEntityId            = 100              -- User who posted
strActionType          = 'Posted'
strActionIcon          = 'small-tree-modified'
dtmDate                = '2024-01-15 10:30:00'
strDetails             = ''
```

---

## Summary of Changes

### **Fields Updated:**
1. ✅ `tblLGLoad.ysnPosted` = 0 → 1
2. ✅ `tblLGLoad.intShipmentStatus` = 1 → 3 (In-Transit Inbound)
3. ✅ `tblLGLoad.dtmPostedDate` = NULL → '2024-01-15 10:30:00'
4. ✅ `tblLGLoadDetail.dblPFunctionalFxRate` = NULL → 1.10
5. ✅ `tblLGLoadDetail.dblForexRate` = NULL → 1.10
6. ✅ `tblLGLoadDetail.dblForexAmount` = NULL → Calculated
7. ✅ `tblLGLoadDetail.dblDeliveredQuantity` = 0 → Actual quantity
8. ✅ `tblICItemLocation.dblInTransitInBoundQty` = 0 → 75,000 lbs

### **New Records Created:**
1. ✅ 3 records in `tblICInventoryTransaction` (2 items + 1 freight)
2. ✅ 8 records in `tblGLDetail` (balanced entries)
3. ✅ 4 records in `tblAPClearing` (for payment processing)
4. ✅ 1 record in `tblAPBill` (AP Voucher)
5. ✅ 4 records in `tblAPBillDetail` (Voucher details)
6. ✅ 1 record in `tblSMAuditLog` (audit trail)

### **Financial Summary:**
- **Total Inventory Cost:** $71,500 (46,750 + 24,750)
- **Total Freight Cost:** $5,000 (inventoried)
- **Total Insurance Cost:** $1,000 (expense)
- **Total AP Clearing:** $77,500
- **GL Entries:** Balanced (Debit = Credit = $77,500)

---

## Cost Calculation Details

### **Detail 1 Cost Calculation:**
```
Contract Price:    0.85 EUR/lb
Forex Rate:        1.10 (EUR to USD)
Functional Price:  0.85 × 1.10 = 0.935 USD/lb
Net Weight:        50,000 lbs
Total Cost:        50,000 × 0.935 = 46,750 USD
```

### **Detail 2 Cost Calculation:**
```
Contract Price:    0.90 EUR/lb
Forex Rate:        1.10 (EUR to USD)
Functional Price:  0.90 × 1.10 = 0.99 USD/lb
Net Weight:        25,000 lbs
Total Cost:        25,000 × 0.99 = 24,750 USD
```

### **Freight Cost Allocation:**
```
Total Freight:     5,000 USD
Total Net Weight:  75,000 lbs (50,000 + 25,000)
Freight per lb:    5,000 / 75,000 = 0.0667 USD/lb
```

### **Total Inventory Cost:**
```
Detail 1:          46,750 USD
Detail 2:          24,750 USD
Freight:           5,000 USD
Total:             76,500 USD (inventory cost)
Insurance:         1,000 USD (expense, not inventoried)
```

---

## Verification Queries

### **Check GL Balance:**
```sql
SELECT 
    SUM(dblDebit) AS TotalDebit,
    SUM(dblCredit) AS TotalCredit,
    SUM(dblDebit) - SUM(dblCredit) AS Difference
FROM tblGLDetail
WHERE strBatchId = 'BATCH-2024-001-001'
-- Expected: TotalDebit = TotalCredit = 77,500
```

### **Check AP Clearing:**
```sql
SELECT 
    SUM(dblAmount) AS TotalAPClearing
FROM tblAPClearing
WHERE intLoadId = 1001
-- Expected: 77,500
```

### **Check In-Transit Quantity:**
```sql
SELECT 
    dblInTransitInBoundQty
FROM tblICItemLocation
WHERE intItemId = 100 AND intLocationId = 10
-- Expected: 75,000
```

### **Check Contract Balances:**
```sql
SELECT 
    intContractDetailId,
    dblQuantity,
    dblAppliedQuantity,
    dblBalance
FROM tblCTContractDetail
WHERE intContractDetailId IN (3001, 3002)
-- Expected: Applied quantities updated, balances decreased
```

---

*This sample data demonstrates the complete state of database tables before and after posting an inbound Load Shipment with FOB Origin.*


