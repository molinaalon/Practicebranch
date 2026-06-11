# FOB Origin and Tax Group in Inventory Receipt - Rule Analysis

## Summary

**Answer: No, there is NO rule in the code that automatically sets tax group to blank or NULL when FOB Point is "Origin" in Inventory Receipt.**

The tax group is passed directly from Load Shipment to Inventory Receipt regardless of FOB Point. However, the tax group determination logic does consider FOB Point when determining which tax group to use.

---

## Current Implementation

### **Tax Group Transfer (No FOB-Based Filtering)**

**Stored Procedure: `uspLGProcessToInventoryReceipt`**

The tax group is passed directly without any conditional logic based on FOB Point:

```191:193:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGProcessToInventoryReceipt.sql
,[intTaxGroupId] = LD.intTaxGroupId
,[strTaxPoint] = L.strTaxPoint
,[intTaxLocationId] = L.intTaxLocationId
```

**Key Point:** There is **NO** conditional statement like:
```sql
-- THIS DOES NOT EXIST IN THE CODE:
,[intTaxGroupId] = CASE WHEN L.strFobPoint = 'Origin' THEN NULL ELSE LD.intTaxGroupId END
```

---

## Tax Group Determination Logic (FOB-Aware)

### **Function: `fnGetTaxGroupIdForVendor`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Functions\fnGetTaxGroupIdForVendor.sql`

**FOB-Based Logic:**

1. **Company Location Tax Group (FOB = Destination):**
   ```346:347:i21_sqlscriptsWaMa/i21Database/dbo/Functions/fnGetTaxGroupIdForVendor.sql
   IF ISNULL(@TaxGroupId,0) <> 0 AND (@FOB = 'destination' OR LEN(@FOB) < 1)
       RETURN @TaxGroupId;
   ```
   - Returns Company Location tax group when FOB = 'destination'

2. **Vendor Location Tax Group (FOB = Origin):**
   ```362:363:i21_sqlscriptsWaMa/i21Database/dbo/Functions/fnGetTaxGroupIdForVendor.sql
   IF ISNULL(@TaxGroupId,0) <> 0 AND (@FOB = 'origin' OR LEN(@FOB) < 1)
       RETURN @TaxGroupId;
   ```
   - Returns Vendor Location tax group when FOB = 'origin'
   - **If vendor location has no tax group configured, returns NULL**

3. **Fallback:**
   ```367:367:i21_sqlscriptsWaMa/i21Database/dbo/Functions/fnGetTaxGroupIdForVendor.sql
   RETURN NULL
   ```
   - Returns NULL if no tax group is found

---

## When Tax Group Can Be NULL with FOB Origin

### **Scenario 1: Vendor Location Has No Tax Group**

**When FOB = Origin:**
- System tries to get tax group from Vendor Location
- If Vendor Location (`tblEMEntityLocation.intTaxGroupId`) is NULL or 0
- Function returns NULL
- Tax group in Load Detail becomes NULL
- Tax group in Inventory Receipt becomes NULL

**Example:**
```
FOB Point: Origin
Vendor Location Tax Group: NULL (not configured)
Result: intTaxGroupId = NULL in Inventory Receipt
```

### **Scenario 2: Vendor Location Has Tax Group**

**When FOB = Origin:**
- System gets tax group from Vendor Location
- Function returns the Vendor Location tax group ID
- Tax group in Load Detail is populated
- Tax group in Inventory Receipt is populated

**Example:**
```
FOB Point: Origin
Vendor Location Tax Group: 5 (configured)
Result: intTaxGroupId = 5 in Inventory Receipt
```

---

## Default Tax Group Population

### **In `uspICAddItemReceipt`:**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICAddItemReceipt.sql`

**Logic:**
```1184:1196:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspICAddItemReceipt.sql
OUTER APPLY (
    SELECT	taxGroup.intTaxGroupId, taxGroup.strTaxGroup
    FROM	tblSMTaxGroup taxGroup
    WHERE	taxGroup.intTaxGroupId = dbo.fnGetTaxGroupIdForVendor (
                RawData.intEntityVendorId	-- @VendorId
                ,ISNULL(taxPointCompanyLocation.intCompanyLocationId, RawData.intLocationId) --,@CompanyLocationId
                ,NULL						--,@ItemId
                ,ISNULL(taxPointEntityLocation.intEntityLocationId, RawData.intShipFromId) --,@VendorLocationId
                ,RawData.intFreightTermId	--,@FreightTermId
                ,RawData.strTaxPoint		--,@FOB
            )
            AND RawData.intTaxGroupId IS NULL
) taxHierarcy
```

**What This Does:**
- If `RawData.intTaxGroupId IS NULL` (tax group was not provided)
- System tries to get default tax group using `fnGetTaxGroupIdForVendor`
- Passes FOB Point (`RawData.strTaxPoint`) to the function
- If FOB = 'Origin', function tries to get Vendor Location tax group
- If Vendor Location has no tax group, result remains NULL

---

## Business Rule Analysis

### **User's Statement:**
> "Should have blank Tax Group and 0.00 tax Amount since FOB Point is origin"

### **Current Code Behavior:**

**Tax Group:**
- ✅ Tax group CAN be NULL when FOB = Origin (if vendor location has no tax group)
- ❌ Tax group is NOT automatically set to NULL when FOB = Origin
- ✅ Tax group IS populated when FOB = Origin (if vendor location has tax group)

**Tax Amount:**
- Tax amount calculation is separate from tax group
- Tax amount depends on tax rates in the tax group
- If tax group is NULL, tax amount should be 0.00
- If tax group exists but has 0% tax rates, tax amount will be 0.00

### **Conclusion:**

**There is NO hard rule that forces tax group to be blank when FOB = Origin.**

However:
1. **If vendor location has no tax group configured:**
   - Tax group will be NULL when FOB = Origin
   - Tax amount will be 0.00

2. **If vendor location has tax group configured:**
   - Tax group will be populated when FOB = Origin
   - Tax amount will be calculated based on tax rates

---

## Verification

### **Check Tax Group in Receipt with FOB Origin:**

```sql
SELECT 
    IR.intInventoryReceiptId,
    IR.strReceiptNumber,
    IR.strTaxPoint,
    IRI.intInventoryReceiptItemId,
    IRI.intTaxGroupId,
    TG.strTaxGroup,
    IRI.dblTaxAmount
FROM tblICInventoryReceipt IR
JOIN tblICInventoryReceiptItem IRI ON IRI.intInventoryReceiptId = IR.intInventoryReceiptId
LEFT JOIN tblSMTaxGroup TG ON TG.intTaxGroupId = IRI.intTaxGroupId
WHERE IR.strTaxPoint = 'Origin'
  AND IR.intSourceType = 2  -- Source: Load Shipment
ORDER BY IR.intInventoryReceiptId
```

### **Check Vendor Location Tax Group:**

```sql
SELECT 
    V.intEntityId,
    V.strVendorName,
    EL.intEntityLocationId,
    EL.strLocationName,
    EL.intTaxGroupId,
    TG.strTaxGroup
FROM tblAPVendor V
JOIN tblEMEntityLocation EL ON EL.intEntityId = V.intEntityId
LEFT JOIN tblSMTaxGroup TG ON TG.intTaxGroupId = EL.intTaxGroupId
WHERE V.intEntityId = @intVendorId
  AND EL.ysnDefaultLocation = 1
```

---

## Expected Behavior vs. Actual Behavior

### **If Business Rule Should Be:**
> "Tax Group should be blank when FOB Point is Origin"

### **Current Implementation:**
- ❌ Does NOT automatically set tax group to NULL when FOB = Origin
- ✅ Tax group is determined based on vendor location tax group
- ✅ If vendor location has no tax group, result is NULL

### **To Implement the Rule:**

If the business requires tax group to be blank when FOB = Origin, the code would need to be modified in `uspLGProcessToInventoryReceipt`:

```sql
-- Hypothetical implementation (NOT in current code):
,[intTaxGroupId] = CASE 
    WHEN L.strFobPoint = 'Origin' THEN NULL 
    ELSE LD.intTaxGroupId 
END
```

**However, this is NOT currently implemented.**

---

## Summary

### **Answer to User's Question:**

**No, there is NO rule in the code that automatically sets tax group to blank when FOB Point is Origin.**

### **Actual Behavior:**

1. **Tax group is passed directly** from Load Detail to Inventory Receipt Item
2. **FOB Point affects tax group determination** (which location's tax group to use)
3. **Tax group can be NULL** when FOB = Origin if vendor location has no tax group
4. **Tax group can be populated** when FOB = Origin if vendor location has tax group

### **If Tax Group Should Be Blank:**

If the business requirement is that tax group should always be blank when FOB = Origin, this would need to be implemented as a new rule in:
- `uspLGProcessToInventoryReceipt` (to set tax group to NULL)
- Or in the frontend (to hide/clear the tax group field)

**Current code does NOT enforce this rule.**

---

*This document analyzes whether there's a rule that tax group should be blank when FOB Point is Origin in Inventory Receipt. The analysis shows that no such rule exists in the current implementation.*


