# Direct Invoice Submenu Disable Conditions in Load Shipment Screen

## Overview

The **Direct Invoice** submenu in the Load Shipment screen can be disabled based on several conditions. The menu item is controlled by both **hidden** and **disabled** properties.

---

## Menu Configuration

### UI Definition
**File:** `ShipmentSchedule.js` (Line 465-467)
```javascript
{
    xtype: 'menuitem',
    itemId: 'mnuDirectInv',
    text: 'Direct',
    focusable: true
}
```

### View Model Binding
**File:** `ShipmentScheduleViewController.js` (Line 378-381)
```javascript
mnuDirectInv: {
    hidden:'{!isPosted}',
    disabled: '{isCancelled}'
}
```

---

## Disable Conditions

### 1. **Hidden Condition: `!isPosted`**

The Direct Invoice submenu is **hidden** when the load is **not posted**.

**Function:** `isPosted()` in `ShipmentScheduleViewModel.js` (Line 877-884)
```javascript
isPosted: function (get) {
    if (get('current.ysnPosted')) {
        return true;
    }
    else{
        return false;
    }
}
```

**Condition:** `current.ysnPosted` must be `true` for the menu to be visible.

### 2. **Disabled Condition: `isCancelled`**

The Direct Invoice submenu is **disabled** when the load is **cancelled**.

**Function:** `isCancelled()` in `ShipmentScheduleViewModel.js` (Line 897-903)
```javascript
isCancelled: function (get) {
    if (get('current.ysnCancelled')) {
        return true;
    }
    else{
        return false;
    }
}
```

**Condition:** `current.ysnCancelled` must be `false` for the menu to be enabled.

---

## Additional Business Logic (Backend Validation)

### Pricing Status Validation

**Note:** While not directly controlling the UI disable state, the backend has additional validation for Direct Invoice creation based on pricing status.

**Function:** `disableDirectInvoice()` (Found in newer version)
```javascript
disableDirectInvoice: function(get) {
    switch (get('current.intSPricingStatus')){
        //0 - not priced, 1 - partially priced, 2 - priced
        case 0: return true;  // Disabled if not priced
        case 1: return !iRely.ModuleMgr.Logistics.getCompanyPreference('ysnAllowInvoiceForPartialPriced');
        case 2: return false; // Enabled if fully priced
        default: return false;
    }
}
```

### Stored Procedure Validation

**File:** `uspLGCreateInvoiceForShipment.sql` (Line 459-487)

The stored procedure validates pricing before creating Direct Invoice:

```sql
IF ((SELECT TOP 1 ISNULL(ysnAllowInvoiceForPartialPriced, 0) FROM tblLGCompanyPreference) = 0)
BEGIN
    IF EXISTS (SELECT TOP 1 1 FROM 
                tblCTContractDetail CD
                JOIN tblLGLoadDetail LD ON CD.intContractDetailId = LD.intSContractDetailId
                JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId 
                WHERE L.intLoadId = @intLoadId AND CD.intPricingTypeId IN (2)) AND @intType = 1
    BEGIN
        -- Check if contract is fully priced
        SELECT TOP 1 
            @InvoiceNumber = CH.strContractNumber,
            @ShipmentNumber = CAST(CD.intContractSeq AS nvarchar(10))
        FROM tblCTContractDetail CD
            JOIN tblCTContractHeader CH ON CD.intContractHeaderId = CH.intContractHeaderId
            JOIN tblLGLoadDetail LD ON CD.intContractDetailId = LD.intSContractDetailId
            JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId 
            LEFT JOIN tblCTPriceFixation PF ON PF.intContractDetailId = CD.intContractDetailId
        WHERE L.intLoadId = @intLoadId AND CD.intPricingTypeId IN (2) 
            AND (PF.dblTotalLots IS NULL OR PF.dblLotsFixed < PF.dblTotalLots)

        -- Error if not fully priced
        RAISERROR('Contract No. ' + @InvoiceNumber + '/' + @ShipmentNumber + ' is not fully priced. Unable to create Direct Invoice.', 16, 1);
    END
END
```

---

## Summary of Disable Conditions

### **Primary UI Conditions:**

1. **Hidden:** When `ysnPosted = false` (Load not posted)
2. **Disabled:** When `ysnCancelled = true` (Load is cancelled)

### **Backend Validation (Additional):**

3. **Pricing Status:** 
   - Disabled if `intSPricingStatus = 0` (Not priced)
   - Disabled if `intSPricingStatus = 1` (Partially priced) AND company preference `ysnAllowInvoiceForPartialPriced = false`
   - Enabled if `intSPricingStatus = 2` (Fully priced)

4. **Contract Pricing:**
   - For Basis contracts (`intPricingTypeId = 2`), all lots must be fully priced
   - Price fixation must be complete (`dblLotsFixed = dblTotalLots`)

---

## Field Definitions

### Database Fields

| Field | Table | Type | Description |
|-------|-------|------|-------------|
| `ysnPosted` | `tblLGLoad` | BIT | Indicates if load is posted |
| `ysnCancelled` | `tblLGLoad` | BIT | Indicates if load is cancelled |
| `intSPricingStatus` | Calculated | INT | Pricing status (0=Not priced, 1=Partial, 2=Priced) |

### Company Preferences

| Preference | Description | Default |
|------------|-------------|---------|
| `ysnAllowInvoiceForPartialPriced` | Allow invoice creation for partially priced contracts | `false` |

---

## Business Rules

### When Direct Invoice is Available:

✅ **Load is posted** (`ysnPosted = true`)  
✅ **Load is not cancelled** (`ysnCancelled = false`)  
✅ **All contracts are fully priced** (if applicable)  
✅ **Company allows partial pricing** (if contracts are partially priced)

### When Direct Invoice is Hidden:

❌ **Load is not posted** (`ysnPosted = false`)

### When Direct Invoice is Disabled:

❌ **Load is cancelled** (`ysnCancelled = true`)

### When Direct Invoice Creation Fails (Backend):

❌ **Basis contracts not fully priced** (when `ysnAllowInvoiceForPartialPriced = false`)  
❌ **Price fixation incomplete** for basis contracts

---

## Related Menu Items

The Direct Invoice submenu is part of the Invoice menu group:

```javascript
// Other invoice-related menu items
mnuProvisionalInv: {
    hidden:'{!isPosted}',
    disabled: '{isCancelled}'
},
mnuProformaInv: {
    disabled: '{isCancelled}'
}
```

**Note:** All invoice menu items share the same basic conditions (posted and not cancelled).

---

## Troubleshooting

### Direct Invoice Menu Not Visible

**Check:**
1. Is the load posted? (`ysnPosted = true`)
2. Is the load in a postable state?

### Direct Invoice Menu Disabled (Grayed Out)

**Check:**
1. Is the load cancelled? (`ysnCancelled = true`)
2. If cancelled, the menu will be disabled

### Direct Invoice Creation Fails

**Check:**
1. Are all basis contracts fully priced?
2. Is the company preference `ysnAllowInvoiceForPartialPriced` set correctly?
3. Are price fixations complete for all contract details?

---

## Code Locations

### Frontend Files:
- **View:** `ShipmentSchedule.js` (Line 465-467)
- **Controller:** `ShipmentScheduleViewController.js` (Line 378-381)
- **ViewModel:** `ShipmentScheduleViewModel.js` (Line 877-903)

### Backend Files:
- **Stored Procedure:** `uspLGCreateInvoiceForShipment.sql` (Line 459-487)
- **Company Preferences:** `tblLGCompanyPreference.ysnAllowInvoiceForPartialPriced`

---

## Status

✅ **Documented** - All disable conditions identified and explained  
📝 **UI Logic** - Hidden when not posted, disabled when cancelled  
🔧 **Backend Logic** - Additional pricing validation in stored procedures  
⚙️ **Company Settings** - Configurable via company preferences

---

*This documentation covers the complete logic for when the Direct Invoice submenu is disabled in the Load Shipment screen.*



