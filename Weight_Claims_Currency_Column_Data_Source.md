# Weight Claims Screen - Currency Column Data Source

## Overview

This document explains where the **Currency** column is fetched in the Weight Claims screen.

---

## Data Flow Summary

```
Database Table (tblLGWeightClaimDetail)
    ↓
SQL View (vyuLGGetOpenWeightClaim / vyuLGWeightClaimSearch)
    ↓
Business Layer (WeightClaimBl)
    ↓
API Controller (WeightClaimController)
    ↓
Frontend Store (BufferedOpenWeightClaim)
    ↓
UI Grid Column (colClaimCurrency)
```

---

## 1. Database Storage

### Table: `tblLGWeightClaimDetail`

**Field:** `intCurrencyId` (INT, NULLABLE)

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Tables\tblLGWeightClaimDetail.sql`

**Definition:**
```sql
[intCurrencyId] INT NULL,
CONSTRAINT [FK_tblLGWeightClaimDetail_tblSMCurrency_intCurrencyId] 
    FOREIGN KEY ([intCurrencyId]) REFERENCES [tblSMCurrency]([intCurrencyID])
```

**Purpose:** Stores the currency ID reference for each weight claim detail record.

---

## 2. SQL Views

### View 1: `vyuLGGetOpenWeightClaim` (For Open Weight Claims)

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGGetOpenWeightClaim.sql`

**Currency Field:** `strSeqCurrency` (Line 53)

**SQL Join:**
```sql
LEFT JOIN tblSMCurrency CUR ON CUR.intCurrencyID = PC.intSeqCurrencyId
```

**Field Definition:**
```sql
,strSeqCurrency = CUR.strCurrency
```

**Note:** This view is used for **open weight claims** (pending claims not yet created). The currency comes from `tblLGPendingClaim.intSeqCurrencyId`.

---

### View 2: `vyuLGWeightClaimSearch` (For Existing Weight Claims)

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGWeightClaimSearch.sql`

**Currency Field:** `strCurrency` (Line 43)

**SQL Join:**
```sql
LEFT JOIN tblSMCurrency SM ON SM.intCurrencyID = WD.intCurrencyId
```

**Field Definition:**
```sql
,strCurrency = SM.strCurrency
```

**Source Table:** `tblLGWeightClaimDetail` (alias: `WD`)

**Key Points:**
- Joins `tblLGWeightClaimDetail.intCurrencyId` to `tblSMCurrency.intCurrencyID`
- Retrieves `strCurrency` from `tblSMCurrency` table
- Used for **existing weight claims** that have been created

**Full Join Context:**
```sql
FROM tblLGWeightClaim WC
    JOIN tblLGWeightClaimDetail WD ON WD.intWeightClaimId = WC.intWeightClaimId
    ...
    LEFT JOIN tblSMCurrency SM ON SM.intCurrencyID = WD.intCurrencyId
```

---

## 3. Backend Model

### Model: `vyuLGGetOpenWeightClaim`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.Model\Metadata\vyuLGGetOpenWeightClaim.cs`

**Property:**
```csharp
public string strSeqCurrency { get; set; }
```

**Note:** This is for open weight claims.

---

### Model: `vyuLGWeightClaimSearch`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.Model\Metadata\vyuLGWeightClaimSearch.cs`

**Property:**
```csharp
public string strCurrency { get; set; }
public int? intCurrencyId { get; set; }
```

**Note:** This is for existing weight claims.

---

## 4. Business Layer

### Method: `GetOpenWeightClaims`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.BusinessLayer\Implementation\WeightClaimBl.cs`

**Code:**
```csharp
public async Task<GetResult<vyuLGGetOpenWeightClaim>> GetOpenWeightClaims(GetParameter param)
{
    var query = _db.GetQuery<vyuLGGetOpenWeightClaim>().Filter(param, true);

    return new GetResult<vyuLGGetOpenWeightClaim>()
    {
        data = await query.Execute(param, "strLoadNumber", "DESC").ToListAsync(param.cancellationToken),
        total = await query.CountAsync(param.cancellationToken)
    };
}
```

**Purpose:** Retrieves open weight claims from `vyuLGGetOpenWeightClaim` view.

**Currency Field:** `strSeqCurrency`

---

### Method: `SearchWeightClaims`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.BusinessLayer\Implementation\WeightClaimBl.cs`

**Code:**
```csharp
public async Task<GetResult<vyuLGWeightClaimSearch>> SearchWeightClaims(GetParameter param)
{
    var query = _db.GetQuery<vyuLGWeightClaimSearch>().Filter(param, true);
    // ... additional logic
}
```

**Purpose:** Retrieves existing weight claims from `vyuLGWeightClaimSearch` view.

**Currency Field:** `strCurrency`

---

## 5. API Controller

### Endpoint: `GetOpenWeightClaims`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.WebAPI\Controllers\WeightClaimController.cs`

**Code:**
```csharp
[HttpGet]
[ActionName("GetOpenWeightClaims")]
public async Task<HttpResponseMessage> GetOpenWeightClaims(GetParameter param)
{
    var data = await _bl.GetOpenWeightClaims(param);
    return Request.CreateResponse(HttpStatusCode.OK, data);
}
```

**URL:** `GET /Logistics/api/WeightClaim/GetOpenWeightClaims`

**Purpose:** Returns open weight claims (pending claims).

---

### Endpoint: `SearchWeightClaims`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.WebAPI\Controllers\WeightClaimController.cs`

**Code:**
```csharp
[HttpGet]
[ActionName("SearchWeightClaims")]
public async Task<HttpResponseMessage> SearchWeightClaims(GetParameter param)
{
    return Request.CreateResponse(HttpStatusCode.OK, await _bl.SearchWeightClaims(param));
}
```

**URL:** `GET /Logistics/api/WeightClaim/SearchWeightClaims`

**Purpose:** Returns existing weight claims.

---

## 6. Frontend Store

### Store: `BufferedOpenWeightClaim`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\store\BufferedOpenWeightClaim.js`

**Configuration:**
```javascript
Ext.define('Logistics.store.BufferedOpenWeightClaim', {
    extend: 'Ext.data.BufferedStore',
    alias: 'store.lgbufferedopenweightclaim',
    
    model: 'Logistics.model.OpenWeightClaim',
    storeId: 'OpenWeightClaim',
    pageSize: 50,
    
    proxy: {
        type: 'rest',
        api: {
            read: './Logistics/api/WeightClaim/GetOpenWeightClaims'
        },
        reader: {
            type: 'json',
            rootProperty: 'data',
            messageProperty: 'message'
        }
    }
});
```

**Purpose:** Loads open weight claims data from the API.

---

## 7. View Model

### Store Definition: `currency`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\WeightClaimsViewModel.js`

**Code:**
```javascript
stores: {
    currency: {
        type: 'currencybuffered'
    }
}
```

**Purpose:** Provides the currency dropdown store for the currency editor in the grid.

**Store Type:** `i21.store.CurrencyBuffered` - A buffered store containing all available currencies from `tblSMCurrency`.

---

## 8. UI Grid Column

### Column: `colClaimCurrency`

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\WeightClaims.js`

**Definition:**
```javascript
{
    xtype: 'gridcolumn',
    itemId: 'colClaimCurrency',
    text: 'Currency',
    editor: {
        xtype: 'gridcombobox',
        columns: [
            {
                dataIndex: 'intCurrencyID',
                dataType: 'numeric',
                hidden: true
            },
            {
                dataIndex: 'strCurrency',
                dataType: 'string',
                text: 'Currency',
                flex: 1
            }
        ],
        itemId: 'cboClaimCurrency',
        displayField: 'strCurrency',
        valueField: 'strCurrency'
    }
}
```

**View Controller Binding:**
```javascript
colClaimCurrency: {
    dataIndex: 'strCurrency',
    editor: {
        store: '{currency}'
    }
}
```

**Key Points:**
- **Data Index:** `strCurrency` - The field name from the model/store
- **Editor Store:** `{currency}` - References the currency store from the view model
- **Display Field:** `strCurrency` - Shows the currency code/name
- **Value Field:** `strCurrency` - Stores the currency string value

---

## 9. Data Model (Frontend)

### Model: `OpenWeightClaim`

**Location:** (Referenced in store, likely in `app/model/` directory)

**Expected Fields:**
- `strCurrency` or `strSeqCurrency` - Currency string value
- `intCurrencyId` - Currency ID (if available)

---

## Summary

### For Open Weight Claims (Pending Claims):

1. **Source:** `tblLGPendingClaim.intSeqCurrencyId`
2. **View:** `vyuLGGetOpenWeightClaim`
3. **Field:** `strSeqCurrency`
4. **API:** `GetOpenWeightClaims`
5. **Model:** `vyuLGGetOpenWeightClaim`

### For Existing Weight Claims:

1. **Source:** `tblLGWeightClaimDetail.intCurrencyId`
2. **View:** `vyuLGWeightClaimSearch`
3. **Field:** `strCurrency`
4. **API:** `SearchWeightClaims`
5. **Model:** `vyuLGWeightClaimSearch`

### Currency Dropdown Store:

- **Type:** `i21.store.CurrencyBuffered`
- **Source:** `tblSMCurrency` table
- **Purpose:** Provides list of available currencies for selection in the grid editor

---

## Key Database Tables

| Table | Field | Purpose |
|-------|-------|---------|
| `tblLGWeightClaimDetail` | `intCurrencyId` | Stores currency ID for weight claim details |
| `tblSMCurrency` | `intCurrencyID` | Master currency table |
| `tblSMCurrency` | `strCurrency` | Currency code/name |
| `tblLGPendingClaim` | `intSeqCurrencyId` | Currency ID for pending claims (open claims) |

---

## Data Flow Diagram

```
┌─────────────────────────────────────┐
│  tblLGWeightClaimDetail             │
│  intCurrencyId (INT)                │
└──────────────┬──────────────────────┘
               │
               │ JOIN
               ▼
┌─────────────────────────────────────┐
│  tblSMCurrency                       │
│  intCurrencyID (PK)                 │
│  strCurrency (Currency Code)        │
└──────────────┬──────────────────────┘
               │
               │ SELECT
               ▼
┌─────────────────────────────────────┐
│  vyuLGWeightClaimSearch              │
│  strCurrency = SM.strCurrency       │
└──────────────┬──────────────────────┘
               │
               │ Query
               ▼
┌─────────────────────────────────────┐
│  WeightClaimBl.SearchWeightClaims  │
│  (Business Layer)                   │
└──────────────┬──────────────────────┘
               │
               │ HTTP GET
               ▼
┌─────────────────────────────────────┐
│  WeightClaimController              │
│  /api/WeightClaim/SearchWeightClaims│
└──────────────┬──────────────────────┘
               │
               │ AJAX Request
               ▼
┌─────────────────────────────────────┐
│  BufferedOpenWeightClaim Store      │
│  (Frontend)                         │
└──────────────┬──────────────────────┘
               │
               │ Data Binding
               ▼
┌─────────────────────────────────────┐
│  Grid Column: colClaimCurrency      │
│  dataIndex: 'strCurrency'          │
└─────────────────────────────────────┘
```

---

## Important Notes

1. **Two Different Views:**
   - **Open Claims:** Uses `vyuLGGetOpenWeightClaim` with `strSeqCurrency`
   - **Existing Claims:** Uses `vyuLGWeightClaimSearch` with `strCurrency`

2. **Currency Storage:**
   - Currency ID is stored in `tblLGWeightClaimDetail.intCurrencyId`
   - Currency string is retrieved via JOIN to `tblSMCurrency`

3. **Editor Store:**
   - The currency dropdown editor uses `i21.store.CurrencyBuffered`
   - This store contains all available currencies from `tblSMCurrency`

4. **Data Binding:**
   - Grid column uses `dataIndex: 'strCurrency'` to bind to the model field
   - Editor allows selection from the currency store

---

## Code Locations Summary

| Component | Location |
|-----------|----------|
| **Database Table** | `i21_sqlscriptsWaMa\i21Database\dbo\Tables\tblLGWeightClaimDetail.sql` |
| **SQL View (Existing)** | `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGWeightClaimSearch.sql` |
| **SQL View (Open)** | `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGGetOpenWeightClaim.sql` |
| **Backend Model (Existing)** | `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.Model\Metadata\vyuLGWeightClaimSearch.cs` |
| **Backend Model (Open)** | `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.Model\Metadata\vyuLGGetOpenWeightClaim.cs` |
| **Business Layer** | `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.BusinessLayer\Implementation\WeightClaimBl.cs` |
| **API Controller** | `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.WebAPI\Controllers\WeightClaimController.cs` |
| **Frontend Store** | `i21_logisticsWaMa\i21_logisticsEcom\app\store\BufferedOpenWeightClaim.js` |
| **View Model** | `i21_logisticsWaMa\i21_logisticsEcom\app\view\WeightClaimsViewModel.js` |
| **UI Grid Column** | `i21_logisticsWaMa\i21_logisticsEcom\app\view\WeightClaims.js` |
| **View Controller** | `i21_logisticsWaMa\i21_logisticsEcom\app\view\WeightClaimsViewController.js` |

---

*This document provides a complete trace of where the currency column is fetched in the Weight Claims screen.*




