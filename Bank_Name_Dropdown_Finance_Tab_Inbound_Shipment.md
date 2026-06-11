# Bank Name Dropdown Field in Finance Tab of Inbound Shipment Screen

## Summary

**The Bank Name dropdown field in the Finance tab (Trade Finance tab) of the Inbound Load Shipment screen gets its values from the `tblCMBank` table via the `cmbufbank` store type.**

---

## Field Location

### **UI Configuration:**

**File:** `ShipmentSchedule.js` (Line 9025-9055)

```javascript
{
    xtype: 'gridcombobox',
    itemId: 'cboBankName',
    fieldLabel: 'Bank Name',
    labelWidth: 130,
    displayField: 'strBankName',
    valueField: 'strBankName',
    columns: [
        {
            dataIndex: 'intBankAccountId',
            dataType: 'numeric',
            hidden: true
        },
        {
            dataIndex: 'intBankId',
            dataType: 'numeric',
            hidden: true
        },
        {
            dataIndex: 'strBankName',
            dataType: 'string',
            text: 'Bank Name',
            flex: 1
        },
        {
            dataIndex: 'strBankAccountNo',
            dataType: 'string',
            text: 'Bank Account No',
            flex: 1
        }
    ]
}
```

**Tab Location:**
- **Tab:** Finance (Trade Finance)
- **Field ID:** `cboBankName`
- **Field Type:** Grid ComboBox
- **Display Field:** `strBankName`
- **Value Field:** `strBankName`

---

## View Model Store Configuration

### **Store Definition:**

**File:** `ShipmentScheduleViewModel.js` (Line 688-691)

```javascript
//Trade Finance
bank: {
    storeId: 'bankAccountsPagedBankLS',
    type: 'cmbufbank'
}
```

**Key Points:**
- **Store Type:** `cmbufbank` (Cash Management Buffered Bank)
- **Store ID:** `bankAccountsPagedBankLS`
- **Store Alias:** `bank` (used in view model bindings)

### **View Model Binding:**

**File:** `ShipmentScheduleViewController.js` (Line 2266-2271)

```javascript
cboBankName: {
    value: '{current.strBankName}',
    store: '{bank}',
    origValueField: 'intBankId',
    origUpdateField: 'intBankId'
}
```

**Binding Details:**
- **Store:** `{bank}` (references the `bank` store in view model)
- **Value:** Bound to `current.strBankName`
- **Original Value Field:** `intBankId` (stored in database)
- **Original Update Field:** `intBankId` (updated when changed)

---

## Data Source: tblCMBank Table

### **Table Definition:**

**File:** `tblCMBank.sql`

**Primary Fields:**
```sql
CREATE TABLE [dbo].[tblCMBank] (
    [intBankId]             INT            IDENTITY (1, 1) NOT NULL,
    [strBankName]           NVARCHAR (250) COLLATE Latin1_General_CI_AS NOT NULL,
    [strContact]            NVARCHAR (150) COLLATE Latin1_General_CI_AS NULL,
    [strAddress]            NVARCHAR (65)  COLLATE Latin1_General_CI_AS NULL,
    [strZipCode]            NVARCHAR (42)  COLLATE Latin1_General_CI_AS NULL,
    [strCity]               NVARCHAR (85)  COLLATE Latin1_General_CI_AS NULL,
    [strState]              NVARCHAR (60)  COLLATE Latin1_General_CI_AS NULL,
    [strCountry]            NVARCHAR (75)  COLLATE Latin1_General_CI_AS NULL,
    [strPhone]              NVARCHAR (30)  COLLATE Latin1_General_CI_AS NULL,
    [strFax]                NVARCHAR (30)  COLLATE Latin1_General_CI_AS NULL,
    [strWebsite]            NVARCHAR (125) COLLATE Latin1_General_CI_AS NULL,
    [strEmail]              NVARCHAR (225) COLLATE Latin1_General_CI_AS NULL,
    [strRTN]                NVARCHAR (MAX) COLLATE Latin1_General_CI_AS NULL,
    [strIBAN]               VARCHAR (40) COLLATE Latin1_General_CI_AS NULL,
    [strSwiftCode]          VARCHAR (11) COLLATE Latin1_General_CI_AS NULL,
    [strBICCode]            VARCHAR (8) COLLATE Latin1_General_CI_AS NULL,
    [intCreatedUserId]      INT            NULL,
    [dtmCreated]            DATETIME       NULL,
    [intLastModifiedUserId] INT            NULL,
    [dtmLastModified]       DATETIME       NULL,
    [ysnDelete]             BIT            NULL,
    [dtmDateDeleted]        DATETIME       NULL,
    [ysnInternational]      BIT            NULL,
    [intConcurrencyId]      INT            DEFAULT 1 NOT NULL,
    CONSTRAINT [PK_tblCMBank] PRIMARY KEY CLUSTERED ([intBankId] ASC)
);
```

**Key Fields:**
- **`intBankId`** - Primary key (stored in `tblLGLoad.intBankId`)
- **`strBankName`** - Bank name (displayed in dropdown)
- **`ysnDelete`** - Soft delete flag (may filter deleted banks)

---

## Store Type: cmbufbank

### **Store Type Definition:**

**Type:** `cmbufbank` (Cash Management Buffered Bank)

**Characteristics:**
- **Module:** Cash Management
- **Store Type:** Buffered Store (paged/lazy loading)
- **Purpose:** Provides bank master data for dropdowns

**Expected API Endpoint:**
- Likely: `/CashManagement/api/Bank/Search` or similar
- Returns banks from `tblCMBank` table
- May filter by `ysnDelete = 0` (active banks only)

---

## Data Flow

### **1. Store Initialization:**

```
View Model → bank store (type: cmbufbank)
  ↓
Store loads from API endpoint
  ↓
Returns banks from tblCMBank table
```

### **2. Dropdown Population:**

```
cboBankName (GridComboBox)
  ↓
Bound to store: '{bank}'
  ↓
Displays: strBankName
  ↓
Stores: intBankId (in current.intBankId)
```

### **3. Selection Handler:**

**File:** `ShipmentScheduleViewController.js` (Line 16353-16383)

```javascript
onBankNameSelect: function(combo, records)
{
    var me = this;
    var win = this.getView();
    var vm = win.viewModel;
    var current = vm.data.current;

    if (!current) return;

    current.set('intBankId', records[0].get('intBankId'));
    current.set('strBankName', records[0].get('strBankName'));
    // Clears related fields when bank changes
    current.set('strTradeFinanceNo', '');
    current.set('intBankAccountId', null);
    current.set('intBorrowingFacilityId', null);
    // ... other fields cleared
}
```

**What Happens:**
- When bank is selected, `intBankId` is stored in `tblLGLoad.intBankId`
- `strBankName` is stored in `tblLGLoad.strBankName`
- Related trade finance fields are cleared

---

## Database Storage

### **Load Table Fields:**

**Table:** `tblLGLoad`

**Fields:**
- **`intBankId`** - Foreign key to `tblCMBank.intBankId`
- **`strBankName`** - Bank name (denormalized for display)

**Relationship:**
```sql
tblLGLoad.intBankId → tblCMBank.intBankId
```

---

## Verification Queries

### **Check Available Banks:**

```sql
-- Get all active banks
SELECT 
    intBankId,
    strBankName,
    strContact,
    strCity,
    strCountry,
    ysnDelete,
    dtmDateDeleted
FROM tblCMBank
WHERE ISNULL(ysnDelete, 0) = 0
ORDER BY strBankName
```

### **Check Bank Used in Load:**

```sql
-- Check bank assigned to a load
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    L.intBankId,
    L.strBankName,
    B.strBankName AS BankNameFromTable,
    B.strContact,
    B.strCity,
    B.strCountry
FROM tblLGLoad L
LEFT JOIN tblCMBank B ON B.intBankId = L.intBankId
WHERE L.intLoadId = @intLoadId
```

### **Check Bank Accounts for Bank:**

```sql
-- Get bank accounts for a specific bank
SELECT 
    BA.intBankAccountId,
    BA.strBankAccountNo,
    BA.strAccountName,
    BA.intBankId,
    B.strBankName
FROM tblCMBankAccount BA
INNER JOIN tblCMBank B ON B.intBankId = BA.intBankId
WHERE BA.intBankId = @intBankId
  AND ISNULL(BA.ysnDelete, 0) = 0
ORDER BY BA.strBankAccountNo
```

---

## Related Fields

### **Bank Account Dropdown:**

**Field:** `cboBankAccountNo`
- **Store:** `{bankAccounts}` (type: `cmbufbankaccounts`)
- **Filtered by:** `intBankId` (from bank name selection)
- **Source Table:** `tblCMBankAccount`

**Binding:**
```javascript
cboBankAccountNo: {
    value: '{current.strBankAccountNo}',
    store: '{bankAccounts}',
    defaultFilters: [
        {
            column: 'intBankId',
            value: '{current.intBankId}',
            conjunction: 'and'
        }
    ]
}
```

---

## Summary

### **Answer:**

**The Bank Name dropdown field in the Finance tab of the Inbound Load Shipment screen gets its values from:**

1. ✅ **Store Type:** `cmbufbank` (Cash Management Buffered Bank)
2. ✅ **Store ID:** `bankAccountsPagedBankLS`
3. ✅ **Data Source:** `tblCMBank` table
4. ✅ **Display Field:** `strBankName`
5. ✅ **Value Field:** `strBankName` (display) / `intBankId` (stored)

### **Data Flow:**

```
tblCMBank (Database)
  ↓
API Endpoint (CashManagement/Bank/Search)
  ↓
cmbufbank Store
  ↓
View Model: bank store
  ↓
cboBankName Dropdown
  ↓
Displays: strBankName
  ↓
Stores: intBankId in tblLGLoad.intBankId
```

### **Key Points:**

- **Table:** `tblCMBank` contains all bank master data
- **Store:** `cmbufbank` provides buffered/paged access to banks
- **Field:** `cboBankName` displays `strBankName` from the store
- **Storage:** Selected bank's `intBankId` is stored in `tblLGLoad.intBankId`
- **Filtering:** May filter by `ysnDelete = 0` to show only active banks

---

*This document explains where the Bank Name dropdown field gets its values in the Finance tab of the Inbound Load Shipment screen.*
