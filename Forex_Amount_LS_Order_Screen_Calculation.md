# Forex Amount in LS Order Screen - Calculation and Empty Value Conditions

## Summary

The **Forex Amount** in the Load Shipment (LS) Order screen is calculated as: **Amount × Forex Rate**. It will be **empty/zero** when certain conditions are not met, primarily when the contract currency matches the functional currency (no conversion needed) or when required fields (Price UOM, Net Weight, or Forex Rate) are missing.

---

## Calculation Formula

### **Basic Formula:**

```javascript
dblForexAmount = dblAmount × dblForexRate
```

### **Detailed Calculation Flow:**

```javascript
// Step 1: Calculate Amount
dblAmount = convertQtyBtwUOM(itemUOM, intFromUOMId, intPriceUOMId, dblNet) × dblUnitPrice

// Step 2: Apply Sub-Currency (if applicable)
if (ysnSubCurrency) {
    dblAmount = dblAmount / 100
}

// Step 3: Round Amount
dblAmount = roundNumber(dblAmount, 4)

// Step 4: Calculate Forex Amount
dblForexAmount = roundNumber(dblAmount × dblForexRate, 4)
```

---

## Code Location

**File:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\ShipmentScheduleViewController.js`

**Function:** `calculateLoadDetailAmount(itemUOM, to, dblRate, grdRecord)`

**Lines:** 9212-9249

```javascript
calculateLoadDetailAmount: function(itemUOM, to, dblRate, grdRecord){
    var me = this;
    var current = this.getViewModel().data.current;
    var grdLoadScheduleStore = current.tblLGLoadDetails();
    var intUnitMeasureId = current.get('intWeightUnitMeasureId');
    var intFromUOMId = i21.ModuleMgr.Logistics.getEquivalentUOMId(itemUOM, intUnitMeasureId);
    var dblTotalNet = grdRecord.data.dblNet;
    var ysnSubCurrency = grdRecord.data.ysnSubCurrency;
    var dblForexRate = grdRecord.data.dblForexRate;
    var dblForexAmount = 0;  // Initialized to 0

    // Optionality premium calculation (if applicable)
    if (current.get('ysnShowOptionality') && grdRecord.Optionality) {
        var dblQualityPremium = grdRecord.data.dblQualiltyPremium || 0;
        var dblOptionalityPremium = grdRecord.data.dblOptionalityPremium || 0;
        dblOptionalityPremium = me.calculateOptionalityPremium(grdRecord.Optionality, grdRecord, current);
        grdRecord.set('dblOptionalityPremium', dblOptionalityPremium);
        dblRate = dblRate + dblQualityPremium + dblOptionalityPremium;    
    }
    
    if (intFromUOMId === null) {
        intFromUOMId = grdRecord.data.intWeightItemUOMId;
    }

    // KEY CONDITION: Calculation only happens if 'to' (intPriceUOMId) is truthy
    if(to) {
        var dblAmount = i21.ModuleMgr.Logistics.convertQtyBtwUOM(itemUOM, intFromUOMId, to, dblTotalNet) * dblRate;
        if(ysnSubCurrency)
            dblAmount = dblAmount/100
        dblAmount = i21.ModuleMgr.Logistics.roundNumber(dblAmount,4);
        dblForexAmount = i21.ModuleMgr.Logistics.roundNumber(dblAmount * dblForexRate,4);
    }

    grdRecord.set('dblForexAmount', dblForexAmount);
    grdRecord.set('dblAmount', dblAmount);
}
```

---

## When Forex Amount is EMPTY (0 or NULL)

The Forex Amount will be **empty/zero** in the following scenarios:

### **1. Price UOM is Missing (`intPriceUOMId` is NULL)**

**Condition:** `if(to)` evaluates to false

**Reason:** The calculation only executes when `intPriceUOMId` (the `to` parameter) is provided.

**Example:**
- Contract doesn't have a Price UOM configured
- Price UOM field is not populated when contract is selected

**Result:** `dblForexAmount = 0`

---

### **2. Forex Rate is NULL or Zero**

**Condition:** `dblForexRate` is NULL, empty, or 0

**When Forex Rate is NULL:**

From `vyuLGLoadOpenContracts` view (line 108):
```sql
dblRate = CASE 
    WHEN ISNULL(AD.ysnValidFX,0) = 1 
        AND AD.intSeqCurrencyId <> DC.intDefaultCurrencyId 
        AND ((CTCP.ysnEnableOutrightPricing = 1 AND CH.intPricingTypeId IN (2,8) AND CD.intPricingTypeId IN (1,2)) 
            OR (CTCP.ysnEnableOutrightPricing = 0 AND CH.intPricingTypeId IN (1,2,8) AND CD.intPricingTypeId IN (1,2))) 
    THEN CD.dblRate 
    ELSE NULL 
END
```

**Forex Rate is NULL when:**
- **Contract Seq FX tab is NOT set** (`ysnValidFX = 0`), OR
- **Contract currency = Functional currency** (`intSeqCurrencyId = DefaultCurrencyId`), OR
- **Pricing type conditions are not met**

**Additional condition from Shipping Instructions (line 13522):**
```javascript
// When contract has same counter currency with functional currency
if (intSeqCurrencyId == defaultCurrency || intCashCurrencyId == intInvoiceCurrencyId) {
    detail1.set('dblForexRate', null);
}
```

**Result:** `dblForexAmount = 0` (because `0 × dblAmount = 0`)

---

### **3. Net Weight is Missing (`dblNet` is NULL or 0)**

**Condition:** `dblTotalNet` is NULL, empty, or 0

**Reason:** Amount calculation requires net weight to convert quantity between UOMs.

**Formula requires net weight:**
```javascript
dblAmount = convertQtyBtwUOM(itemUOM, intFromUOMId, intPriceUOMId, dblNet) × dblRate
```

**Result:** `dblAmount = 0`, therefore `dblForexAmount = 0`

---

### **4. Contract Currency = Functional Currency**

**Condition:** Contract currency matches the functional/default currency

**Business Logic:**
- When contract currency = functional currency, no currency conversion is needed
- Forex rate is set to NULL
- Forex amount is not calculated (remains 0)

**Code Reference (line 13498-13526):**
```javascript
var defaultCurrency = i21.ModuleMgr.SystemManager.getCompanyPreference("intDefaultCurrencyId");

// If contract has same counter currency with functional currency, forex fields will not be used
if ((data[0].ysnUseFXPrice ?? 0) == 1 
    && data[0].intCurrencyExchangeRateId != null 
    && data[0].dblRate != null 
    && data[0].intFXPriceUOMId != null 
    && data[0].intSeqCurrencyId != defaultCurrency 
    && (data[0].intCashCurrencyId ?? 0) != data[0].intInvoiceCurrencyId) {
    // Set forex rate
    detail1.set('dblForexRate', data[0].dblRate);
} else {
    // Clear forex fields
    detail1.set('dblForexRate', null);
    detail1.set('intForexCurrencyId', null);
    detail1.set('strForexCurrency', null);
}
```

**Result:** `dblForexAmount = 0`

---

### **5. Contract Seq FX Tab Not Configured**

**Condition:** `ysnValidFX = 0` (Contract Sequence FX tab is not set)

**From View Logic:**
- When `ysnValidFX = 0`, the view returns `dblRate = NULL`
- No forex rate is available for calculation

**Result:** `dblForexAmount = 0`

---

## When Forex Amount is POPULATED

The Forex Amount will be **calculated and populated** when ALL of the following conditions are met:

### **Required Conditions:**

1. ✅ **Price UOM is set** (`intPriceUOMId` is not NULL)
2. ✅ **Forex Rate is available** (`dblForexRate` is not NULL and not 0)
3. ✅ **Net Weight is available** (`dblNet` is not NULL and not 0)
4. ✅ **Contract currency ≠ Functional currency** (conversion needed)
5. ✅ **Contract Seq FX tab is configured** (`ysnValidFX = 1`), OR
6. ✅ **Pricing type conditions are met** (for outright pricing scenarios)

---

## Calculation Components

### **1. Amount (`dblAmount`)**

**Formula:**
```javascript
dblAmount = convertQtyBtwUOM(itemUOM, intFromUOMId, intPriceUOMId, dblNet) × dblUnitPrice
```

**Components:**
- `itemUOM` - Item UOM object
- `intFromUOMId` - Source UOM ID (from weight unit measure or item UOM)
- `intPriceUOMId` - Target UOM ID (Price UOM from contract)
- `dblNet` - Net weight
- `dblUnitPrice` - Unit price (may include quality/optionality premiums)

**Sub-Currency Adjustment:**
```javascript
if (ysnSubCurrency) {
    dblAmount = dblAmount / 100
}
```

---

### **2. Forex Rate (`dblForexRate`)**

**Source:** Contract detail (`CD.dblRate`)

**Conditions for Populated Rate:**
- `ysnValidFX = 1` (Contract Seq FX tab is set)
- `intSeqCurrencyId ≠ DefaultCurrencyId` (contract currency ≠ functional currency)
- Pricing type matches conditions:
  - Outright Pricing: `CH.intPricingTypeId IN (2,8)` AND `CD.intPricingTypeId IN (1,2)`
  - Standard Pricing: `CH.intPricingTypeId IN (1,2,8)` AND `CD.intPricingTypeId IN (1,2)`

---

### **3. Forex Amount (`dblForexAmount`)**

**Formula:**
```javascript
dblForexAmount = roundNumber(dblAmount × dblForexRate, 4)
```

**Rounding:** Rounded to 4 decimal places

---

## Business Rules

### **Rule 1: No Conversion Needed**

**When:** Contract currency = Functional currency

**Action:** Forex rate and forex amount are set to NULL/0

**Reason:** No currency conversion is required

---

### **Rule 2: Contract Seq FX Tab Required**

**When:** Contract has different currency than functional currency

**Action:** Forex rate is only populated if Contract Seq FX tab is configured

**Reason:** Ensures proper currency conversion setup

---

### **Rule 3: Price UOM Required**

**When:** Calculating amount and forex amount

**Action:** Calculation only executes if Price UOM is set

**Reason:** UOM conversion is required to calculate amount in price UOM

---

### **Rule 4: Net Weight Required**

**When:** Calculating amount

**Action:** Amount calculation requires net weight

**Reason:** Quantity conversion between UOMs requires weight

---

## Examples

### **Example 1: Forex Amount is Populated**

**Scenario:**
- Contract Currency: EUR
- Functional Currency: USD
- Forex Rate: 1.10
- Net Weight: 1000 kg
- Unit Price: 50 EUR/MT
- Price UOM: MT
- Contract Seq FX tab: Configured (`ysnValidFX = 1`)

**Calculation:**
1. Convert quantity: 1000 kg → 1 MT
2. Calculate Amount: 1 MT × 50 EUR/MT = 50 EUR
3. Calculate Forex Amount: 50 EUR × 1.10 = 55 USD

**Result:** `dblForexAmount = 55.0000`

---

### **Example 2: Forex Amount is Empty (Same Currency)**

**Scenario:**
- Contract Currency: USD
- Functional Currency: USD
- Net Weight: 1000 kg
- Unit Price: 50 USD/MT

**Calculation:**
1. Forex Rate: NULL (same currency, no conversion needed)
2. Calculate Amount: 1 MT × 50 USD/MT = 50 USD
3. Calculate Forex Amount: 50 USD × NULL = 0

**Result:** `dblForexAmount = 0`

---

### **Example 3: Forex Amount is Empty (No Price UOM)**

**Scenario:**
- Contract Currency: EUR
- Functional Currency: USD
- Forex Rate: 1.10
- Net Weight: 1000 kg
- Unit Price: 50 EUR/MT
- **Price UOM: NULL** ❌

**Calculation:**
1. `if(to)` evaluates to false (Price UOM is NULL)
2. Calculation is skipped
3. `dblForexAmount` remains 0

**Result:** `dblForexAmount = 0`

---

### **Example 4: Forex Amount is Empty (No Forex Rate)**

**Scenario:**
- Contract Currency: EUR
- Functional Currency: USD
- **Forex Rate: NULL** ❌ (Contract Seq FX tab not configured)
- Net Weight: 1000 kg
- Unit Price: 50 EUR/MT
- Price UOM: MT

**Calculation:**
1. Calculate Amount: 1 MT × 50 EUR/MT = 50 EUR
2. Calculate Forex Amount: 50 EUR × NULL = 0

**Result:** `dblForexAmount = 0`

---

## Database Fields

### **Table: `tblLGLoadDetail`**

| Field | Data Type | Description |
|-------|-----------|-------------|
| `dblForexAmount` | `NUMERIC(18,6)` | Calculated forex amount |
| `dblAmount` | `NUMERIC(18,6)` | Base amount in contract currency |
| `dblForexRate` | `NUMERIC(18,6)` | Forex exchange rate |
| `intForexRateTypeId` | `INT` | Forex rate type ID |
| `intForexCurrencyId` | `INT` | Forex currency ID |
| `intPriceUOMId` | `INT` | Price UOM ID |
| `dblNet` | `NUMERIC(18,6)` | Net weight |

---

## Summary

### **Key Points:**

1. **Formula:** `Forex Amount = Amount × Forex Rate`

2. **Forex Amount is EMPTY when:**
   - Price UOM is missing (`intPriceUOMId` is NULL)
   - Forex Rate is NULL or zero
   - Net Weight is missing (`dblNet` is NULL or 0)
   - Contract currency = Functional currency (no conversion needed)
   - Contract Seq FX tab is not configured (`ysnValidFX = 0`)

3. **Forex Amount is POPULATED when:**
   - All required fields are present (Price UOM, Forex Rate, Net Weight)
   - Contract currency ≠ Functional currency
   - Contract Seq FX tab is configured OR pricing type conditions are met

4. **Calculation Flow:**
   ```
   Check Price UOM → Calculate Amount → Apply Forex Rate → Round to 4 decimals
   ```

5. **Business Logic:**
   - Forex amount is only calculated when currency conversion is needed
   - If contract currency = functional currency, forex fields are cleared
   - Contract Seq FX tab configuration determines if forex rate is available

---

*This document explains how the Forex Amount is computed in the LS Order screen and the conditions that determine when it's empty versus populated.*


