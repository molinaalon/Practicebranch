# Unit Price in Shipment Drop Ship Orders Tab - Data Source

## Summary

The **Unit Price** in the shipment drop ship screen under the Orders tab comes from the **Sales Contract's Cash Price** (`dblSCashPrice`) or the **Sequence Price** (`dblSeqPrice`) calculated from the contract's additional column view. When orders are added from allocations, the unit price is set from `dblSeqPrice` field in the allocated contracts view.

---

## Data Source

### **Primary Source: Sales Contract Cash Price or Sequence Price**

**Location:** 
- **View:** `vyuLGShipmentOpenAllocationDetails`
- **Table:** `tblCTContractDetail.dblCashPrice` (Sales Contract)
- **View:** `vyuLGAdditionalColumnForContractDetailView.dblSeqPrice`

**Field Used:** `dblSeqPrice` from the allocated contracts view

---

## How It Works

### **When Orders are Added:**

1. **User clicks "Add Orders" button** in the drop ship screen
2. **System opens allocation selection dialog** (`showAllocationAddOrders`)
3. **User selects allocation(s)** from the list
4. **System creates load detail records** with pricing information
5. **Unit Price is set** from `order.get('dblSeqPrice')`

### **Code Location:**

**File:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\ShipmentScheduleViewController.js`

**Function:** `showAllocationAddOrders(win)`

**Line 11300:**
```javascript
"dblUnitPrice" : order.get('dblSeqPrice'),
```

---

## Sequence Price Calculation

### **Source View: `vyuLGShipmentOpenAllocationDetails`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGShipmentOpenAllocationDetails.sql`

**Line 132:**
```sql
dblSeqPrice = CASE 
    WHEN ISNULL(ADP.ysnValidFX,0) = 1 
        AND ADP.intSeqCurrencyId <> DC.intDefaultCurrencyId 
        AND ((CTCP.ysnEnableOutrightPricing = 1 AND CHP.intPricingTypeId IN (2,8) AND CDP.intPricingTypeId IN (1,2)) 
            OR (CTCP.ysnEnableOutrightPricing = 0 AND CHP.intPricingTypeId IN (1,2,8) AND CDP.intPricingTypeId IN (1,2))) 
    THEN CDP.dblCashPrice 
    ELSE ADP.dblSeqPrice 
END
```

### **Calculation Logic:**

**Condition 1: FX Price Used (Outright Pricing)**
- **When:** 
  - `ysnValidFX = 1` (Contract Seq FX tab is set)
  - `intSeqCurrencyId ≠ DefaultCurrencyId` (contract currency ≠ functional currency)
  - Outright pricing conditions are met
- **Result:** Uses `CDP.dblCashPrice` (Purchase Contract Cash Price)

**Condition 2: Standard Sequence Price**
- **When:** Above conditions are not met
- **Result:** Uses `ADP.dblSeqPrice` (from Additional Column View)

---

## Additional Column View Sequence Price

### **Source View: `vyuLGAdditionalColumnForContractDetailView`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGAdditionalColumnForContractDetailView.sql`

**Line 29-32:**
```sql
dblSeqPrice = CASE 
    WHEN FX.ysnUseFXPrice = 1 
        AND ISNULL(CD.intCashCurrencyId, 0) <> CD.intInvoiceCurrencyId
    THEN dbo.fnCTConvertQtyToTargetItemUOM(
            CD.intFXPriceUOMId,
            ISNULL(CD.intPriceItemUOMId, CD.intAdjItemUOMId),
            CD.dblCashPrice / CASE 
                WHEN CY.ysnSubCurrency = 1 
                THEN CASE WHEN ISNULL(CY.intCent,0) = 0 THEN 1 ELSE CY.intCent END 
                ELSE 1 
            END
        ) * CD.dblRate
    ELSE CD.dblCashPrice
END
```

### **Calculation Logic:**

**If FX Price is Used:**
1. Gets cash price from contract detail
2. Applies sub-currency conversion (if applicable)
3. Converts quantity between UOMs (`intFXPriceUOMId` to `intPriceItemUOMId`)
4. Multiplies by forex rate (`CD.dblRate`)

**If FX Price is NOT Used:**
- Uses `CD.dblCashPrice` directly

---

## Sales Contract Cash Price

### **Source Table: `tblCTContractDetail`**

**Field:** `dblCashPrice`

**Description:** The cash price from the sales contract detail

**Used When:**
- FX price conditions are met (outright pricing scenario)
- Direct cash price is needed

---

## Database Tables and Views

| Component | Purpose |
|-----------|---------|
| `tblCTContractDetail` | Contract detail with `dblCashPrice` |
| `vyuLGAdditionalColumnForContractDetailView` | Additional contract columns including `dblSeqPrice` |
| `vyuLGShipmentOpenAllocationDetails` | Allocation details for shipment with calculated `dblSeqPrice` |
| `vyuLGAllocatedContracts` | Allocated contracts view (used in allocation selection) |

---

## Frontend Flow

### **Step-by-Step Process:**

1. **User Action:**
   - Opens drop ship load shipment screen
   - Clicks "Add Orders" button

2. **System Action:**
   - Calls `onAddOrderClick()` function
   - Checks if source type = 4 (Allocation)
   - Calls `showAllocationAddOrders(win)`

3. **Allocation Selection:**
   - Opens allocation selection dialog
   - Shows available allocations from `vyuLGShipmentOpenAllocationDetails`
   - User selects one or more allocations

4. **Load Detail Creation:**
   - For each selected allocation:
     - Creates new `LoadDetail` record
     - Sets `dblUnitPrice` from `order.get('dblSeqPrice')`
     - Sets other pricing fields (currency, UOM, forex rate, etc.)

5. **Price Calculation:**
   - After record creation, calls `calculateLoadDetailAmount()`
   - Calculates amount and forex amount based on unit price

---

## Code Reference

### **Function: `showAllocationAddOrders`**

**Lines 11235-11384:**

```javascript
showAllocationAddOrders: function(win) {
    // ... setup code ...
    
    var applyAllocationDetails = function (result) {
        Ext.each(result, function (order) {
            var newRecord = Ext.create('Logistics.model.LoadDetail', {
                // ... other fields ...
                "dblUnitPrice" : order.get('dblSeqPrice'),  // Line 11300
                "intPriceCurrencyId" : order.get('intSeqCurrencyId'),
                "strPriceCurrency" : order.get('strSeqCurrency'),
                "intPriceUOMId" : order.get('intSeqPriceUOMId'),
                "strPriceUOM" : order.get('strSeqPriceUOM'),
                // ... forex fields ...
            });
            
            // Calculate amount after record creation
            if (newRecord.ItemUOM) {
                win.controller.calculateLoadDetailAmount(
                    newRecord.ItemUOM,
                    newRecord.data.intPriceUOMId,
                    newRecord.data.dblUnitPrice,
                    newRecord
                );
            }
        });
    };
}
```

---

## Related Fields Set Together

When unit price is set, the following related fields are also populated:

| Field | Source | Description |
|-------|--------|-------------|
| `dblUnitPrice` | `dblSeqPrice` | Unit price |
| `intPriceCurrencyId` | `intSeqCurrencyId` | Price currency ID |
| `strPriceCurrency` | `strSeqCurrency` | Price currency code |
| `intPriceUOMId` | `intSeqPriceUOMId` | Price UOM ID |
| `strPriceUOM` | `strSeqPriceUOM` | Price UOM name |
| `intForexRateTypeId` | `intRateTypeId` | Forex rate type ID |
| `dblForexRate` | `dblRate` | Forex rate |
| `strForexRateType` | `strCurrencyExchangeRateType` | Forex rate type name |
| `intForexCurrencyId` | `intInvoiceCurrencyId` | Forex currency ID |
| `strForexCurrency` | `strInvoiceCurrency` | Forex currency code |

---

## Business Rules

### **Rule 1: FX Price Priority**

**When:** Contract Seq FX tab is configured AND currency conversion is needed

**Action:** Uses contract's cash price directly

**Reason:** FX price handling for outright pricing scenarios

---

### **Rule 2: Sequence Price Calculation**

**When:** Standard pricing (not outright with FX)

**Action:** Uses calculated sequence price from additional column view

**Calculation Includes:**
- UOM conversion
- Sub-currency adjustment
- Forex rate multiplication (if applicable)

---

### **Rule 3: Cash Price Fallback**

**When:** No FX price configuration

**Action:** Uses contract's cash price directly

**Reason:** Simplest pricing scenario

---

## Examples

### **Example 1: Standard Pricing (No FX)**

**Scenario:**
- Sales Contract Cash Price: 50.00 USD/MT
- Contract Seq FX tab: Not configured
- Currency: USD (same as functional)

**Calculation:**
- `dblSeqPrice = 50.00` (from `CD.dblCashPrice`)

**Result:** `dblUnitPrice = 50.00`

---

### **Example 2: FX Price with Outright Pricing**

**Scenario:**
- Sales Contract Cash Price: 45.00 EUR/MT
- Contract Seq FX tab: Configured
- Contract Currency: EUR
- Functional Currency: USD
- Forex Rate: 1.10

**Calculation:**
- `dblSeqPrice = 45.00` (uses `CDP.dblCashPrice` directly)

**Result:** `dblUnitPrice = 45.00`

**Note:** Forex conversion happens later in amount calculation

---

### **Example 3: Sequence Price with UOM Conversion**

**Scenario:**
- Sales Contract Cash Price: 50.00 USD/MT
- FX Price UOM: MT
- Price Item UOM: KG
- Conversion Factor: 0.001 (1 MT = 1000 KG)
- Sub-Currency: No

**Calculation:**
- `dblSeqPrice = 50.00 × 0.001 = 0.05 USD/KG`

**Result:** `dblUnitPrice = 0.05`

---

## Summary

### **Key Points:**

1. **Source:** Unit price comes from `dblSeqPrice` field in allocated contracts view

2. **Origin:** 
   - Sales Contract Cash Price (`tblCTContractDetail.dblCashPrice`)
   - OR Calculated Sequence Price (`vyuLGAdditionalColumnForContractDetailView.dblSeqPrice`)

3. **Calculation Logic:**
   - **If FX Price Used:** Uses contract cash price directly
   - **If Standard:** Uses calculated sequence price (with UOM conversion and forex rate)

4. **When Set:** When orders are added from allocations in drop ship screen

5. **Related Fields:** Currency, UOM, and forex fields are set together with unit price

6. **Usage:** Unit price is used to calculate amount and forex amount in load details

---

*This document explains where the Unit Price comes from in the shipment drop ship Orders tab and how it's calculated.*


