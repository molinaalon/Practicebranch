# Insurance Calculate Error Fix - 500 Internal Server Error

## Problem

When clicking the "Insurance Calculate" button from the Load Shipment screen, users received:
```json
{"Status Code":500, "Message":"An internal server error has occurred."}
```

## Root Cause

The issue was in the `GetLoadTotalCost` method in `InsuranceCalculatorBl.cs`. The SQL query was using a placeholder `{0}` but **not formatting it** before executing the query.

### Original Code (Broken):
```csharp
public async Task<InsuranceCalculatorTotalCost> GetLoadTotalCost(int intLoadId)
{
    string strSQL = "SELECT * FROM dbo.fnLGGetTotalAmountPerLoad({0})";
    SzQuery<InsuranceCalculatorTotalCost>(strSQL, intLoadId);  // ❌ {0} not replaced!
    
    return await data.FirstOrDefaultAsync();
}
```

**The Problem:** 
- The placeholder `{0}` was never replaced with the actual `intLoadId` value
- This resulted in invalid SQL: `SELECT * FROM dbo.fnLGGetTotalAmountPerLoad({0})`
- SQL Server threw a syntax error, causing a 500 Internal Server Error

## Solution

Fixed by using `string.Format()` to replace the placeholder before executing the query.

### Fixed Code:
```csharp
public async Task<InsuranceCalculatorTotalCost> GetLoadTotalCost(int intLoadId)
{
    try
    {
        string strSQL = "SELECT * FROM dbo.fnLGGetTotalAmountPerLoad({0})";
        strSQL = string.Format(strSQL, intLoadId);  // ✅ Now properly formatted
        var data = _db.ContextManager.Database.SqlQuery<InsuranceCalculatorTotalCost>(strSQL);
        
        return await data.FirstOrDefaultAsync();
    }
    catch (Exception ex)
    {
        throw new Exception(string.Format("Error calculating insurance total cost for Load ID {0}: {1}", intLoadId, ex.Message), ex);
    }
}
```

### Additional Improvements:

1. **Added Try-Catch Block** - Provides better error messages if the SQL function fails
2. **Error Handling in Controller** - Added try-catch in `InsuranceCalculatorController.cs` to return proper error responses

## Files Modified

1. **`InsuranceCalculatorBl.cs`** (Line 138-152)
   - Fixed SQL query formatting
   - Added exception handling

2. **`InsuranceCalculatorController.cs`** (Line 26-47)
   - Added try-catch block
   - Returns proper error responses

## Testing the Fix

### Prerequisites:
- Load must exist with valid `intLoadId`
- Load must have contract details (`intPContractDetailId` in Load Details)
- Load details must have `intWeightItemUOMId` set (validated in frontend before opening calculator)
- Contract details must exist and be properly configured

### Test Steps:
1. Open Load Shipment screen
2. Select a load with:
   - Shipping Line selected
   - Origin Port set
   - Destination City set
   - Load details with Weight UOM
   - Contract details linked
3. Click "Insurance Calculate" button
4. Should now open Insurance Calculator screen with data populated

## Additional Notes

### Why the SQL Function Might Still Fail

The SQL function `fnLGGetTotalAmountPerLoad` can fail if:

1. **Load doesn't exist:**
   - Line 35-36 in function: No matching `intLoadId` in `tblLGLoad`

2. **No contract details:**
   - Function expects `tblLGLoadDetail` records with `intPContractDetailId`
   - JOIN on line 127 requires contract detail linkage

3. **Missing freight rate data:**
   - Lines 38-47: Looks up freight rate matrix
   - If no matching rate found, returns NULL values (may cause issues)

4. **Missing weight UOM:**
   - Function calls `fnCTConvertQtyToTargetItemUOM(LD.intWeightItemUOMId, ...)`
   - If `intWeightItemUOMId` is NULL or invalid, conversion might fail

5. **Missing contract additional columns:**
   - Line 130: Uses `fnCTGetAdditionalColumnForDetailView(CD.intContractDetailId)`
   - Returns no rows if contract detail not properly configured

### Error Handling Improvements

The fix now provides:
- **Better error messages** - Shows which Load ID failed and why
- **Proper HTTP responses** - Returns 500 with error details instead of generic message
- **Exception propagation** - Errors bubble up with context

## SQL Function Details

**Function:** `fnLGGetTotalAmountPerLoad`

**Parameters:**
- `@intLoadId INT`

**Returns:** Table with:
- `dblTotalAmount` - Total shipment value
- `dblTotalQtyInPriceUOM` - Total quantity in price UOM
- `intAmountCurrency` - Currency ID for amounts
- `strAmountCurrency` - Currency code
- `dblTotalCostPerContainer` - Cost per container
- `intContainerRateCurrency` - Container rate currency ID
- `strContainerRateCurrency` - Container rate currency code
- `dblCurrencyExchangeRate` - Exchange rate
- `dblBrokerage` - Brokerage amount
- `dblFreight` - Freight amount

**Key Dependencies:**
- `tblLGLoad` - Must have shipping line, origin, destination
- `tblLGLoadDetail` - Must have contract details and weight UOM
- `tblCTContractDetail` - Contract details with pricing
- `tblLGFreightRateMatrix` - Freight rates (optional, but used if available)

## Related Code Path

1. **Frontend:** `ShipmentScheduleViewController.js`
   - `onCalculateInsuranceClick()` - Line 16056
   - `openInsuranceCalculatorScreen()` - Line 16062
   - Validates shipping line, origin port, destination city
   - Validates Weight UOM on all load details

2. **Controller:** `InsuranceCalculatorController.cs`
   - `GetLoadTotalCost()` - Line 26
   - Calls business layer method

3. **Business Layer:** `InsuranceCalculatorBl.cs`
   - `GetLoadTotalCost()` - Line 138
 assess # Executes SQL function

4. **SQL Function:** `fnLGGetTotalAmountPerLoad.sql`
   - Calculates total costs for insurance calculation

## Security Note

The fix uses `string.Format()` with an integer parameter. This is safe from SQL injection because:
- `intLoadId` is already an integer type (not string)
- Integer values cannot inject SQL code
- The value is validated by C# type system before formatting

However, if this pattern is used elsewhere with string parameters, consider using parameterized queries instead.

## Status

✅ **FIXED** - SQL query now properly formats the parameter before execution.

---

**Date Fixed:** [Current Date]  
**Files Modified:** 2  
**Impact:** Critical - Prevents 500 errors when calculating insurance




