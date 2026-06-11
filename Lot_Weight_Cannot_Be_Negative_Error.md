# "Lot weight cannot be negative" Error - Causes and Solutions

## Summary

The error message **"Lot weight cannot be negative"** occurs in the Load Shipment outbound screen when lot weight values (Gross, Tare, or Net) are negative or zero in the Lots grid.

---

## Root Cause

This error is triggered when:

1. **Lot weight fields are negative or zero:**
   - `dblNet` (Net Weight) ≤ 0
   - `dblGross` (Gross Weight) ≤ 0
   - `dblTare` (Tare Weight) < 0 (or causes Net to be negative)

2. **Weight calculation results in negative values:**
   - Net Weight = Gross Weight - Tare Weight
   - If Tare Weight > Gross Weight, Net Weight becomes negative

3. **Manual entry of negative values:**
   - User manually enters negative values in weight fields
   - System validates that weights cannot be negative

---

## When This Error Occurs

### **Common Scenarios:**

1. **Editing lot weights in the Lots grid:**
   - User edits `dblNet`, `dblGross`, or `dblTare` fields
   - Enters negative values or values that result in negative net weight

2. **Lot selection from inventory:**
   - When selecting a lot from inventory, weight calculations may result in negative values
   - Lot's weight per unit or tare per unit may be incorrect

3. **Weight recalculation:**
   - When quantity changes, weights are recalculated
   - If tare weight is greater than gross weight, net becomes negative

4. **Saving the Load Shipment:**
   - Validation runs before saving
   - Checks all lot weights for negative values

---

## Technical Details

### **Weight Fields in Lots Grid:**

The Lots grid (`grdLots`) contains these weight fields:
- **`dblGross`** - Gross Weight
- **`dblTare`** - Tare Weight  
- **`dblNet`** - Net Weight

### **Weight Calculation Logic:**

**From `onLotSelect` function (lines 5239-5306):**
```javascript
// When lot is selected, weights are calculated:
dblLotGross = dblScheduledQty * (dblTarePerQty + dblLotWeightPerQty);
dblLotTare = dblScheduledQty * dblTarePerQty;
dblLotNet = dblScheduledQty * dblLotWeightPerQty;
```

**Or from lot's existing weights:**
```javascript
dblLotGross = (records[0].get('dblGrossWeight') === 0) ? 
    records[0].get('dblUnPickedQty') * dblLotWeightPerQty : 
    records[0].get('dblGrossWeight');
dblLotTare = records[0].get('dblTareWeight');
dblLotNet = (records[0].get('dblNetWeight') === 0) ? 
    records[0].get('dblUnPickedQty') * dblLotWeightPerQty : 
    records[0].get('dblNetWeight');
```

### **Validation Logic:**

**From `onSaveClick` validation (lines 3263-3268):**
```javascript
if(row.get('dblNet')<=0.001 && row.dummy != true)
{
    iRely.Functions.showErrorDialog('Net weight should be more than zero.');
    bValid = false;
    return;
}
```

**Note:** The validation checks if `dblNet <= 0.001`, which means:
- Net weight must be **greater than 0.001**
- Negative values or zero will trigger the error

---

## Common Causes

### **1. Incorrect Tare Weight**

**Problem:**
- Tare weight is greater than or equal to gross weight
- Results in negative or zero net weight

**Example:**
- Gross Weight: 1000 kg
- Tare Weight: 1200 kg
- Net Weight: 1000 - 1200 = **-200 kg** ❌

**Solution:**
- Verify tare weight is less than gross weight
- Correct the tare weight value

---

### **2. Zero or Negative Weight Per Unit**

**Problem:**
- Lot's `dblWeightPerUnit` is zero or negative
- When multiplied by quantity, results in zero or negative net weight

**Example:**
- Quantity: 100 units
- Weight Per Unit: 0 or -5
- Net Weight: 100 × 0 = **0** ❌ or 100 × (-5) = **-500** ❌

**Solution:**
- Check lot's weight per unit in inventory
- Ensure it's a positive value

---

### **3. Incorrect Weight Per Quantity**

**Problem:**
- Lot's `dblWeightPerQty` or `dblTarePerQty` is incorrect
- Causes calculation errors

**Solution:**
- Verify lot's weight per quantity settings
- Correct in inventory lot master data

---

### **4. Manual Entry of Negative Values**

**Problem:**
- User manually enters negative values in weight fields
- System prevents saving

**Solution:**
- Enter positive values only
- Ensure Gross > Tare for valid Net weight

---

## Solutions

### **Solution 1: Correct Weight Values**

**Steps:**
1. Navigate to **Lots** tab in Load Shipment screen
2. Check the lot with negative weight
3. **Verify:**
   - Gross Weight > 0
   - Tare Weight < Gross Weight
   - Net Weight = Gross - Tare > 0
4. **Correct the values:**
   - Enter correct Gross Weight
   - Enter correct Tare Weight (must be less than Gross)
   - Net Weight will auto-calculate

---

### **Solution 2: Check Lot Master Data**

**Steps:**
1. Navigate to **Inventory → Lots**
2. Find the lot causing the issue
3. **Verify:**
   - `dblWeightPerUnit` > 0
   - `dblTarePerQty` < `dblWeightPerQty`
   - Gross Weight > Tare Weight
4. **Correct** if values are incorrect

---

### **Solution 3: Recalculate Weights**

**Steps:**
1. In the Lots grid, **remove the lot** (if not saved)
2. **Re-select the lot** from inventory
3. System will recalculate weights based on:
   - Lot's weight per unit
   - Quantity
   - Tare per quantity

---

### **Solution 4: Check Weight UOM**

**Problem:**
- Weight UOM mismatch may cause calculation errors
- Different UOMs may result in incorrect conversions

**Solution:**
1. Verify Weight UOM is correct
2. Ensure UOM conversion factors are correct
3. Use consistent UOM throughout

---

## Validation Rules

### **Weight Validation Rules:**

1. **Net Weight:**
   - Must be > 0.001
   - Cannot be negative or zero

2. **Gross Weight:**
   - Must be > 0
   - Should be > Tare Weight

3. **Tare Weight:**
   - Must be >= 0
   - Must be < Gross Weight

4. **Weight Relationship:**
   - Net Weight = Gross Weight - Tare Weight
   - This relationship must always hold true

---

## Database Fields

### **tblLGLoadDetailLot:**
- `dblGross` - Gross Weight (NUMERIC(18,6))
- `dblTare` - Tare Weight (NUMERIC(18,6))
- `dblNet` - Net Weight (NUMERIC(18,6))
- `dblLotQuantity` - Lot Quantity
- `intWeightUOMId` - Weight UOM ID

### **tblICLot (Inventory Lot):**
- `dblWeightPerQty` - Weight per quantity
- `dblTarePerQty` - Tare per quantity
- `dblWeight` - Lot weight
- `dblGrossWeight` - Gross weight
- `dblTareWeight` - Tare weight
- `dblNetWeight` - Net weight

---

## Prevention

### **Best Practices:**

1. **Validate lot data before selection:**
   - Ensure lot's weight per unit is positive
   - Verify tare weight is less than gross weight

2. **Use system calculations:**
   - Let system calculate weights from lot master data
   - Avoid manual entry when possible

3. **Check weight relationships:**
   - Always verify: Gross > Tare
   - Ensure Net = Gross - Tare > 0

4. **Regular data maintenance:**
   - Review lot master data regularly
   - Correct incorrect weight values

---

## Error Message Location

The validation occurs in:
- **File:** `ShipmentScheduleViewController.js`
- **Function:** `onSaveClick` (around line 3263)
- **Validation:** Checks `dblNet <= 0.001`

---

## Summary

**The error occurs because:**
- Lot weight (Net, Gross, or Tare) is negative or zero
- Weight calculations result in negative values
- Tare weight is greater than or equal to gross weight

**To resolve:**
1. Correct weight values in Lots grid
2. Verify lot master data (weight per unit, tare per quantity)
3. Ensure Gross > Tare for valid Net weight
4. Recalculate weights by re-selecting the lot

**To prevent:**
- Validate lot data before selection
- Use system calculations
- Maintain correct lot master data
- Check weight relationships (Gross > Tare)

---

*This document explains the causes and solutions for the "Lot weight cannot be negative" error in the Load Shipment outbound screen.*


