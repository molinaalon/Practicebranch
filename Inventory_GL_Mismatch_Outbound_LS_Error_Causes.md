# Inventory and GL Mismatch Error for Outbound LS - Causes and Solutions

## Summary

The error **"Inventory and GL mismatch for load shipment. Discrepancy found for outbound shipment. See Post Preview for details"** occurs when posting an outbound Load Shipment (LS) and the inventory transaction amounts do not match the General Ledger (GL) entry amounts. This is detected during the posting process when `uspGLBookEntries` validates the GL entries before booking them.

---

## Error Details

### **Error Code:** 80233

**Message:**
```
Inventory and GL mismatch for {Transaction Id}. Discrepancy of {#,##0.00} is found for {Transaction Type}.
```

**Specific Message for Outbound:**
```
Inventory and GL mismatch for load shipment. Discrepancy found for outbound shipment. See Post Preview for details
```

---

## When It's Detected

### **Posting Flow:**

```
1. User clicks "Post" on outbound Load Shipment
   ↓
2. System calls uspLGPostInventoryShipment
   ↓
3. System creates inventory transactions (via uspICPostCosting)
   ↓
4. System creates GL entries (via uspICCreateGLEntries)
   ↓
5. System calls uspGLBookEntries to book GL entries
   ↓
6. uspGLBookEntries calls uspICValidateICAmountVsGLAmount
   ↓
7. Validation compares IC amounts vs GL amounts
   ↓
8. If mismatch > threshold (0.05):
   - Error 80233 is thrown
   - Posting is rejected
   - User sees error message
```

---

## Root Causes

### **1. Cost Calculation Mismatch**

**Problem:** The cost used in inventory transactions doesn't match the cost used in GL entries.

**How Cost is Calculated for Inventory Transaction:**

**Location:** `uspLGPostInventoryShipment.sql` (lines 402-415)

```sql
dblCost = ISNULL(CASE 
    WHEN Lot.dblLastCost IS NULL
        THEN (
            SELECT TOP 1 dblLastCost
            FROM tblICItemPricing
            WHERE intItemId = LoadDetail.intItemId
                AND intItemLocationId = dbo.fnICGetItemLocation(...)
        )
    ELSE Lot.dblLastCost
END, 0) * CASE 
    WHEN Lot.intLotId IS NULL
        THEN ItemUOM.dblUnitQty
    ELSE LotItemUOM.dblUnitQty
END
```

**Cost Sources (in priority order):**
1. **Lot Last Cost** (`Lot.dblLastCost`) - if lot exists
2. **Item Pricing Last Cost** (`tblICItemPricing.dblLastCost`) - if lot cost is NULL
3. **Multiplied by UOM Quantity** - to convert to base UOM

**Common Issues:**
- Lot cost is outdated or incorrect
- Item pricing cost is outdated or incorrect
- UOM conversion factor is incorrect
- Cost was manually modified after lot/item pricing was set

---

### **2. GL Amount Calculation Mismatch**

**Problem:** The GL amount calculated from GL entries doesn't match the inventory transaction amount.

**How GL Amount is Calculated:**

**Location:** `uspICValidateICAmountVsGLAmount.sql` (lines 214-229)

```sql
SELECT
    strTransactionType = gd.strTransactionType
    ,dblGLAmount = SUM(ROUND(dblDebit - dblCredit, 2))
FROM tblGLDetail gd
    INNER JOIN tblGLAccount ga ON gd.intAccountId = ga.intAccountId
    INNER JOIN tblGLAccountSegmentMapping gs ON gs.intAccountId = ga.intAccountId
    INNER JOIN tblGLAccountSegment gm ON gm.intAccountSegmentId = gs.intAccountSegmentId
    INNER JOIN tblGLAccountCategory ac ON ac.intAccountCategoryId = gm.intAccountCategoryId
WHERE gd.strTransactionId = @strTransactionId
    AND gd.strBatchId = @strBatchId
    AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
    AND gd.ysnIsUnposted = 0
GROUP BY gd.strTransactionType
```

**Common Issues:**
- GL entries created with wrong amounts
- Rounding differences in GL entries
- Missing GL entries for some items
- Duplicate GL entries
- GL entries for wrong accounts (not Inventory category)

---

### **3. Quantity × Cost Calculation Issues**

**Problem:** The inventory amount calculation (`Qty × Cost + Value`) doesn't match GL amount.

**Inventory Amount Formula:**
```sql
dblICAmount = SUM(ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2))
```

**Components:**
- `dblQty` - Quantity (negative for outbound shipments)
- `dblCost` - Cost per unit (calculated as above)
- `dblValue` - Additional value (if any)

**Common Issues:**
- Quantity mismatch between inventory transaction and GL
- Cost mismatch (as described above)
- Additional value (`dblValue`) not reflected in GL
- Rounding differences in multiplication

---

### **4. Forex Rate Issues**

**Problem:** Forex rate used in cost calculation doesn't match forex rate used in GL entries.

**Forex Rate Used:**
**Location:** `uspLGPostInventoryShipment.sql` (line 440)

```sql
dblForexRate = ISNULL(LoadDetail.dblSFunctionalFxRate, 
    dbo.fnLGGetForexRateFromContract(CD.intContractDetailId, L.dtmScheduledDate))
```

**Common Issues:**
- Functional forex rate (`dblSFunctionalFxRate`) is incorrect or NULL
- Contract forex rate calculation returns different value
- Forex rate changed between transaction creation and posting
- Different forex rates used for different items in same shipment

---

### **5. UOM Conversion Issues**

**Problem:** UOM conversion factors cause cost calculation differences.

**UOM Conversion:**
- Cost is multiplied by `ItemUOM.dblUnitQty` or `LotItemUOM.dblUnitQty`
- This converts cost from item UOM to base UOM

**Common Issues:**
- UOM conversion factor is incorrect
- Different UOM conversion used in inventory vs GL
- Base UOM mismatch between systems

---

### **6. Lot Cost vs Item Cost Mismatch**

**Problem:** When lots are used, lot cost is used instead of item cost, but GL might be calculated using item cost.

**Logic:**
- If lot exists: Uses `Lot.dblLastCost`
- If lot doesn't exist: Uses `tblICItemPricing.dblLastCost`

**Common Issues:**
- Lot cost is different from item cost
- GL entries created using item cost instead of lot cost
- Lot cost was updated after GL entries were created
- Multiple lots with different costs in same shipment

---

### **7. Missing or Incorrect GL Account Mapping**

**Problem:** GL entries are created for wrong accounts or accounts are not properly mapped.

**Account Used:**
```sql
intAccountId = dbo.fnGetItemGLAccount(t.intItemId, t.intItemLocationId, 'Inventory')
```

**Common Issues:**
- Item GL account is not set up correctly
- Location-specific account mapping is incorrect
- Account category is not 'Inventory' or 'Inventory In-Transit'
- Account was changed after transaction was created

---

### **8. Rounding Differences**

**Problem:** Rounding in calculations causes small discrepancies.

**Threshold:** Default 0.05 (5 cents)

**Common Issues:**
- Currency conversion rounding
- Quantity × Cost rounding
- Multiple rounding operations compound differences
- Different rounding methods used in IC vs GL

---

### **9. Transaction Value Field**

**Problem:** Additional value (`dblValue`) in inventory transaction is not reflected in GL.

**Formula Includes:**
```sql
dblICAmount = (Qty × Cost) + dblValue
```

**Common Issues:**
- `dblValue` is set but not included in GL entries
- `dblValue` calculation is incorrect
- `dblValue` should be zero but isn't

---

### **10. Post Preview Data Issues**

**Problem:** The Post Preview shows discrepancies that need to be investigated.

**What to Check in Post Preview:**
- Compare IC Amount vs GL Amount by transaction type
- Check for missing GL entries
- Verify account mappings
- Check cost calculations
- Verify quantities

---

## How to Diagnose

### **Step 1: Check Post Preview**

**Action:** Review the Post Preview details before posting

**What to Look For:**
- IC Amount vs GL Amount comparison
- Transaction types with discrepancies
- Account mappings
- Cost calculations

---

### **Step 2: Verify Cost Calculations**

**Query to Check Inventory Transaction Cost:**
```sql
SELECT 
    t.strTransactionId,
    t.intItemId,
    t.dblQty,
    t.dblCost,
    t.dblValue,
    dblICAmount = ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2),
    Lot.dblLastCost,
    ItemPricing.dblLastCost
FROM tblICInventoryTransaction t
LEFT JOIN tblICLot Lot ON Lot.intLotId = t.intLotId
LEFT JOIN tblICItemPricing ItemPricing ON ItemPricing.intItemId = t.intItemId
    AND ItemPricing.intItemLocationId = t.intItemLocationId
WHERE t.strTransactionId = 'LS-XXXXX'
    AND t.ysnIsUnposted = 0
```

---

### **Step 3: Verify GL Amounts**

**Query to Check GL Amount:**
```sql
SELECT 
    gd.strTransactionId,
    gd.strTransactionType,
    dblGLAmount = SUM(ROUND(gd.dblDebit - gd.dblCredit, 2)),
    ac.strAccountCategory
FROM tblGLDetail gd
INNER JOIN tblGLAccount ga ON gd.intAccountId = ga.intAccountId
INNER JOIN tblGLAccountSegmentMapping gs ON gs.intAccountId = ga.intAccountId
INNER JOIN tblGLAccountSegment gm ON gm.intAccountSegmentId = gs.intAccountSegmentId
INNER JOIN tblGLAccountCategory ac ON ac.intAccountCategoryId = gm.intAccountCategoryId
WHERE gd.strTransactionId = 'LS-XXXXX'
    AND gd.strBatchId = 'BATCH-XXXXX'
    AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
    AND gd.ysnIsUnposted = 0
GROUP BY gd.strTransactionId, gd.strTransactionType, ac.strAccountCategory
```

---

### **Step 4: Compare IC vs GL**

**Query to Compare:**
```sql
-- IC Amount
SELECT 
    'IC' AS Source,
    strTransactionId,
    dblAmount = SUM(ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2))
FROM tblICInventoryTransaction t
WHERE t.strTransactionId = 'LS-XXXXX'
    AND t.ysnIsUnposted = 0
GROUP BY strTransactionId

UNION ALL

-- GL Amount
SELECT 
    'GL' AS Source,
    gd.strTransactionId,
    dblAmount = SUM(ROUND(gd.dblDebit - gd.dblCredit, 2))
FROM tblGLDetail gd
INNER JOIN tblGLAccount ga ON gd.intAccountId = ga.intAccountId
INNER JOIN tblGLAccountSegmentMapping gs ON gs.intAccountId = ga.intAccountId
INNER JOIN tblGLAccountSegment gm ON gm.intAccountSegmentId = gs.intAccountSegmentId
INNER JOIN tblGLAccountCategory ac ON ac.intAccountCategoryId = gm.intAccountCategoryId
WHERE gd.strTransactionId = 'LS-XXXXX'
    AND gd.strBatchId = 'BATCH-XXXXX'
    AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
    AND gd.ysnIsUnposted = 0
GROUP BY gd.strTransactionId
```

---

## Solutions

### **Solution 1: Fix Cost at Source**

**If Issue is Lot Cost:**
1. Review lot cost in lot master
2. Update lot cost if incorrect
3. Recalculate lot cost if needed
4. Re-post the shipment

**If Issue is Item Cost:**
1. Review item pricing last cost
2. Update item pricing if incorrect
3. Run cost recalculation if needed
4. Re-post the shipment

---

### **Solution 2: Fix GL Entries (If FYP is Open)**

**If Fiscal Year Period is Open:**

1. **Run Fix Procedure:**
```sql
EXEC uspICFixICvsGLAmountDisrecpany
    @dtmTargetOpenDate = '2024-01-01',  -- Use current open date
    @strType = 'Outbound Shipment',     -- Transaction type
    @intMonth = NULL,
    @intYear = NULL
```

2. **Or Manually Update GL Entries:**
```sql
-- Calculate difference
DECLARE @Difference NUMERIC(18,6)
SELECT @Difference = 
    (SELECT SUM(ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2))
     FROM tblICInventoryTransaction t
     WHERE t.strTransactionId = 'LS-XXXXX' AND t.ysnIsUnposted = 0)
    -
    (SELECT SUM(ROUND(gd.dblDebit - gd.dblCredit, 2))
     FROM tblGLDetail gd
     INNER JOIN tblGLAccount ga ON gd.intAccountId = ga.intAccountId
     -- ... join to account category ...
     WHERE gd.strTransactionId = 'LS-XXXXX' 
       AND gd.strBatchId = 'BATCH-XXXXX'
       AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
       AND gd.ysnIsUnposted = 0)

-- Update GL entries to match IC
UPDATE gd
SET gd.dblDebit = CASE 
    WHEN gd.dblDebit <> 0 THEN gd.dblDebit + @Difference
    ELSE gd.dblDebit 
END,
    gd.dblCredit = CASE 
    WHEN gd.dblCredit <> 0 THEN gd.dblCredit - @Difference
    ELSE gd.dblCredit 
END
FROM tblGLDetail gd
-- ... join to account category ...
WHERE gd.strTransactionId = 'LS-XXXXX'
  AND gd.strBatchId = 'BATCH-XXXXX'
  AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
```

---

### **Solution 3: Unpost and Re-post**

**If Issue Can't be Fixed:**

1. **Unpost the shipment** (if already posted)
2. **Fix the root cause** (cost, forex rate, etc.)
3. **Re-post the shipment**

**Note:** Only unpost if FYP is still open

---

### **Solution 4: Verify Account Mappings**

**Check Item GL Account:**
```sql
SELECT 
    i.strItemNo,
    il.intLocationId,
    cl.strLocationName,
    dbo.fnGetItemGLAccount(i.intItemId, il.intItemLocationId, 'Inventory') AS InventoryAccountId,
    ga.strAccountId,
    ga.strDescription
FROM tblICItem i
INNER JOIN tblICItemLocation il ON il.intItemId = i.intItemId
INNER JOIN tblSMCompanyLocation cl ON cl.intCompanyLocationId = il.intLocationId
LEFT JOIN tblGLAccount ga ON ga.intAccountId = dbo.fnGetItemGLAccount(i.intItemId, il.intItemLocationId, 'Inventory')
WHERE i.intItemId = @ItemId
  AND il.intLocationId = @LocationId
```

**Fix:** Update item location GL account mapping if incorrect

---

### **Solution 5: Check Forex Rates**

**Verify Functional Forex Rate:**
```sql
SELECT 
    LD.intLoadDetailId,
    LD.dblSFunctionalFxRate,
    dbo.fnLGGetForexRateFromContract(CD.intContractDetailId, L.dtmScheduledDate) AS CalculatedRate
FROM tblLGLoadDetail LD
INNER JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId
INNER JOIN tblCTContractDetail CD ON CD.intContractDetailId = LD.intSContractDetailId
WHERE L.strLoadNumber = 'LS-XXXXX'
```

**Fix:** Update functional forex rate if incorrect or recalculate from contract

---

## Prevention

### **Best Practices:**

1. **Verify Costs Before Posting:**
   - Check lot costs are current
   - Verify item pricing costs
   - Review cost calculations in Post Preview

2. **Verify Account Mappings:**
   - Ensure item GL accounts are set up correctly
   - Verify location-specific account mappings
   - Check account categories are correct

3. **Verify Forex Rates:**
   - Check functional forex rates are set
   - Verify contract forex rate calculations
   - Ensure rates are current

4. **Review Post Preview:**
   - Always review Post Preview before posting
   - Check for discrepancies
   - Investigate any differences

5. **Regular Reconciliation:**
   - Run `uspICCompareValuationVsGL` regularly
   - Monitor for discrepancies early
   - Fix issues while FYP is open

---

## Common Scenarios

### **Scenario 1: Lot Cost is Zero or NULL**

**Symptom:** Mismatch occurs because lot cost is missing

**Solution:**
- Update lot cost from item pricing
- Or set lot cost manually
- Re-post shipment

---

### **Scenario 2: Item Pricing Cost is Outdated**

**Symptom:** Cost used doesn't reflect current market value

**Solution:**
- Update item pricing last cost
- Run cost recalculation
- Re-post shipment

---

### **Scenario 3: Forex Rate Changed**

**Symptom:** Functional forex rate doesn't match contract rate

**Solution:**
- Recalculate functional forex rate
- Update load detail with correct rate
- Re-post shipment

---

### **Scenario 4: UOM Conversion Factor Changed**

**Symptom:** Cost calculation differs due to UOM conversion

**Solution:**
- Verify UOM conversion factors
- Update if incorrect
- Re-post shipment

---

### **Scenario 5: Multiple Lots with Different Costs**

**Symptom:** Some lots have different costs causing mismatch

**Solution:**
- Verify all lot costs are correct
- Standardize lot costs if needed
- Re-post shipment

---

## Summary

### **Key Points:**

1. **Error Occurs:** When posting outbound LS, validation detects IC amount ≠ GL amount

2. **Main Causes:**
   - Cost calculation mismatch (lot cost vs item cost)
   - GL amount calculation mismatch
   - Forex rate issues
   - UOM conversion issues
   - Account mapping issues
   - Rounding differences

3. **Detection:** Happens in `uspGLBookEntries` when it calls `uspICValidateICAmountVsGLAmount`

4. **Threshold:** Default 0.05 (5 cents) - differences below this are ignored

5. **Solutions:**
   - Fix cost at source (lot/item pricing)
   - Fix GL entries (if FYP open)
   - Unpost and re-post
   - Verify account mappings
   - Check forex rates

6. **Prevention:**
   - Verify costs before posting
   - Review Post Preview
   - Regular reconciliation
   - Proper account setup

---

*This document explains what causes the Inventory and GL mismatch error when posting outbound Load Shipments and how to diagnose and fix it.*


