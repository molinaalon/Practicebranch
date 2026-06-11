# Can Invoice Be Created from Load Shipment When Pricing Type Equals Cash/Priced?

## Summary

**YES, you CAN create invoices from Load Shipment (LS) when the pricing type equals 1 (Priced/Cash).**

The validation logic in the stored procedures **specifically excludes pricing type 1** from pricing validation checks, allowing invoices to be created without additional pricing requirements.

---

## Pricing Type Definitions

### **Master Table: `tblCTPricingType`**

**File:** `1_MasterTables.sql` (Line 94-109)

```sql
--tblCTPricingType
IF NOT EXISTS(SELECT * FROM tblCTPricingType WHERE intPricingTypeId = 1)
BEGIN
    INSERT INTO tblCTPricingType
    SELECT 1,'Priced',1  -- ✅ Pricing Type 1 = 'Priced'
END

IF NOT EXISTS(SELECT * FROM tblCTPricingType WHERE intPricingTypeId = 2)
BEGIN
    INSERT INTO tblCTPricingType
    SELECT 2,'Basis',1   -- Pricing Type 2 = 'Basis'
END
```

**Key Points:**
- **`intPricingTypeId = 1`** = **'Priced'** (also referred to as "Cash" pricing)
- **`intPricingTypeId = 2`** = **'Basis'** (requires price fixation)
- **`intPricingTypeId = 6`** = Another type (also excluded from validation)

**Note:** "Cash" pricing refers to contracts with a fixed cash price (`dblCashPrice`), not a separate pricing type. Pricing type 1 is "Priced" which uses cash price.

---

## Invoice Creation Validation Logic

### **1. For Dropship Loads (`uspLGCreateInvoiceForDropShip`)**

**File:** `uspLGCreateInvoiceForDropShip.sql` (Line 54-80)

```sql
IF ((SELECT TOP 1 ISNULL(ysnAllowInvoiceForPartialPriced, 0) FROM tblLGCompanyPreference) = 0)
BEGIN
    IF EXISTS (SELECT TOP 1 1 FROM 
                tblCTContractDetail CD
                JOIN tblLGLoadDetail LD ON CD.intContractDetailId = LD.intSContractDetailId
                JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId 
                WHERE L.intLoadId = @intLoadId AND CD.intPricingTypeId NOT IN (1, 6)) AND @intType = 1
    BEGIN
        -- Error: Contract not priced
        SET @ErrorMessageNotPriced = 'Contract No. ' + @strInvoiceNumber + '/' + @strLoadNumber + ' is not Priced. Unable to create Direct Invoice.';
        RAISERROR(@ErrorMessageNotPriced, 16, 1);
        RETURN 0;
    END
END
```

**Key Logic:**
- **`CD.intPricingTypeId NOT IN (1, 6)`** = Only checks contracts that are NOT pricing type 1 or 6
- **Pricing type 1 is EXCLUDED** from this validation
- **Result:** Invoices can be created for pricing type 1 without additional validation

### **2. For Sale Loads (`uspLGCreateInvoiceForShipment`)**

**File:** `uspLGCreateInvoiceForShipment.sql` (Line 459-487)

```sql
IF ((SELECT TOP 1 ISNULL(ysnAllowInvoiceForPartialPriced, 0) FROM tblLGCompanyPreference) = 0)
BEGIN
    IF EXISTS (SELECT TOP 1 1 FROM 
                tblCTContractDetail CD
                JOIN tblLGLoadDetail LD ON CD.intContractDetailId = LD.intSContractDetailId
                JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId 
                WHERE L.intLoadId = @intLoadId AND CD.intPricingTypeId IN (2)) AND @intType = 1
    BEGIN
        -- Check if Basis contract is fully priced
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
        SET @ErrorMessageNotPriced = 'Contract No. ' + @InvoiceNumber + '/' + @ShipmentNumber + ' is not fully priced. Unable to create Direct Invoice.';
        RAISERROR(@ErrorMessageNotPriced, 16, 1);
        RETURN 0;
    END
END
```

**Key Logic:**
- **`CD.intPricingTypeId IN (2)`** = Only checks Basis contracts (pricing type 2)
- **Pricing type 1 is NOT checked** in this validation
- **Result:** Invoices can be created for pricing type 1 without price fixation validation

---

## Why Pricing Type 1 is Allowed

### **Business Logic:**

1. **Priced Contracts (Type 1):**
   - Have a **fixed cash price** (`dblCashPrice`)
   - Price is **already determined** at contract creation
   - **No price fixation required**
   - **Ready for invoicing** immediately

2. **Basis Contracts (Type 2):**
   - Require **price fixation** process
   - Price is determined later based on futures market
   - **Must be fully priced** before invoicing (unless company preference allows partial)

3. **Validation Purpose:**
   - Ensures **Basis contracts** are fully priced before invoicing
   - **Priced contracts** don't need this validation because price is already set

---

## Invoice Creation Flow

### **For Pricing Type 1 (Priced/Cash):**

1. **Load is Posted:**
   - Load must be posted (`ysnPosted = true`)
   - Load must not be cancelled (`ysnCancelled = false`)

2. **User Clicks "Direct" Invoice:**
   - Menu is visible and enabled
   - API call is made

3. **Stored Procedure Execution:**
   - `uspLGProcessInvoice` determines transaction type
   - Calls appropriate stored procedure:
     - **Sale** (`intPurchaseSale = 2`) → `uspLGCreateInvoiceForShipment`
     - **Dropship** (`intPurchaseSale = 3`) → `uspLGCreateInvoiceForDropShip`

4. **Pricing Validation:**
   - **Pricing type 1 is EXCLUDED** from validation checks
   - Invoice creation proceeds normally
   - **No pricing errors** for type 1 contracts

5. **Invoice Created:**
   - Invoice is successfully created
   - Uses `dblCashPrice` from contract detail

---

## Comparison: Pricing Type 1 vs Type 2

### **Pricing Type 1 (Priced/Cash):**

| Aspect | Details |
|--------|---------|
| **Validation** | ✅ **EXCLUDED** from pricing validation |
| **Price Source** | `dblCashPrice` from contract detail |
| **Price Fixation** | ❌ Not required |
| **Invoice Creation** | ✅ **Allowed** without additional checks |
| **Error Messages** | ❌ No pricing errors for type 1 |

### **Pricing Type 2 (Basis):**

| Aspect | Details |
|--------|---------|
| **Validation** | ⚠️ **REQUIRED** - must be fully priced |
| **Price Source** | Calculated from basis + futures |
| **Price Fixation** | ✅ **Required** - all lots must be fixed |
| **Invoice Creation** | ⚠️ **Conditional** - only if fully priced |
| **Error Messages** | ⚠️ "Contract is not fully priced" if incomplete |

---

## Verification Queries

### **Check Contract Pricing Type:**

```sql
-- Check pricing type for a specific load
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    CD.intContractDetailId,
    CD.intPricingTypeId,
    PT.strPricingType,
    CD.dblCashPrice,
    CASE 
        WHEN CD.intPricingTypeId = 1 THEN 'Can Create Invoice (Priced)'
        WHEN CD.intPricingTypeId = 2 THEN 'May Require Price Fixation (Basis)'
        ELSE 'Check Pricing Type'
    END AS InvoiceStatus
FROM tblLGLoad L
JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
JOIN tblCTContractDetail CD ON CD.intContractDetailId = LD.intSContractDetailId
LEFT JOIN tblCTPricingType PT ON PT.intPricingTypeId = CD.intPricingTypeId
WHERE L.intLoadId = @intLoadId
```

### **Check Existing Invoices for Pricing Type 1:**

```sql
-- Check if invoices were created for pricing type 1 contracts
SELECT 
    ARI.intInvoiceId,
    ARI.strInvoiceNumber,
    L.intLoadId,
    L.strLoadNumber,
    CD.intPricingTypeId,
    PT.strPricingType,
    CD.dblCashPrice
FROM tblARInvoice ARI
JOIN tblARInvoiceDetail ARID ON ARI.intInvoiceId = ARID.intInvoiceId
JOIN tblLGLoadDetail LD ON LD.intLoadDetailId = ARID.intLoadDetailId
JOIN tblLGLoad L ON L.intLoadId = LD.intLoadId
JOIN tblCTContractDetail CD ON CD.intContractDetailId = LD.intSContractDetailId
LEFT JOIN tblCTPricingType PT ON PT.intPricingTypeId = CD.intPricingTypeId
WHERE CD.intPricingTypeId = 1  -- Priced/Cash
  AND ARI.strTransactionType = 'Invoice'
ORDER BY ARI.dtmDate DESC
```

---

## Company Preference Impact

### **`ysnAllowInvoiceForPartialPriced`:**

**Location:** `tblLGCompanyPreference.ysnAllowInvoiceForPartialPriced`

**Impact on Pricing Type 1:**
- **NONE** - Pricing type 1 is excluded from this validation
- This preference only affects **Basis contracts** (type 2)

**Impact on Pricing Type 2:**
- **`ysnAllowInvoiceForPartialPriced = 0`** → Basis contracts must be fully priced
- **`ysnAllowInvoiceForPartialPriced = 1`** → Basis contracts can be partially priced

---

## Summary

### **Answer:**

**✅ YES, you CAN create invoices from Load Shipment when pricing type equals 1 (Priced/Cash).**

### **Reasons:**

1. ✅ **Validation Logic Excludes Type 1:**
   - `uspLGCreateInvoiceForDropShip`: Checks `NOT IN (1, 6)`
   - `uspLGCreateInvoiceForShipment`: Checks `IN (2)` only

2. ✅ **Priced Contracts Are Ready:**
   - Have fixed cash price (`dblCashPrice`)
   - No price fixation required
   - No additional validation needed

3. ✅ **No Errors for Type 1:**
   - Pricing validation skips type 1
   - Invoice creation proceeds normally
   - Uses cash price from contract

### **When Invoice Creation May Fail:**

❌ **Load not posted** (`ysnPosted = false`)  
❌ **Load cancelled** (`ysnCancelled = true`)  
❌ **Basis contracts not fully priced** (type 2, when preference disallows partial)  
❌ **Other business rule violations** (duplicate invoice, etc.)

### **When Invoice Creation Succeeds:**

✅ **Load posted** and not cancelled  
✅ **Pricing type = 1** (Priced/Cash) - **No additional checks**  
✅ **Pricing type = 2** (Basis) - If fully priced or preference allows partial  
✅ **All required data present** (customer, location, etc.)

---

*This document confirms that invoices can be created from Load Shipment for pricing type 1 (Priced/Cash) contracts without additional pricing validation.*
