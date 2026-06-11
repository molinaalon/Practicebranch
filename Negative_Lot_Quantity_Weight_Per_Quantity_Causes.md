# Negative Lot Quantity and Weight Per Quantity - Causes and Solutions

## Summary

Negative values for **lot quantity** (`dblQty`) and **weight per quantity** (`dblWeightPerQty`) can occur in the system under specific conditions. This document explains the causes and how to resolve them.

---

## Root Causes

### **1. Negative Lot Quantity (`dblQty < 0`)**

**Causes:**

1. **"Allow Negative Inventory" is Enabled:**
   - Item-location setting: `tblICItemLocation.intAllowNegativeInventory = 1`
   - System allows shipping/reducing more stock than available
   - Results in negative lot quantity

2. **Unposting Transactions:**
   - When unposting inventory receipts or adjustments
   - If lot had zero quantity, unposting creates negative quantity
   - Code reference: `uspICUnpostLotIn.sql` (lines 163-196)

3. **Stock Reduction Exceeds Available:**
   - Shipping more quantity than lot has available
   - If negative inventory is allowed, quantity goes negative
   - Code reference: `uspICPostLot.sql` (line 98: `IF (ISNULL(@dblQty, 0) < 0)`)

4. **Data Correction/Adjustment:**
   - Manual inventory adjustments that reduce quantity below zero
   - Opening inventory entries with negative values

**Code Evidence:**
```98:100:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspICPostLot.sql
IF (ISNULL(@dblQty, 0) < 0)
BEGIN 
    SET @dblReduceQty = ISNULL(@dblQty, 0)
```

```823:828:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspICCreateUpdateLotNumber.sql
WHEN ISNULL(LotMaster.dblQty, 0) < 0 AND LotToUpdate.dblQty > 0 THEN 														
    CASE	WHEN ISNULL(LotToUpdate.intWeightUOMId, 0) <> 0 THEN
        CASE WHEN LotToUpdate.intWeightUOMId = LotToUpdate.intItemUOMId THEN 1 ELSE
        dbo.fnCalculateWeightUnitQty(LotToUpdate.dblQty, LotToUpdate.dblWeight) END
    ELSE 0 
    END
```

---

### **2. Negative Weight Per Quantity (`dblWeightPerQty < 0`)**

**Causes:**

1. **Calculation from Negative Quantity:**
   - Formula: `dblWeightPerQty = dblWeight / dblQty`
   - If `dblQty` is negative and `dblWeight` is positive, result is negative
   - If `dblQty` is negative and `dblWeight` is negative, result is positive

2. **Weight Per Quantity Calculation Function:**
   ```1:22:i21_sqlscriptsWaMa/i21Database/dbo/Functions/fnCalculateWeightUnitQty.sql
   CREATE FUNCTION [dbo].[fnCalculateWeightUnitQty] (
       @dblQty AS NUMERIC(38,20)
       ,@dblTotalWeight AS NUMERIC(38,20)
   )
   RETURNS NUMERIC(38, 20) 
   AS
   BEGIN 
       DECLARE @result AS NUMERIC(38, 20)
               ,@calculatedValue AS NUMERIC(38, 20)
   
       -- The formula is Total Weight / Qty
       -- If Qty is zero or null, return zero. 
       SET @calculatedValue = 
               CASE		WHEN ISNULL(@dblQty, 0) = 0 THEN 
                              0.0
                       ELSE
                           dbo.fnDivide(@dblTotalWeight, @dblQty) 
               END
   
       RETURN @calculatedValue
   END
   ```
   - **If `@dblQty` is negative:** Result will be negative (if weight is positive)
   - **If `@dblQty` is zero:** Result is 0.0

3. **Lot Update Logic:**
   - When lot quantity is negative and new stock is added
   - System recalculates `dblWeightPerQty` using `fnCalculateWeightUnitQty`
   - If existing quantity is negative, calculation can result in negative weight per quantity

**Code Evidence:**
```811:828:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspICCreateUpdateLotNumber.sql
,dblWeightPerQty		=   CASE	
                                -- Allow the wgt per qty to change if qty is zero or negative (if negative stock is allowed)
                                WHEN ISNULL(LotMaster.dblQty, 0) = 0 THEN 														
                                    CASE	WHEN ISNULL(LotToUpdate.intWeightUOMId, 0) <> 0 THEN
                                                CASE WHEN LotToUpdate.intWeightUOMId = LotToUpdate.intItemUOMId THEN 1 ELSE
                                                    CASE WHEN @decimalDifference < 0.000001  AND  @intSourceTransactionTypeId = @intTransactionType_Adjustment 
                                                                THEN ROUND(dbo.fnCalculateWeightUnitQty(LotToUpdate.dblQty, LotToUpdate.dblWeight),6)
                                                        ELSE dbo.fnCalculateWeightUnitQty(LotToUpdate.dblQty, LotToUpdate.dblWeight) 
                                                        END
                                                END
                                            ELSE 0 
                                    END 
                                WHEN ISNULL(LotMaster.dblQty, 0) < 0 AND LotToUpdate.dblQty > 0 THEN 														
                                    CASE	WHEN ISNULL(LotToUpdate.intWeightUOMId, 0) <> 0 THEN
                                                CASE WHEN LotToUpdate.intWeightUOMId = LotToUpdate.intItemUOMId THEN 1 ELSE
                                                dbo.fnCalculateWeightUnitQty(LotToUpdate.dblQty, LotToUpdate.dblWeight) END
                                            ELSE 0 
                                    END
```

---

## How Negative Values Occur

### **Scenario 1: Negative Inventory Allowed**

**Step-by-Step:**
1. Lot has 100 units (quantity = 100)
2. User ships 150 units (more than available)
3. If `intAllowNegativeInventory = 1`:
   - System allows the transaction
   - Lot quantity becomes: 100 - 150 = **-50** ❌
4. If lot weight was 5000 lbs:
   - `dblWeightPerQty = 5000 / (-50) = -100` ❌ (negative)

**Code Reference:**
```1394:1403:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspMFPickWorkOrder.sql
/* Set 0 if Allow Negative is set to True. */
- CASE WHEN ItemLocation.intAllowNegativeInventory = 1 THEN 0 
     ELSE ISNULL((SELECT SUM(dbo.fnMFConvertQuantityToTargetItemUOM(SR.intItemUOMId, ISNULL(L1.intWeightUOMId, L1.intItemUOMId), ISNULL(SR.dblQty, 0)))
             FROM tblICStockReservation SR
             JOIN dbo.tblICLot L1 ON SR.intLotId = L1.intLotId
             WHERE SR.intLotId = L.intLotId
               AND SR.intTransactionId <> @intWorkOrderId
               AND SR.strTransactionId <> @strWorkOrderNo
               AND ISNULL(ysnPosted, 0) = 0), 0)
    END
```

---

### **Scenario 2: Unposting Creates Negative Quantity**

**Step-by-Step:**
1. Lot has 0 quantity (fully shipped)
2. User unposts the shipment transaction
3. System reduces quantity: 0 - (shipped qty) = **negative quantity** ❌
4. Weight per quantity recalculates with negative quantity

**Code Reference:**
```163:196:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspICUnpostLotIn.sql
-- If there are out records, create a negative stock cost bucket 
INSERT INTO dbo.tblICInventoryLot (
    -- ... fields ...
    ,dblStockIn = 0 
    ,dblStockOut = ABS(ISNULL(OutTransactions.dblQty, 0))
    -- ... creates negative stock bucket ...
)
```

---

### **Scenario 3: Weight Per Quantity Calculation**

**Formula:**
```
dblWeightPerQty = dblWeight / dblQty
```

**Examples:**

1. **Normal Case:**
   - `dblQty = 100`, `dblWeight = 5000`
   - `dblWeightPerQty = 5000 / 100 = 50` ✅

2. **Negative Quantity:**
   - `dblQty = -50`, `dblWeight = 5000`
   - `dblWeightPerQty = 5000 / (-50) = -100` ❌

3. **Negative Quantity and Negative Weight:**
   - `dblQty = -50`, `dblWeight = -5000`
   - `dblWeightPerQty = (-5000) / (-50) = 100` ✅ (positive)

4. **Zero Quantity:**
   - `dblQty = 0`, `dblWeight = 5000`
   - `dblWeightPerQty = 0` (function returns 0 when qty is zero)

---

## Common Scenarios

### **Scenario 1: Shipment Exceeds Available Stock**

**Problem:**
- Lot has 100 units available
- User creates shipment for 150 units
- Negative inventory is allowed
- Result: `dblQty = -50`, `dblWeightPerQty = negative`

**Solution:**
- Receive additional stock to bring quantity positive
- Or correct the shipment quantity to match available stock

---

### **Scenario 2: Unposting Zero Quantity Lot**

**Problem:**
- Lot quantity is 0 (fully shipped)
- User unposts the shipment
- System creates negative quantity
- Weight per quantity becomes negative

**Solution:**
- Post a receipt to bring quantity positive
- Or correct the lot quantity manually

---

### **Scenario 3: Incorrect Weight Data**

**Problem:**
- Lot has negative quantity
- Weight is positive
- System calculates: `dblWeightPerQty = Weight / (-Qty) = negative`

**Solution:**
- Fix the lot quantity first (receive stock)
- Weight per quantity will recalculate correctly

---

## Solutions

### **Solution 1: Check "Allow Negative Inventory" Setting**

**Steps:**
1. Navigate to **Inventory → Item Locations**
2. Find the item-location combination
3. Check `intAllowNegativeInventory` field
4. **If enabled:** Disable it to prevent negative quantities
5. **If disabled but still getting negatives:** Check for data issues

**Query:**
```sql
SELECT 
    IL.intItemId,
    I.strItemNo,
    IL.intLocationId,
    LOC.strLocationName,
    IL.intAllowNegativeInventory
FROM tblICItemLocation IL
JOIN tblICItem I ON I.intItemId = IL.intItemId
JOIN tblSMCompanyLocation LOC ON LOC.intCompanyLocationId = IL.intLocationId
WHERE IL.intItemId = @intItemId
  AND IL.intLocationId = @intLocationId
```

---

### **Solution 2: Fix Negative Lot Quantity**

**Option A: Receive Stock (Recommended)**
1. Create an **Inventory Receipt** or **Inventory Adjustment**
2. Add quantity to the lot to bring it positive
3. System will recalculate `dblWeightPerQty` automatically

**Option B: Manual Correction (If Allowed)**
```sql
-- Check current values
SELECT 
    intLotId,
    strLotNumber,
    dblQty,
    dblWeight,
    dblWeightPerQty
FROM tblICLot
WHERE intLotId = @intLotId

-- Update quantity (use with caution)
UPDATE tblICLot
SET dblQty = ABS(dblQty)  -- Make quantity positive
WHERE intLotId = @intLotId
  AND dblQty < 0

-- Weight per quantity will recalculate on next transaction
```

---

### **Solution 3: Fix Negative Weight Per Quantity**

**Steps:**
1. **First, fix the quantity** (see Solution 2)
2. **Then, let system recalculate:**
   - Post a receipt or adjustment
   - System will recalculate `dblWeightPerQty` using `fnCalculateWeightUnitQty`
   - Formula: `dblWeightPerQty = dblWeight / dblQty`

**Manual Recalculation (If Needed):**
```sql
-- Recalculate weight per quantity
UPDATE Lot
SET dblWeightPerQty = CASE 
    WHEN dblQty = 0 THEN 0
    WHEN dblQty < 0 AND dblWeight < 0 THEN ABS(dblWeight) / ABS(dblQty)
    WHEN dblQty < 0 AND dblWeight > 0 THEN -(dblWeight / ABS(dblQty))
    ELSE dbo.fnCalculateWeightUnitQty(dblQty, dblWeight)
END
FROM tblICLot Lot
WHERE Lot.intLotId = @intLotId
  AND (Lot.dblWeightPerQty < 0 OR Lot.dblQty < 0)
```

---

### **Solution 4: Prevent Negative Quantities**

**Best Practices:**
1. **Disable "Allow Negative Inventory":**
   - Set `intAllowNegativeInventory = 0` for item-locations
   - System will prevent shipping more than available

2. **Validate Before Shipping:**
   - Check available quantity before creating shipments
   - Ensure shipment quantity ≤ available quantity

3. **Monitor Lot Quantities:**
   - Run reports to identify negative quantities
   - Fix them promptly

**Query to Find Negative Quantities:**
```sql
SELECT 
    L.intLotId,
    L.strLotNumber,
    I.strItemNo,
    LOC.strLocationName,
    L.dblQty,
    L.dblWeight,
    L.dblWeightPerQty,
    IL.intAllowNegativeInventory
FROM tblICLot L
JOIN tblICItem I ON I.intItemId = L.intItemId
JOIN tblSMCompanyLocation LOC ON LOC.intCompanyLocationId = L.intLocationId
JOIN tblICItemLocation IL ON IL.intItemId = L.intItemId 
    AND IL.intLocationId = L.intLocationId
WHERE L.dblQty < 0
   OR L.dblWeightPerQty < 0
ORDER BY L.dblQty ASC
```

---

## Weight Per Quantity Calculation Logic

### **Function: `fnCalculateWeightUnitQty`**

**Formula:**
```
dblWeightPerQty = dblTotalWeight / dblQty
```

**Behavior:**
- **If `dblQty = 0`:** Returns `0.0`
- **If `dblQty > 0` and `dblWeight > 0`:** Returns positive value ✅
- **If `dblQty < 0` and `dblWeight > 0`:** Returns negative value ❌
- **If `dblQty < 0` and `dblWeight < 0`:** Returns positive value ✅

**Code:**
```14:19:i21_sqlscriptsWaMa/i21Database/dbo/Functions/fnCalculateWeightUnitQty.sql
SET @calculatedValue = 
        CASE		WHEN ISNULL(@dblQty, 0) = 0 THEN 
                    0.0
                ELSE
                    dbo.fnDivide(@dblTotalWeight, @dblQty) 
        END
```

---

## When System Allows Negative Quantities

### **Conditions:**

1. **Item-Location Setting:**
   - `tblICItemLocation.intAllowNegativeInventory = 1`
   - Allows negative stock for that item-location combination

2. **Stock Reduction:**
   - When reducing stock (shipping, adjusting out)
   - If available quantity is insufficient
   - System allows if negative inventory is enabled

3. **Unposting:**
   - When unposting transactions that reduced stock
   - Can create negative quantities if lot was at zero

---

## Database Fields

### **tblICLot:**
- `dblQty` - Lot quantity (can be negative if allowed)
- `dblWeight` - Lot total weight
- `dblWeightPerQty` - Weight per quantity (calculated: Weight / Qty)
- `dblTarePerQty` - Tare per quantity

### **tblICItemLocation:**
- `intAllowNegativeInventory` - Flag to allow negative inventory (0 = No, 1 = Yes)

---

## Prevention

### **Best Practices:**

1. **Disable Negative Inventory:**
   - Set `intAllowNegativeInventory = 0` for all item-locations
   - Prevents negative quantities from occurring

2. **Validate Before Transactions:**
   - Check available quantity before shipping
   - Ensure sufficient stock exists

3. **Monitor and Fix:**
   - Run queries to find negative quantities
   - Fix them by receiving stock or adjusting

4. **Regular Data Maintenance:**
   - Review lot quantities regularly
   - Correct negative quantities promptly

---

## Diagnostic Queries

### **Find Lots with Negative Quantity:**
```sql
SELECT 
    L.intLotId,
    L.strLotNumber,
    I.strItemNo,
    LOC.strLocationName,
    L.dblQty,
    L.dblWeight,
    L.dblWeightPerQty,
    CASE WHEN L.dblQty < 0 THEN 'Negative Quantity' ELSE 'OK' END AS Status
FROM tblICLot L
JOIN tblICItem I ON I.intItemId = L.intItemId
JOIN tblSMCompanyLocation LOC ON LOC.intCompanyLocationId = L.intLocationId
WHERE L.dblQty < 0
ORDER BY L.dblQty ASC
```

### **Find Lots with Negative Weight Per Quantity:**
```sql
SELECT 
    L.intLotId,
    L.strLotNumber,
    I.strItemNo,
    L.dblQty,
    L.dblWeight,
    L.dblWeightPerQty,
    CASE 
        WHEN L.dblQty < 0 THEN 'Negative Qty'
        WHEN L.dblWeightPerQty < 0 THEN 'Negative Weight Per Qty'
        ELSE 'OK'
    END AS Issue
FROM tblICLot L
JOIN tblICItem I ON I.intItemId = L.intItemId
WHERE L.dblWeightPerQty < 0
   OR (L.dblQty < 0 AND L.dblWeight > 0)
ORDER BY L.dblWeightPerQty ASC
```

### **Check Item-Location Negative Inventory Setting:**
```sql
SELECT 
    IL.intItemId,
    I.strItemNo,
    IL.intLocationId,
    LOC.strLocationName,
    IL.intAllowNegativeInventory,
    CASE 
        WHEN IL.intAllowNegativeInventory = 1 THEN 'Negative Allowed'
        ELSE 'Negative Not Allowed'
    END AS Setting
FROM tblICItemLocation IL
JOIN tblICItem I ON I.intItemId = IL.intItemId
JOIN tblSMCompanyLocation LOC ON LOC.intCompanyLocationId = IL.intLocationId
WHERE IL.intAllowNegativeInventory = 1
ORDER BY I.strItemNo, LOC.strLocationName
```

---

## Summary

### **Negative Lot Quantity Causes:**
1. ✅ "Allow Negative Inventory" is enabled
2. ✅ Unposting transactions when lot is at zero
3. ✅ Shipping more than available stock
4. ✅ Manual adjustments

### **Negative Weight Per Quantity Causes:**
1. ✅ Calculated from negative quantity: `Weight / (-Qty) = negative`
2. ✅ Formula: `dblWeightPerQty = dblWeight / dblQty`
3. ✅ If quantity is negative and weight is positive, result is negative

### **Solutions:**
1. ✅ **Disable negative inventory** at item-location level
2. ✅ **Receive stock** to bring quantity positive
3. ✅ **Let system recalculate** weight per quantity after fixing quantity
4. ✅ **Monitor and fix** negative quantities regularly

### **Key Points:**
- Negative quantities occur when "Allow Negative Inventory" is enabled
- Weight per quantity becomes negative when calculated from negative quantity
- Fix quantity first, then weight per quantity will recalculate
- Prevention: Disable negative inventory and validate before shipping

---

*This document explains why lot quantity and weight per quantity can be negative and provides solutions to fix and prevent them.*


