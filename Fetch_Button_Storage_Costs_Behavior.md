# Fetch Button Behavior - Storage Costs Tab in Load Shipment Screen

## Overview

The **Fetch** button in the Storage Costs tab retrieves lot information from the load details and populates the storage costs grid with lots that can be used for storage cost calculation.

---

## UI Location

### Screen: Shipment Schedule / Load Shipment
- **Tab:** Storage Costs
- **Button ID:** `btnFetchLots`
- **Button Text:** "Fetch"
- **Icon:** `small-task`
- **Location in View:** `ShipmentSchedule.js` (Line 8565-8570)

### Visual Context:
```
┌─────────────────────────────────────────┐
│  Storage Costs Tab                      │
├─────────────────────────────────────────┤
│  [Remove] [Fetch] [Filter]              │  ← Fetch button here
├─────────────────────────────────────────┤
│  Grid: Storage Costs                    │
│  - Contract Number                      │
│  - Lot Number                            │
│  - Quantity                              │
│  - Currency                              │
│  - etc.                                  │
└─────────────────────────────────────────┘
```

---

## Button Handler

### Event Handler
**File:** `ShipmentScheduleViewController.js` (Line 15136-15203)

**Method:** `onFetchLotsClick(button, e, eOpts)`

---

## Behavior Flow

### Step 1: Validation

The button performs two critical validations before proceeding:

#### Validation 1: Load Number Check
```javascript
if((!strLoadNumber) || (strLoadNumber === null) || (strLoadNumber === ''))
{
    iRely.Functions.showErrorDialog('Please save the changes and try to fetch lots.');
    return;
}
```

**Condition:** Load must have a saved `strLoadNumber`  
**Error Message:** "Please save the changes and try to fetch lots."

#### Validation 2: Currency Check
```javascript
if ((!intCurrencyId) || (intCurrencyId === null) || (intCurrencyId === 0) )
{
    iRely.Functions.showErrorDialog('Please select currency at the header level.');
    win.down('#cboCurrency').markInvalid('This field is required.');
    return;
}
```

**Condition:** Load header must have a currency selected  
**Error Message:** "Please select currency at the header level."  
**UI Action:** Marks the currency field as invalid

### Step 2: Create Store and Set Filter

```javascript
var storeInv = Ext.create('Logistics.store.LoadStorageCostLots');
var grdStorageCosts = win.down('#grdStorageCosts');
var storageCostStore = grdStorageCosts.getStore();

var filter1 = [
    { column: 'intLoadId', value: intLoadId, condition: 'eq'}
];
storeInv.setRemoteFilter(true);
storeInv.clearFilter(true);
storeInv.addFilter(filter1, false);
```

**Actions:**
1. Creates a new store instance: `LoadStorageCostLots`
2. Gets reference to the storage costs grid and its store
3. Creates filter for the current Load ID
4. Sets remote filtering and applies filter

### Step 3: Load Data from Backend

```javascript
storeInv.load({
    callback: function(records, operation, success) {
        if(success) {
            // Process records...
        }
    }
});
```

**API Call:** `GET /Logistics/api/ShipmentLoad/GetLoadStorageCostLots`  
**Filter:** `intLoadId = {currentLoadId}`

### Step 4: Process and Populate Grid

Upon successful data retrieval:

```javascript
if(success) {
    current.tblLGLoadStorageCosts().removeAll();  // Clear existing records
    
    records.forEach(function (loadDetailLots) {
        var storageCosts = Ext.create('Logistics.model.LoadStorageCost', {
            strContractNumber: loadDetailLots.get('strContractNumber'),
            intContractSeq: loadDetailLots.get('intContractSeq'),
            dtmUpdatedAvailabilityDate: loadDetailLots.get('dtmUpdatedAvailabilityDate'),
            intLoadId: loadDetailLots.get('intLoadId'),
            intItemId: loadDetailLots.get('intItemId'),
            intLotId: loadDetailLots.get('intLotId'),
            intLoadDetailLotId: loadDetailLots.get('intLoadDetailLotId'),
            dblLotQuantity: loadDetailLots.get('dblLotQuantity'),
            dblNet: loadDetailLots.get('dblNet'),
            strLotNumber: loadDetailLots.get('strLotNumber'),
            strItemNo: loadDetailLots.get('strItemNo'),
            strQtyUOM: loadDetailLots.get('strQtyUOM'),
            intPriceCurrencyId: loadDetailLots.get('intSeqCurrency'),
            strPriceCurrency: loadDetailLots.get('strSeqCurrency'),
            ysnSubCurrency: loadDetailLots.get('ysnSeqSubCurrency'),
            intCurrency: loadDetailLots.get('intLoadCurrency'),
            strCurrency: loadDetailLots.get('strLoadCurrency'),
            strRowState:'Added'  // Mark as new record
        });
        storageCostStore.add(storageCosts);  // Add to grid store
    });
}
```

**Actions:**
1. **Clears existing storage costs** from the grid
2. **Iterates through fetched records** (lots)
3. **Creates new storage cost records** with:
   - Contract information
   - Lot details (number, quantity, net weight)
   - Item information
   - Currency information
   - Row state set to "Added" (new record)
4. **Adds records to the grid store**

---

## Data Source

### Backend API

**Endpoint:** `GET /Logistics/api/ShipmentLoad/GetLoadStorageCostLots`

**Controller:** `ShipmentLoadController.cs` (Line 223-228)
```csharp
[ActionName("GetLoadStorageCostLots")]
public async Task<HttpResponseMessage> GetLoadStorageCostLots(GetParameter param)
{
    var data = await _bl.GetLoadStorageCostLots(param);
    return Request.CreateResponse(HttpStatusCode.OK, data);
}
```

**Business Logic:** `ShipmentLoadBl.cs` (Line 1861-1871)
```csharp
public async Task<GetResult<vyuLGLoadStorageCostLots>> GetLoadStorageCostLots(GetParameter param)
{
    var query = _db.GetQuery<vyuLGLoadStorageCostLots>()
                   .Filter(param, true);
    
    return new GetResult<vyuLGLoadStorageCostLots>()
    {
        data = await query.Execute(param, "intLoadId", "ASC").ToListAsync(param.cancellationToken),
        total = await query.CountAsync(param.cancellationToken)
    };
}
```

### SQL View

**View:** `vyuLGLoadStorageCostLots` (SQL View)

**Query Logic:**
```sql
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    LD.intLoadDetailId,
    CH.strContractNumber,
    CD.intContractSeq,
    CD.dtmUpdatedAvailabilityDate,
    LDL.intLoadDetailLotId,
    LOT.intLotId,
    LOT.strLotNumber,
    LOT.dblQty,
    LOT.dblWeight,
    LDL.dblLotQuantity,
    LDL.dblNet,
    I.intItemId,
    I.strItemNo,
    I.strDescription,
    IU.intItemUOMId,
    IUM.strUnitMeasure AS strQtyUOM,
    WU.intItemUOMId AS intWeightUOMId,
    WUM.strUnitMeasure AS strWeightUnitMeasure,
    LSC.intLoadStorageCostId,
    C.strCurrency,
    CT.strItemNo AS strCostType,
    ISNULL(CD.intCurrencyId,L.intCurrencyId) AS intSeqCurrency,
    ISNULL(CC.strCurrency,LC.strCurrency) AS strSeqCurrency,
    ISNULL(CC.ysnSubCurrency,LC.ysnSubCurrency) AS ysnSeqSubCurrency,
    L.intCurrencyId AS intLoadCurrency,
    LC.strCurrency AS strLoadCurrency
FROM tblLGLoad L
JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
JOIN tblCTContractDetail CD ON CD.intContractDetailId = LD.intSContractDetailId
JOIN tblCTContractHeader CH ON CH.intContractHeaderId = CD.intContractHeaderId
JOIN tblICLot LOT ON LOT.intLotId = LDL.intLotId
JOIN tblICItem I ON I.intItemId = LOT.intItemId
JOIN tblICItemUOM IU ON IU.intItemUOMId = LOT.intItemUOMId
JOIN tblICUnitMeasure IUM ON IU.intUnitMeasureId = IUM.intUnitMeasureId
JOIN tblICItemUOM WU ON WU.intItemUOMId = LOT.intWeightUOMId
JOIN tblICUnitMeasure WUM ON WU.intUnitMeasureId = WUM.intUnitMeasureId
LEFT JOIN tblLGLoadStorageCost LSC ON LSC.intLoadId = L.intLoadId
LEFT JOIN tblSMCurrency C ON C.intCurrencyID = LSC.intCurrency
LEFT JOIN tblSMCurrency CC ON CC.intCurrencyID = CD.intCurrencyId
LEFT JOIN tblSMCurrency LC ON LC.intCurrencyID = L.intCurrencyId
LEFT JOIN vyuCTCostType CT ON CT.intItemId = LSC.intCostType
```

### Key Data Retrieved

The view retrieves lots from the load that meet these criteria:

1. **Load Details:** Must have load detail records
2. **Load Detail Lots:** Must have lot assignments (`tblLGLoadDetailLot`)
3. **Contract Linkage:** Load detail must be linked to a sales contract (`intSContractDetailId`)
4. **Lot Information:** Physical lot data including:
   - Lot number
   - Quantity and weight
   - Item information
   - UOM details

---

## Data Mapping

### From View to Model

| View Field (vyuLGLoadStorageCostLots) | Model Field (LoadStorageCost) | Description |
|----------------------------------------|-------------------------------|-------------|
| `strContractNumber` | `strContractNumber` | Contract number |
| `intContractSeq` | `intContractSeq` | Contract sequence |
| `dtmUpdatedAvailabilityDate` | `dtmUpdatedAvailabilityDate` | Updated availability date |
| `intLoadId` | `intLoadId` | Load ID |
| `intItemId` | `intItemId` | Item ID |
| `intLotId` | `intLotId` | Lot ID |
| `intLoadDetailLotId` | `intLoadDetailLotId` | Load detail lot ID |
| `dblLotQuantity` | `dblLotQuantity` | Lot quantity |
| `dblNet` | `dblNet` | Net weight |
| `strLotNumber` | `strLotNumber` | Lot number |
| `strItemNo` | `strItemNo` | Item number |
| `strQtyUOM` | `strQtyUOM` | Quantity UOM |
| `intSeqCurrency` | `intPriceCurrencyId` | Price currency ID |
| `strSeqCurrency` | `strPriceCurrency` | Price currency code |
| `ysnSeqSubCurrency` | `ysnSubCurrency` | Sub-currency flag |
| `intLoadCurrency` | `intCurrency` | Load currency ID |
| `strLoadCurrency` | `strCurrency` | Load currency code |

---

## Key Behaviors

### 1. **Clears Existing Data**
- Before adding new records, all existing storage costs are removed from the grid
- This ensures a fresh fetch each time

### 2. **Creates New Records**
- All fetched lots are added as new records (`strRowState: 'Added'`)
- These will be saved when the load is saved

### 3. **Preserves Contract Context**
- Contract number and sequence are included
- Links to contract details for pricing/currency

### 4. **Includes Currency Information**
- Uses contract currency if available, otherwise load currency
- Handles sub-currency scenarios

### 5. **Lot-Level Granularity**
- Fetches at the lot level (not item level)
- Each lot becomes a separate storage cost line

---

## Prerequisites

For the Fetch button to work, the following must be true:

### Required:
1. ✅ **Load must be saved** - `strLoadNumber` must exist
2. ✅ **Currency must be selected** - `intCurrencyId` must be set at load header
3. ✅ **Load details must exist** - Must have load detail records
4. ✅ **Load detail lots must exist** - Lots must be assigned to load details
5. ✅ **Contract linkage** - Load details must be linked to sales contracts (`intSContractDetailId`)

### Optional:
- Existing storage costs (will be cleared)
- Storage cost configuration (can be added after fetch)

---

## Error Scenarios

### Error 1: Load Not Saved
**Condition:** `strLoadNumber` is null or empty  
**Message:** "Please save the changes and try to fetch lots."  
**Action:** User must save the load first

### Error 2: Currency Not Selected
**Condition:** `intCurrencyId` is null or 0  
**Message:** "Please select currency at the header level."  
**Action:** Currency field is marked invalid; user must select currency

### Error 3: No Data Retrieved
**Condition:** No lots found for the load  
**Result:** Grid is cleared but no new records added  
**Note:** This is not an error - simply no data to display

---

## Use Cases

### Typical Workflow:

1. **User creates a new load** with details and lots
2. **Saves the load** (gets load number)
3. **Selects currency** at header level
4. **Navigates to Storage Costs tab**
5. **Clicks Fetch button**
6. **System retrieves all lots** from load details
7. **Grid populates** with lot records ready for storage cost calculation
8. **User can then**:
   - Add storage cost rates
   - Calculate storage costs
   - Save storage costs

---

## Related Components

### Store
**File:** `LoadStorageCostLots.js`  
**Model:** `LoadStorageCost`  
**API:** `./logistics/api/shipmentload/getloadstoragecostlots`

### Model
**File:** `LoadStorageCost.js` (or similar)  
**Fields:** Contract info, lot info, quantity, currency, etc.

### View Model
**Collection:** `tblLGLoadStorageCosts()` - Contains the storage costs grid data

---

## Summary

The **Fetch** button:

1. ✅ **Validates** load is saved and currency is selected
2. ✅ **Retrieves** all lots from load details via API
3. ✅ **Clears** existing storage costs in the grid
4. ✅ **Creates** new storage cost records for each lot
5. ✅ **Populates** the grid with lot information ready for storage cost calculation

**Purpose:** Automatically populate the storage costs grid with all lots from the load, eliminating manual data entry for storage cost calculations.

---

## Code Locations

### Frontend:
- **View:** `ShipmentSchedule.js` (Line 8565-8570)
- **Controller:** `ShipmentScheduleViewController.js` (Line 15136-15203)
- **Store:** `LoadStorageCostLots.js`

### Backend:
- **Controller:** `ShipmentLoadController.cs` (Line 223-228)
- **Business Layer:** `ShipmentLoadBl.cs` (Line 1861-1871)
- **SQL View:** `vyuLGLoadStorageCostLots.sql`
- **Model:** `vyuLGLoadStorageCostLots.cs`

---

*This documentation describes the complete behavior of the Fetch button in the Storage Costs tab of the Load Shipment screen.*



