# Load Shipment Tax Group to Inventory Receipt - Data Flow

## Summary

The **tax group** from Load Shipment is passed directly to Inventory Receipt through the `uspLGProcessToInventoryReceipt` stored procedure. The tax group is stored at the **Load Detail** level (`tblLGLoadDetail.intTaxGroupId`) and is transferred to the Inventory Receipt Item when creating the receipt.

---

## Data Flow Overview

```
Load Shipment (tblLGLoad)
    ↓
Load Detail (tblLGLoadDetail.intTaxGroupId)
    ↓
uspLGProcessToInventoryReceipt
    ↓
Receipt Staging Table (@ReceiptStagingTable.intTaxGroupId)
    ↓
uspICAddItemReceipt
    ↓
Inventory Receipt Item (tblICInventoryReceiptItem.intTaxGroupId)
```

---

## How Tax Group is Determined in Load Shipment

### **Business Layer: `ShipmentLoadBl.cs`**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.BusinessLayer\Implementation\ShipmentLoadBl.cs`

**Method:** `GetTaxGroup(tblLGLoadDetail loadDetail, tblLGLoad load)`

**Logic:**
1. **Determines Transaction Type:**
   - `intPurchaseSale = 1` (Inbound) → "Purchase"
   - `intPurchaseSale = 2` (Outbound) → "Sale"
   - `intPurchaseSale = 3` (Dropship) → "Purchase"

2. **Determines Tax Location Based on FOB Point:**
   ```csharp
   if (strFobPoint == "Origin")
       intTaxLocationId = load.intPurchaseSale == 1 ? 
           loadDetail.intVendorEntityLocationId : 
           loadDetail.intSCompanyLocationId;
   else if (strFobPoint == "Destination")
       intTaxLocationId = load.intPurchaseSale == 1 ? 
           loadDetail.intPCompanyLocationId : 
           loadDetail.intCustomerEntityLocationId;
   ```

3. **Calls Tax Determination Function:**
   - **For Inbound/Dropship:** Uses `fnGetVendorTaxGroupWithOverride`
   - **For Outbound:** Uses `fnGetTaxGroupIdForCustomer`
   - **Fallback:** Uses `uspSMGetItemTaxes`

**Code Reference:**
```503:525:i21_logisticsWaMa/i21_logisticsEcom/server/iRely.Logistics.BusinessLayer/Implementation/ShipmentLoadBl.cs
// Check and/or Set Tax Group
bool ysnTaxGroupOverride = false;
List<TaxGroup> defaultTaxGroups = GetTaxGroup(detail, item);

if (defaultTaxGroups.Count >= 1)
{
    if (item.strTaxPoint == null && item.intTaxLocationId == null)
    {
        detail.intTaxGroupId = defaultTaxGroups[0].intTaxGroupId;
        detail.strTaxGroup = defaultTaxGroups[0].strTaxGroup;
    }
    else
    {
        List<int?> intDefaultTaxGroups = defaultTaxGroups.Select(t => t.intTaxGroupId).ToList();
        ysnTaxGroupOverride = !intDefaultTaxGroups.Contains(detail.intTaxGroupId);
    }
}
else
{
    detail.intTaxGroupId = null;
    detail.strTaxGroup = null;
}

detail.ysnTaxGroupOverride = ysnTaxGroupOverride;
```

---

## How Tax Group is Passed to Inventory Receipt

### **Stored Procedure: `uspLGProcessToInventoryReceipt`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspLGProcessToInventoryReceipt.sql`

### **Step 1: Populate Receipt Staging Table**

The stored procedure populates a staging table (`@ReceiptStagingTable`) with data from Load Shipment, including the tax group.

**For Direct Receipts (Source Type = None):**
```191:193:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGProcessToInventoryReceipt.sql
,[intTaxGroupId] = LD.intTaxGroupId
,[strTaxPoint] = L.strTaxPoint
,[intTaxLocationId] = L.intTaxLocationId
```

**For Purchase Contract Receipts (Container-Linked):**
```838:840:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGProcessToInventoryReceipt.sql
,[intTaxGroupId] = LD.intTaxGroupId
,[strTaxPoint] = L.strTaxPoint
,[intTaxLocationId] = L.intTaxLocationId
```

**For Purchase Contract Receipts (Non-Container):**
```986:988:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGProcessToInventoryReceipt.sql
,[intTaxGroupId] = LD.intTaxGroupId
,[strTaxPoint] = L.strTaxPoint
,[intTaxLocationId] = L.intTaxLocationId
```

**Key Points:**
- **Tax Group ID:** Comes from `tblLGLoadDetail.intTaxGroupId` (`LD.intTaxGroupId`)
- **Tax Point:** Comes from `tblLGLoad.strTaxPoint` (`L.strTaxPoint`)
- **Tax Location ID:** Comes from `tblLGLoad.intTaxLocationId` (`L.intTaxLocationId`)

### **Step 2: Call uspICAddItemReceipt**

The staging table is passed to `uspICAddItemReceipt`, which creates the Inventory Receipt and Receipt Items.

```558:562:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGProcessToInventoryReceipt.sql
EXEC dbo.uspICAddItemReceipt @ReceiptEntries = @ReceiptStagingTable
                            ,@OtherCharges = @OtherCharges
                            ,@intUserId = @intEntityUserSecurityId
                            ,@LotEntries = @LotEntries
                            ,@ReceiptTradeFinance = @ReceiptTradeFinance
```

---

## Database Fields

### **Load Shipment Tables:**

**`tblLGLoad` (Load Header):**
- `strTaxPoint` - Tax point (Origin/Destination)
- `intTaxLocationId` - Tax location ID

**`tblLGLoadDetail` (Load Detail):**
- `intTaxGroupId` - Tax group ID (passed to receipt)
- `strTaxGroup` - Tax group name
- `ysnTaxGroupOverride` - Flag indicating if tax group was overridden

### **Inventory Receipt Tables:**

**`tblICInventoryReceipt` (Receipt Header):**
- `strTaxPoint` - Tax point (from load header)
- `intTaxLocationId` - Tax location ID (from load header)

**`tblICInventoryReceiptItem` (Receipt Item):**
- `intTaxGroupId` - Tax group ID (from load detail)
- `ysnOverrideTaxGroup` - Flag indicating if tax group was overridden

---

## Complete Flow Example

### **Scenario: Inbound Load Shipment → Inventory Receipt**

1. **User Creates Load Shipment:**
   - Load Header: `strTaxPoint = 'Origin'`, `intTaxLocationId = 100`
   - Load Detail: Item selected, tax group determined
   - System calls `GetTaxGroup()` method
   - Tax group determined based on:
     - FOB Point: "Origin"
     - Vendor Entity ID
     - Company Location ID
     - Vendor Location ID
     - Freight Term ID
   - Result: `intTaxGroupId = 5` stored in `tblLGLoadDetail`

2. **User Clicks "Process to Inventory Receipt":**
   - Frontend calls API endpoint
   - API calls `ShipmentLoadBl.ProcessToInventoryReceipt()`
   - Business layer calls `uspLGProcessToInventoryReceipt`

3. **Stored Procedure Executes:**
   ```sql
   INSERT INTO @ReceiptStagingTable (
       ...
       ,[intTaxGroupId] = LD.intTaxGroupId  -- Value: 5
       ,[strTaxPoint] = L.strTaxPoint       -- Value: 'Origin'
       ,[intTaxLocationId] = L.intTaxLocationId  -- Value: 100
       ...
   )
   SELECT 
       ...
       ,LD.intTaxGroupId  -- 5
       ,L.strTaxPoint     -- 'Origin'
       ,L.intTaxLocationId -- 100
       ...
   FROM tblLGLoad L
   JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
   WHERE L.intLoadId = @intLoadId
   ```

4. **Receipt Created:**
   - `uspICAddItemReceipt` processes the staging table
   - Creates `tblICInventoryReceipt` record
   - Creates `tblICInventoryReceiptItem` records
   - Tax group ID (5) is stored in `tblICInventoryReceiptItem.intTaxGroupId`

---

## Tax Group Determination Logic

### **For Inbound Shipments (`intPurchaseSale = 1`):**

**Function:** `fnGetVendorTaxGroupWithOverride`

**Parameters:**
- `@VendorId` - Vendor Entity ID
- `@CompanyLocationId` - Purchase Company Location ID
- `@ItemId` - Item ID (usually NULL)
- `@VendorLocationId` - Vendor Entity Location ID
- `@FreightTermId` - Freight Term ID
- `@FOB` - FOB Point (Origin/Destination)
- `@SubLocation` - Sub-Location ID

**Logic:**
1. Checks for vendor tax group override (`tblAPVendorSpecialTax`)
2. If override exists, uses override tax group
3. If no override, uses default tax group from item/location settings

### **For Outbound Shipments (`intPurchaseSale = 2`):**

**Function:** `fnGetTaxGroupIdForCustomer`

**Parameters:**
- `@CustomerId` - Customer Entity ID
- `@CompanyLocationId` - Sales Company Location ID
- `@ItemId` - Item ID (usually NULL)
- `@CustomerLocationId` - Customer Entity Location ID
- `@SiteId` - Sub-Location ID
- `@FreightTermId` - Freight Term ID
- `@FOB` - FOB Point (Origin/Destination)

**Logic:**
1. Checks for customer tax group override (`tblARSpecialTax`)
2. If override exists, uses override tax group
3. If no override, uses default tax group from item/location settings

---

## Tax Point and Tax Location

### **Tax Point (`strTaxPoint`):**

**Source:** `tblLGLoad.strTaxPoint`

**Passed To:**
- `tblICInventoryReceipt.strTaxPoint`

**Purpose:**
- Determines where tax is calculated (Origin or Destination)
- Used in tax calculation logic

### **Tax Location ID (`intTaxLocationId`):**

**Source:** `tblLGLoad.intTaxLocationId`

**Passed To:**
- `tblICInventoryReceipt.intTaxLocationId`

**Purpose:**
- Specifies the location where tax applies
- Used in tax determination

---

## Tax Group Override Flag

### **`ysnTaxGroupOverride` in Load Detail:**

**Source:** Determined in business layer when tax group is set

**Logic:**
- If `strTaxPoint` or `intTaxLocationId` is set on load header:
  - Compares selected tax group with default tax groups
  - If selected tax group is NOT in default list → `ysnTaxGroupOverride = true`
  - If selected tax group IS in default list → `ysnTaxGroupOverride = false`
- If `strTaxPoint` and `intTaxLocationId` are both NULL:
  - `ysnTaxGroupOverride = false` (uses default)

**Passed To:**
- `tblICInventoryReceiptItem.ysnOverrideTaxGroup`

---

## Verification Queries

### **Check Tax Group in Load Detail:**
```sql
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.strTaxPoint,
    L.intTaxLocationId,
    LD.intLoadDetailId,
    LD.intItemId,
    I.strItemNo,
    LD.intTaxGroupId,
    TG.strTaxGroup,
    LD.ysnTaxGroupOverride
FROM tblLGLoad L
JOIN tblLGLoadDetail LD ON LD.intLoadId = L.intLoadId
JOIN tblICItem I ON I.intItemId = LD.intItemId
LEFT JOIN tblSMTaxGroup TG ON TG.intTaxGroupId = LD.intTaxGroupId
WHERE L.intLoadId = @intLoadId
```

### **Check Tax Group in Inventory Receipt:**
```sql
SELECT 
    IR.intInventoryReceiptId,
    IR.strReceiptNumber,
    IR.strTaxPoint,
    IR.intTaxLocationId,
    IRI.intInventoryReceiptItemId,
    IRI.intItemId,
    I.strItemNo,
    IRI.intTaxGroupId,
    TG.strTaxGroup,
    IRI.ysnOverrideTaxGroup,
    IRI.intSourceId,
    IRI.intSourceType
FROM tblICInventoryReceipt IR
JOIN tblICInventoryReceiptItem IRI ON IRI.intInventoryReceiptId = IR.intInventoryReceiptId
JOIN tblICItem I ON I.intItemId = IRI.intItemId
LEFT JOIN tblSMTaxGroup TG ON TG.intTaxGroupId = IRI.intTaxGroupId
WHERE IR.intSourceType = 2  -- Source Type: Load Shipment
  AND IRI.intSourceId IN (
      SELECT intLoadDetailId 
      FROM tblLGLoadDetail 
      WHERE intLoadId = @intLoadId
  )
```

### **Verify Tax Group Flow:**
```sql
-- Compare Load Detail vs Receipt Item Tax Groups
SELECT 
    LD.intLoadDetailId,
    LD.intTaxGroupId AS LoadTaxGroupId,
    TG1.strTaxGroup AS LoadTaxGroup,
    IRI.intInventoryReceiptItemId,
    IRI.intTaxGroupId AS ReceiptTaxGroupId,
    TG2.strTaxGroup AS ReceiptTaxGroup,
    CASE 
        WHEN LD.intTaxGroupId = IRI.intTaxGroupId THEN 'Match'
        ELSE 'Mismatch'
    END AS Status
FROM tblLGLoadDetail LD
LEFT JOIN tblSMTaxGroup TG1 ON TG1.intTaxGroupId = LD.intTaxGroupId
LEFT JOIN tblICInventoryReceiptItem IRI ON IRI.intSourceId = LD.intLoadDetailId 
    AND IRI.intSourceType = 2
LEFT JOIN tblSMTaxGroup TG2 ON TG2.intTaxGroupId = IRI.intTaxGroupId
WHERE LD.intLoadId = @intLoadId
```

---

## Key Points

### **1. Tax Group Source:**
- Tax group is stored at **Load Detail** level (`tblLGLoadDetail.intTaxGroupId`)
- Determined when load detail is created/updated
- Uses `GetTaxGroup()` method in business layer

### **2. Tax Group Transfer:**
- Direct assignment: `LD.intTaxGroupId` → `@ReceiptStagingTable.intTaxGroupId`
- No transformation or calculation during transfer
- Passed as-is to Inventory Receipt Item

### **3. Tax Point and Location:**
- Tax Point: From Load Header (`tblLGLoad.strTaxPoint`)
- Tax Location: From Load Header (`tblLGLoad.intTaxLocationId`)
- Both passed to Receipt Header

### **4. Override Flag:**
- `ysnTaxGroupOverride` in Load Detail → `ysnOverrideTaxGroup` in Receipt Item
- Indicates if user manually overrode the default tax group

### **5. Multiple Scenarios:**
- **Direct Receipts:** Tax group from load detail
- **Purchase Contract Receipts (Container):** Tax group from load detail
- **Purchase Contract Receipts (Non-Container):** Tax group from load detail
- All scenarios use the same field: `LD.intTaxGroupId`

---

## Summary

**Tax Group Flow:**
1. ✅ **Determined** in Load Shipment using `GetTaxGroup()` method
2. ✅ **Stored** in `tblLGLoadDetail.intTaxGroupId`
3. ✅ **Transferred** via `uspLGProcessToInventoryReceipt` staging table
4. ✅ **Saved** in `tblICInventoryReceiptItem.intTaxGroupId`

**Additional Tax Information:**
- **Tax Point:** `tblLGLoad.strTaxPoint` → `tblICInventoryReceipt.strTaxPoint`
- **Tax Location:** `tblLGLoad.intTaxLocationId` → `tblICInventoryReceipt.intTaxLocationId`
- **Override Flag:** `tblLGLoadDetail.ysnTaxGroupOverride` → `tblICInventoryReceiptItem.ysnOverrideTaxGroup`

The tax group is passed **directly** from Load Detail to Inventory Receipt Item with no modification during the transfer process.

---

*This document explains how the tax group flows from Load Shipment to Inventory Receipt, including the stored procedures, business logic, and database fields involved.*


