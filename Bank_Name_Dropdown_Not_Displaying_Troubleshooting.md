# Bank Names Not Displaying in Finance Tab Dropdown - Troubleshooting Guide

## Summary

**This document identifies the common reasons why bank names may not display in the Bank Name dropdown field in the Finance tab of the Inbound Load Shipment screen and provides solutions.**

---

## Root Causes

### **1. Finance Tab is Hidden**

**Condition:** The Finance (Trade Finance) tab may be hidden based on certain conditions.

**File:** `ShipmentScheduleViewModel.js` (Line 2215-2228)

```javascript
hideTradeFinanceTab: function(get){
    var bHide = true;
    var intSourceType = get('current.intSourceType');
    var intPurchaseSale = get('current.intPurchaseSale');
    var ysnTradeFinanceEnabled = iRely.Functions.checkIfLicensed('Contract Management');

    if (ysnTradeFinanceEnabled && !(!intSourceType || intSourceType === 1 || intSourceType === 7))
        bHide = false;

    if (intPurchaseSale === 2 || intPurchaseSale === 4)
        bHide = true;

    return bHide;
}
```

**Tab is Hidden When:**
- ❌ **Trade Finance License Not Enabled:** `ysnTradeFinanceEnabled = false`
- ❌ **Invalid Source Type:** `intSourceType` is `NULL`, `1`, or `7`
- ❌ **Outbound Shipment:** `intPurchaseSale = 2` (Sale/Outbound)
- ❌ **Dropship:** `intPurchaseSale = 4` (Dropship)

**Tab is Visible When:**
- ✅ **Trade Finance License Enabled:** `ysnTradeFinanceEnabled = true`
- ✅ **Valid Source Type:** `intSourceType` is `2`, `3`, `4`, `5`, `6`, or `8`
- ✅ **Inbound Shipment:** `intPurchaseSale = 1` (Purchase/Inbound) or `3` (Dropship Inbound)

**Solution:**
1. Verify Trade Finance license is enabled
2. Check `intSourceType` value (should be 2, 3, 4, 5, 6, or 8)
3. Verify `intPurchaseSale = 1` for inbound shipments

---

### **2. No Banks in Database**

**Condition:** The `tblCMBank` table may be empty or all banks are deleted.

**Check Query:**
```sql
-- Check if any banks exist
SELECT COUNT(*) AS BankCount
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 0
```

**Solution:**
- Create banks in the Bank Master screen
- Ensure banks are not soft-deleted (`ysnDelete = 0`)

---

### **3. All Banks are Soft-Deleted**

**Condition:** All banks have `ysnDelete = 1` or `dtmDateDeleted IS NOT NULL`.

**Check Query:**
```sql
-- Check deleted banks
SELECT 
    intBankId,
    strBankName,
    ysnDelete,
    dtmDateDeleted
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 1
   OR dtmDateDeleted IS NOT NULL
```

**Solution:**
- Restore deleted banks by setting `ysnDelete = 0` and `dtmDateDeleted = NULL`
- Or create new banks

---

### **4. Store Not Loading**

**Condition:** The `cmbufbank` store may not be loading properly.

**Store Configuration:**
```javascript
bank: {
    storeId: 'bankAccountsPagedBankLS',
    type: 'cmbufbank'
}
```

**Possible Issues:**
- Store not auto-loading
- API endpoint not responding
- Network/connectivity issues
- Store initialization errors

**Solution:**
1. Check browser console for JavaScript errors
2. Verify API endpoint is accessible
3. Check network tab for failed requests
4. Verify Cash Management module is properly installed

---

### **5. API Endpoint Issues**

**Condition:** The backend API endpoint for banks may be failing or returning no data.

**Expected Endpoint:**
- Likely: `/CashManagement/api/Bank/Search` or similar

**Solution:**
1. Check API logs for errors
2. Verify Cash Management module is installed
3. Test API endpoint directly
4. Check database connectivity from API

---

### **6. Store Filtering Issues**

**Condition:** The store may have filters applied that exclude all banks.

**Note:** The `cboBankName` dropdown does NOT have explicit `defaultFilters` in the binding, so this is less likely.

**Check:**
```javascript
cboBankName: {
    value: '{current.strBankName}',
    store: '{bank}',
    origValueField: 'intBankId',
    origUpdateField: 'intBankId'
    // No defaultFilters defined
}
```

**Solution:**
- Check if any global filters are applied to the store
- Verify store is not filtered elsewhere in code

---

### **7. Field Binding Issues**

**Condition:** The dropdown field may not be properly bound to the store.

**Binding:**
```javascript
cboBankName: {
    store: '{bank}',  // References view model store
    displayField: 'strBankName',
    valueField: 'strBankName'
}
```

**Solution:**
1. Verify view model store `bank` is properly defined
2. Check store ID matches: `bankAccountsPagedBankLS`
3. Verify store type `cmbufbank` is registered

---

### **8. Permission/Security Issues**

**Condition:** User may not have permission to view banks.

**Solution:**
- Check user permissions for Cash Management module
- Verify user has access to Bank Master data
- Check security roles and permissions

---

## Diagnostic Steps

### **Step 1: Verify Finance Tab is Visible**

**Check:**
1. Open Inbound Load Shipment screen
2. Verify "Finance" or "Trade Finance" tab is visible
3. If tab is hidden, check conditions above

**Query to Check Load Settings:**
```sql
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.intSourceType,
    L.intPurchaseSale,
    -- Source Type: 1=Manual, 2=Contract, 3=Allocation, 4=Order, 5=Trade Finance, 6=Trade Finance Allocation, 7=Unallocated, 8=Other
    -- Purchase Sale: 1=Purchase/Inbound, 2=Sale/Outbound, 3=Dropship Inbound, 4=Dropship Outbound
    CASE L.intSourceType
        WHEN 1 THEN 'Manual'
        WHEN 2 THEN 'Contract'
        WHEN 3 THEN 'Allocation'
        WHEN 4 THEN 'Order'
        WHEN 5 THEN 'Trade Finance'
        WHEN 6 THEN 'Trade Finance Allocation'
        WHEN 7 THEN 'Unallocated'
        WHEN 8 THEN 'Other'
        ELSE 'Unknown'
    END AS SourceTypeName,
    CASE L.intPurchaseSale
        WHEN 1 THEN 'Purchase/Inbound'
        WHEN 2 THEN 'Sale/Outbound'
        WHEN 3 THEN 'Dropship Inbound'
        WHEN 4 THEN 'Dropship Outbound'
        ELSE 'Unknown'
    END AS PurchaseSaleName
FROM tblLGLoad L
WHERE L.intLoadId = @intLoadId
```

**Expected Values for Visible Tab:**
- `intSourceType` IN (2, 3, 4, 5, 6, 8)
- `intPurchaseSale` = 1 (Inbound)

---

### **Step 2: Check Banks in Database**

**Query:**
```sql
-- Get all active banks
SELECT 
    intBankId,
    strBankName,
    strContact,
    strCity,
    strCountry,
    ysnDelete,
    dtmDateDeleted,
    ysnInternational
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 0
ORDER BY strBankName
```

**Expected Result:**
- Should return at least one bank record
- `ysnDelete` should be `0` or `NULL`
- `dtmDateDeleted` should be `NULL`

---

### **Step 3: Check Browser Console**

**Steps:**
1. Open browser Developer Tools (F12)
2. Go to Console tab
3. Look for JavaScript errors related to:
   - Store loading
   - API calls
   - Store initialization

**Common Errors:**
- `Store not found: cmbufbank`
- `API call failed: /CashManagement/api/Bank/Search`
- `Cannot read property 'bank' of undefined`

---

### **Step 4: Check Network Tab**

**Steps:**
1. Open browser Developer Tools (F12)
2. Go to Network tab
3. Filter by "XHR" or "Fetch"
4. Look for requests to:
   - `/CashManagement/api/Bank/Search`
   - `/api/Bank/Search`
   - Similar bank-related endpoints

**Check:**
- Request status (200 = success, 404 = not found, 500 = server error)
- Response data (should contain bank records)
- Request/response headers

---

### **Step 5: Verify Store Initialization**

**Check in Browser Console:**
```javascript
// Get the view model
var vm = Ext.ComponentQuery.query('shipmentschedule')[0].getViewModel();

// Check if bank store exists
var bankStore = vm.getStore('bank');
console.log('Bank Store:', bankStore);

// Check store data
if (bankStore) {
    console.log('Store Count:', bankStore.getCount());
    console.log('Store Data:', bankStore.getData().items);
    console.log('Store Proxy:', bankStore.getProxy());
}
```

**Expected:**
- Store should exist
- Store should have data (count > 0)
- Store proxy should be configured

---

### **Step 6: Check Trade Finance License**

**Query:**
```sql
-- Check if Trade Finance/Contract Management is licensed
-- This is typically stored in license or company preference tables
-- Exact table depends on licensing implementation
```

**Frontend Check:**
```javascript
// In browser console
var ysnTradeFinanceEnabled = iRely.Functions.checkIfLicensed('Contract Management');
console.log('Trade Finance Enabled:', ysnTradeFinanceEnabled);
```

**Expected:**
- Should return `true` for Trade Finance to be available

---

## Solutions by Issue

### **Issue: Finance Tab is Hidden**

**Solution 1: Enable Trade Finance License**
- Contact system administrator
- Verify Contract Management/Trade Finance module is licensed

**Solution 2: Fix Source Type**
- For inbound shipments, ensure `intSourceType` is NOT 1 or 7
- Valid values: 2, 3, 4, 5, 6, 8

**Solution 3: Verify Purchase/Sale Type**
- For inbound shipments, ensure `intPurchaseSale = 1`
- Do not use `intPurchaseSale = 2` (outbound) or `4` (dropship outbound)

---

### **Issue: No Banks in Database**

**Solution:**
1. Navigate to Bank Master screen
2. Create new bank records
3. Ensure `ysnDelete = 0`
4. Refresh Load Shipment screen

---

### **Issue: All Banks Deleted**

**Solution 1: Restore Deleted Banks**
```sql
-- Restore a specific bank
UPDATE tblCMBank
SET ysnDelete = 0,
    dtmDateDeleted = NULL
WHERE intBankId = @intBankId
```

**Solution 2: Create New Banks**
- Use Bank Master screen to create new banks

---

### **Issue: Store Not Loading**

**Solution 1: Refresh Store**
```javascript
// In browser console
var vm = Ext.ComponentQuery.query('shipmentschedule')[0].getViewModel();
var bankStore = vm.getStore('bank');
bankStore.load();
```

**Solution 2: Check API Endpoint**
- Verify Cash Management API is running
- Check API logs for errors
- Test endpoint directly

**Solution 3: Clear Browser Cache**
- Clear browser cache and cookies
- Hard refresh (Ctrl+F5)

---

### **Issue: API Endpoint Failing**

**Solution:**
1. Check API server logs
2. Verify database connectivity
3. Test API endpoint with Postman or similar tool
4. Check API authentication/authorization

---

### **Issue: Permission Issues**

**Solution:**
1. Verify user has Cash Management module access
2. Check user role permissions
3. Verify user can access Bank Master screen
4. Contact system administrator to grant permissions

---

## Verification Queries

### **Check Load Configuration:**
```sql
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.intSourceType,
    L.intPurchaseSale,
    L.intBankId,
    L.strBankName,
    B.strBankName AS BankNameFromTable
FROM tblLGLoad L
LEFT JOIN tblCMBank B ON B.intBankId = L.intBankId
WHERE L.intLoadId = @intLoadId
```

### **Check Available Banks:**
```sql
SELECT 
    COUNT(*) AS ActiveBankCount
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 0
```

### **Check Bank Store Data:**
```sql
-- This simulates what the store should return
SELECT 
    intBankId,
    strBankName,
    strContact,
    strCity,
    strCountry
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 0
ORDER BY strBankName
```

---

## Summary

### **Most Common Causes:**

1. ✅ **Finance Tab Hidden** - Check `intSourceType` and `intPurchaseSale` values
2. ✅ **No Banks in Database** - Create banks in Bank Master
3. ✅ **All Banks Deleted** - Restore or create new banks
4. ✅ **Store Not Loading** - Check browser console and network tab
5. ✅ **API Endpoint Issues** - Verify Cash Management API is working
6. ✅ **License Not Enabled** - Enable Trade Finance/Contract Management license

### **Quick Fix Checklist:**

- [ ] Verify Finance tab is visible
- [ ] Check `intSourceType` is valid (2, 3, 4, 5, 6, 8)
- [ ] Verify `intPurchaseSale = 1` for inbound
- [ ] Check banks exist in `tblCMBank` table
- [ ] Verify banks are not deleted (`ysnDelete = 0`)
- [ ] Check browser console for errors
- [ ] Verify Trade Finance license is enabled
- [ ] Test API endpoint directly
- [ ] Check user permissions

---

*This document provides troubleshooting steps for when bank names are not displaying in the Finance tab dropdown of the Inbound Load Shipment screen.*
