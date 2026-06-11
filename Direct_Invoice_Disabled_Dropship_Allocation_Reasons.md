# Reasons Why "Direct" Invoice is Disabled for Dropship Allocations

## Summary

**The "Direct" invoice option is disabled for dropship allocations because the stored procedure `uspLGCreateInvoiceForDropShip` requires a contract detail to be linked to the load detail, but allocations (source type 4) may not have contracts linked.**

---

## Invoice Processing Flow

### **1. Frontend (JavaScript):**

**File:** `ShipmentScheduleViewController.js` (Line 12801-12858)

```javascript
onInvoiceClick: function(button, e, eOpts)
{
    var win = this.getView();
    var vm = win.viewModel;
    var current = vm.data.current;
    var invoiceType = (button.text === 'Direct') ? '' : button.text + ' ';
    var intType = (invoiceType === 'Proforma ') ? 3 
                : (invoiceType === 'Provisional ') ? 2
                : 1

    if (current.phantom === true)
        return;

    if (!current.data.ysnPosted && intType !== 3)
        return;

    // Calls API: ./logistics/api/shipmentload/processinvoice
    Ext.Ajax.request({
        url: './logistics/api/shipmentload/processinvoice',
        params: {
            intLoadId: current.get('intLoadId'),
            intType: intType,
            intBankAccountId: intBankAccountId
        },
        method: 'GET',
        ...
    });
}
```

### **2. API Controller:**

**File:** `ShipmentLoadController.cs` (Line 431-455)

```csharp
[HttpGet]
[ActionName("ProcessInvoice")]
public async Task<HttpResponseMessage> ProcessInvoice(int intLoadId, int intType, int? intBankAccountId, [FromBody] int newInvoiceId)
{
    LoadScheduleSaveResult saveResult = new LoadScheduleSaveResult();
    saveResult = await _bl.ProcessInvoice(intLoadId, intType, intBankAccountId);
    ...
}
```

### **3. Business Layer:**

**File:** `ShipmentLoadBl.cs` (Line 2547-2594)

```csharp
public async Task<LoadScheduleSaveResult> ProcessInvoice(int intLoadId, int intType = 1, int? intBankAccountId = null)
{
    // Calls stored procedure: uspLGProcessInvoice
    await _db.ContextManager.Database.ExecuteSqlCommandAsync(
        "uspLGProcessInvoice @intLoadId, @intEntityUserSecurityId, @intType, @intBankAccountId, @intNewInvoiceId out", 
        param);
    ...
}
```

### **4. Stored Procedure Router:**

**File:** `uspLGProcessInvoice.sql` (Line 1-47)

```sql
CREATE PROCEDURE uspLGProcessInvoice
	@intLoadId INT,
	@intEntityUserSecurityId INT,
	@intType INT = 1, /* 1 - Direct, 2 - Provisional, 3 - Proforma */
	@intBankAccountId INT = NULL,
	@intNewInvoiceId INT OUTPUT
AS	
BEGIN TRY
	DECLARE @intPurchaseSale INT
	DECLARE @strLoadNumber NVARCHAR(100)
	DECLARE @ysnUnShip BIT
	DECLARE @NewInvoiceId INT
	DECLARE @strErrMsg NVARCHAR(MAX)

	SELECT @intPurchaseSale = intPurchaseSale
		,@strLoadNumber = strLoadNumber
	FROM tblLGLoad
	WHERE intLoadId = @intLoadId

	IF @intPurchaseSale = 2  -- Sale
	BEGIN
		EXEC uspLGCreateInvoiceForShipment
			@intLoadId = @intLoadId,
			@intUserId = @intEntityUserSecurityId,
			@intType = @intType,
			@intBankAccountId = @intBankAccountId,
			@NewInvoiceId = @NewInvoiceId OUTPUT
	END
	ELSE IF @intPurchaseSale = 3  -- Dropship
	BEGIN
		EXEC uspLGCreateInvoiceForDropShip
			@intLoadId = @intLoadId,
			@intUserId = @intEntityUserSecurityId,
			@intType = @intType,
			@Post = 0,
			@NewInvoiceId = @NewInvoiceId OUTPUT
	END

	SELECT @intNewInvoiceId = @NewInvoiceId
END TRY
```

**Key Logic:**
- **`intPurchaseSale = 2`** (Sale) → Calls `uspLGCreateInvoiceForShipment`
- **`intPurchaseSale = 3`** (Dropship) → Calls `uspLGCreateInvoiceForDropShip`

---

## Root Cause: Contract Detail Requirement

### **Stored Procedure: `uspLGCreateInvoiceForDropShip`**

**File:** `uspLGCreateInvoiceForDropShip.sql` (Line 231-237)

```sql
FROM [tblLGLoad] L
JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
JOIN tblCTContractDetail CD ON CD.intContractDetailId = LD.intSContractDetailId  -- ⚠️ REQUIRES CONTRACT
JOIN tblCTContractHeader CH ON CH.intContractHeaderId = CD.intContractHeaderId
JOIN vyuLGAdditionalColumnForContractDetailView AD ON AD.intContractDetailId = CD.intContractDetailId
INNER JOIN [tblARCustomer] ARC ON LD.intCustomerEntityId = ARC.[intEntityId]
WHERE L.intLoadId = @intLoadId
```

**Problem:**
- The stored procedure uses an **INNER JOIN** on `tblCTContractDetail`
- This requires `LD.intSContractDetailId` to be **NOT NULL**
- For **allocations** (source type 4), `intSContractDetailId` may be **NULL** because allocations don't necessarily have contracts linked
- When `intSContractDetailId` is NULL, the JOIN returns **no rows**, causing the stored procedure to fail

---

## Source Type Configuration

### **Source Type Definitions:**

**File:** `ShipmentScheduleViewModel.js` (Line 113-176)

```javascript
sourceType: {
    data: [
        {
            strSourceType: 'None',
            intSourceType: 1,
            ysnDropShip: false,
            ...
        },
        {
            strSourceType: 'Contracts',
            intSourceType: 2,
            ysnDropShip: true,  // ✅ Contracts support dropship
            ...
        },
        {
            strSourceType: 'Allocations',
            intSourceType: 4,
            ysnDropShip: true,  // ✅ Allocations support dropship
            ...
        },
        ...
    ]
}
```

**Key Points:**
- **Allocations** (`intSourceType = 4`) are configured to support dropship (`ysnDropShip: true`)
- However, allocations may not have contracts linked (`intSContractDetailId = NULL`)
- The invoice creation logic assumes contracts are linked for dropship loads

---

## Why Direct Invoice Fails for Dropship Allocations

### **Scenario:**

1. **Load Created:**
   - Source Type: **Allocation** (`intSourceType = 4`)
   - Transaction Type: **Dropship** (`intPurchaseSale = 3`)
   - Load Detail: `intSContractDetailId = NULL` (no contract linked)

2. **User Clicks "Direct" Invoice:**
   - Menu is visible (load is posted)
   - Menu is enabled (load is not cancelled)
   - API call is made

3. **Stored Procedure Execution:**
   - `uspLGProcessInvoice` determines `intPurchaseSale = 3` (Dropship)
   - Calls `uspLGCreateInvoiceForDropShip`
   - **FAILS** because `JOIN tblCTContractDetail` returns no rows when `intSContractDetailId IS NULL`

4. **Error Result:**
   - SQL error: "No rows returned" or similar
   - Invoice creation fails
   - User sees error message

---

## UI Disable Conditions

### **Menu Configuration:**

**File:** `ShipmentScheduleViewController.js` (Line 378-381)

```javascript
mnuDirectInv: {
    hidden:'{!isPosted}',      // Hidden if not posted
    disabled: '{isCancelled}'   // Disabled if cancelled
}
```

**Current Logic:**
- **Hidden:** When load is not posted (`ysnPosted = false`)
- **Disabled:** When load is cancelled (`ysnCancelled = true`)

**Missing Logic:**
- **No check** for source type = Allocation
- **No check** for `intSContractDetailId IS NULL`
- **No check** for dropship without contract

---

## Additional Validation in Stored Procedure

### **Pricing Validation:**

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
        RAISERROR('Contract No. ' + @strInvoiceNumber + '/' + @strLoadNumber + ' is not Priced. Unable to create Direct Invoice.', 16, 1);
        RETURN 0;
    END
END
```

**This validation also assumes contracts exist**, which may not be true for allocations.

---

## Solutions

### **Option 1: Link Contract to Allocation (Recommended)**

**Action:**
- When creating a dropship allocation load, ensure a contract is linked
- Set `intSContractDetailId` on the load detail
- This allows the stored procedure to work correctly

**SQL Check:**
```sql
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.intPurchaseSale,
    L.intSourceType,
    LD.intLoadDetailId,
    LD.intSContractDetailId
FROM tblLGLoad L
JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
WHERE L.intLoadId = @intLoadId
  AND L.intPurchaseSale = 3  -- Dropship
  AND L.intSourceType = 4    -- Allocation
  AND LD.intSContractDetailId IS NULL  -- No contract linked
```

### **Option 2: Modify Stored Procedure**

**Action:**
- Modify `uspLGCreateInvoiceForDropShip` to handle allocations without contracts
- Use LEFT JOIN instead of INNER JOIN for contract details
- Provide default values when contract is missing

**Note:** This requires significant changes to the stored procedure logic.

### **Option 3: Disable Direct Invoice for Allocations**

**Action:**
- Add UI logic to disable Direct invoice when:
  - Source Type = Allocation (`intSourceType = 4`)
  - AND Transaction Type = Dropship (`intPurchaseSale = 3`)
  - AND `intSContractDetailId IS NULL`

**Implementation:**
```javascript
// In ShipmentScheduleViewModel.js
disableDirectInvoiceForAllocation: function(get) {
    var intSourceType = get('current.intSourceType');
    var intPurchaseSale = get('current.intPurchaseSale');
    var hasContract = get('current.intSContractDetailId') !== null;
    
    // Disable if allocation dropship without contract
    if (intSourceType === 4 && intPurchaseSale === 3 && !hasContract) {
        return true;
    }
    return false;
}

// In ShipmentScheduleViewController.js
mnuDirectInv: {
    hidden:'{!isPosted}',
    disabled: '{isCancelled || disableDirectInvoiceForAllocation}'
}
```

---

## Verification Queries

### **Check Load Details:**

```sql
-- Check if dropship allocation has contract linked
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.intPurchaseSale,
    L.intSourceType,
    LD.intLoadDetailId,
    LD.intSContractDetailId,
    CASE 
        WHEN LD.intSContractDetailId IS NULL THEN 'No Contract Linked'
        ELSE 'Contract Linked'
    END AS ContractStatus
FROM tblLGLoad L
JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
WHERE L.intPurchaseSale = 3  -- Dropship
  AND L.intSourceType = 4    -- Allocation
ORDER BY L.intLoadId DESC
```

### **Check Invoice Creation Attempts:**

```sql
-- Check for failed invoice creation attempts
SELECT TOP 100
    intExportLogId,
    strName,
    strModule,
    strStatus,
    strMessage,
    dtmCreated
FROM tblSMExportLog
WHERE strModule = 'Logistics'
  AND strName LIKE '%Invoice%'
  AND strStatus = 'Failed'
ORDER BY dtmCreated DESC
```

---

## Summary

### **Root Cause:**

**The "Direct" invoice option is disabled/fails for dropship allocations because:**

1. ✅ **Dropship loads** (`intPurchaseSale = 3`) use `uspLGCreateInvoiceForDropShip`
2. ✅ **Stored procedure requires** contract detail to be linked (`intSContractDetailId NOT NULL`)
3. ✅ **Allocations** (`intSourceType = 4`) may not have contracts linked
4. ✅ **INNER JOIN fails** when `intSContractDetailId IS NULL`, causing no rows to be returned

### **Why It's Not Disabled in UI:**

- The UI only checks if load is posted and not cancelled
- **No validation** for source type or contract existence
- The error occurs **at the stored procedure level**, not in the UI

### **Recommended Solution:**

1. **Link contracts to allocations** when creating dropship loads
2. **OR** modify the stored procedure to handle allocations without contracts
3. **OR** add UI validation to disable Direct invoice for allocations without contracts

---

*This document explains why the "Direct" invoice option is disabled/fails for dropship allocations and provides solutions to resolve the issue.*
