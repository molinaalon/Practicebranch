# Freight Field in Load Shipment Vessel Tab - Data Source Documentation

## Overview

The **Freight** field in the Load Shipment screen under the **Vessel** tab displays freight cost information automatically fetched from the Freight Rate Matrix. This field is read-only and displays formatted freight cost data based on shipping line, origin/destination ports, and scheduled date.

---

## UI Location

### Screen: Shipment Schedule / Load Shipment
- **Tab:** Vessel
- **Field ID:** `txtFreightInfo`
- **Field Label:** "Freight"
- **Field Type:** Text Field (Read-Only)
- **Location in View:** `ShipmentSchedule.js` - Line 3577-3582

### Visual Context:
```
┌─────────────────────────────────────────┐
│  Vessel Tab                             │
├─────────────────────────────────────────┤
│  Service Contract No.  [dropdown]      │
│  Owner                   [text]         │
│  Freight                 [USD 1,250.00 (pc)]  ← This field
│  Freight Payment:        [dropdown]      │
│  Forwarding Agent:       [dropdown]     │
└─────────────────────────────────────────┘
```

---

## Data Model

### Field Binding

**Model Field:** `strFreightInfo`  
**Model File:** `Load.js` (line 131 in shared model, line 127 in app model)

```javascript
{ 
    name: 'strFreightInfo', 
    type: 'string',
    allowNull: true,
    critical: true 
}
```

### View Model Binding

**File:** `ShipmentScheduleViewController.js` (line 451-454)

```javascript
txtFreightInfo: {
    value: '{current.strFreightInfo}',
    readOnly: true
}
```

---

## Data Source: Database Table

### Primary Source: `tblLGFreightRateMatrix`

**Table Schema:**
```sql
CREATE TABLE tblLGFreightRateMatrix (
    [intFreightRateMatrixId] INT IDENTITY PRIMARY KEY,
    [intEntityId] INT,                          -- Shipping Line Entity ID
    [intType] INT NOT NULL DEFAULT ((1)),       -- 1 = Service Contract
    [strServiceContractNo] NVARCHAR(100),
    [dtmDate] DATETIME,
    [dtmValidFrom] DATETIME,                    -- Validity start date
    [dtmValidTo] DATETIME,                      -- Validity end date
    [ysnDefault] BIT NULL,
    [strOriginPort] NVARCHAR(100),             -- Origin port
    [strDestinationCity] NVARCHAR(100),         -- Destination city/port
    [intLeadTime] INT NULL DEFAULT ((0)),
    [dblBasicCost] NUMERIC(18, 6),
    [intCurrencyId] INT,                        -- Currency for freight
    [intContainerTypeId] INT,
    [dblFuelCost] NUMERIC(18, 6),
    [dblAdditionalCost] NUMERIC(18, 6),
    [dblTerminalHandlingCharges] NUMERIC(18, 6),
    [dblDestinationDeliveryCharges] NUMERIC(18, 6),
    [dblTotalCostPerContainer] NUMERIC(18, 6),  -- Total cost used in freight info
    [intFreightRateMatrixRefId] INT NULL,
    [intConcurrencyId] INT NOT NULL DEFAULT 0,
    [ysnOffer] BIT NULL,
    [intCommodityId] INT
)
```

### Key Columns Used:
- `intEntityId` - Links to shipping line
- `dblTotalCostPerContainer` - The freight cost amount
- `intCurrencyId` - Currency for the cost
- `strOriginPort` - Origin port matching
- `strDestinationCity` - Destination matching
- `dtmValidFrom / dtmValidTo` - Date range validation
- `intType = 1` - Service Contract type

---

## API Endpoint

### Request Details

**Endpoint:** `GET /Logistics/api/ShipmentLoad/GetShippingLineFreightInfo`

**Controller:** `ShipmentLoadController.cs` (line 783)

```csharp
[HttpGet]
public async Task<HttpResponseMessage> GetShippingLineFreightInfo(
    int intShippingLineEntityId, 
    DateTime dtmScheduledDate, 
    string strOrigin, 
    string strDestination)
{
    var data = await _bl.GetShippingLineFreightInfo(
        intShippingLineEntityId, 
        dtmScheduledDate, 
        strOrigin, 
        strDestination);
    
    return Request.CreateResponse(HttpStatusCode.OK, new
    {
        data,
        success = true
    });
}
```

**Business Logic:** `ShipmentLoadBl.cs` (line 3413-3434)

---

## SQL Query Logic

### Complete Query Implementation

**File:** `ShipmentLoadBl.cs` - `GetShippingLineFreightInfo` method

```sql
SELECT TOP 1 
    strFreightInfo = C.strCurrency + ' ' + 
                     CAST(CAST(F.dblTotalCostPerContainer AS NUMERIC(18, 2)) AS NVARCHAR(100)) + 
                     ' (pc)',
    C.strCurrency, 
    F.dblTotalCostPerContainer 
FROM tblLGFreightRateMatrix F 
LEFT JOIN tblSMCurrency C ON C.intCurrencyID = F.intCurrencyId 
WHERE F.intType = 1                                    -- Service Contract type only
  AND F.intEntityId = @intEntityId                    -- Shipping Line match
  AND F.strOriginPort = @strOrigin                     -- Origin port match
  AND F.strDestinationCity = @strDestination          -- Destination match
  AND @dtmScheduledDate BETWEEN F.dtmValidFrom AND F.dtmValidTo  -- Date validity
ORDER BY intFreightRateMatrixId DESC                   -- Most recent first
```

### Query Parameters

| Parameter | Source | Description |
|-----------|--------|-------------|
| `@intEntityId` | `intShippingLineEntityId` | Selected shipping line entity ID |
| `@dtmScheduledDate` | `dtmScheduledDate` | Load scheduled date |
| `@strOrigin` | `strOriginPort` | Origin port from load record |
| `@strDestination` | `strDestinationPort` | Destination port from load record |

### Query Logic Breakdown

1. **Service Contract Filter:** `intType = 1`
   - Only retrieves Service Contract rate types (not General or Carrier Service)

2. **Entity Matching:** `F.intEntityId = @intEntityId`
   - Matches the selected shipping line

3. **Route Matching:** 
   - Origin: `F.strOriginPort = @strOrigin`
   - Destination: `F.strDestinationCity = @strDestination`
   - Exact string matching for route

4. **Date Validity:** `@dtmScheduledDate BETWEEN F.dtmValidFrom AND F.dtmValidTo`
   - Ensures the rate is valid for the scheduled date

5. **Sorting:** `ORDER BY intFreightRateMatrixId DESC`
   - Returns the most recently entered rate if multiple matches exist

6. **Result Formatting:**
   ```
   strFreightInfo = [Currency Code] [Amount] (pc)
   Example: "USD 1,250.00 (pc)"
   ```

---

## Data Flow

### Complete Flow Diagram

```
1. User selects Shipping Line in Vessel tab
   ↓
2. onShippingLineSelect() triggered
   │  Location: ShipmentScheduleViewController.js:7411
   ↓
3. AJAX Request to API
   │  Endpoint: shipmentload/getshippinglinefreightinfo
   │  Parameters:
   │    - intShippingLineEntityId (from current load)
   │    - dtmScheduledDate (from current load)
   │    - strOrigin (from strOriginPort field)
   │    - strDestination (from strDestinationPort field)
   ↓
4. Controller receives request
   │  Location: ShipmentLoadController.cs:783
   ↓
5. Business Logic executed
   │  Location: ShipmentLoadBl.cs:3413
   │  Method: GetShippingLineFreightInfo()
   ↓
6. SQL Query executed
   │  Table: tblLGFreightRateMatrix
   │  Join: tblSMCurrency (for currency code)
   │  Conditions: Entity, Route, Date validity, Type = 1
   ↓
7. Result formatted
   │  Format: "USD 1,250.00 (pc)"
   │  Components:
   │    - Currency code (from tblSMCurrency.strCurrency)
   │    - Total cost per container (from dblTotalCostPerContainer)
   │    - Unit indicator "(pc)" = per container
   ↓
8. Response returned to frontend
   │  Structure: { data: { strFreightInfo: "...", ... }, success: true }
   ↓
9. View Model updated
   │  current.set('strFreightInfo', data.data.strFreightInfo)
   ↓
10. UI displays freight info
    │   txtFreightInfo field populated (read-only)
```

---

## JavaScript Implementation

### Frontend Call

**File:** `ShipmentScheduleViewController.js` (line 7493-7511)

```javascript
onShippingLineSelect: function(combo, records) {
    // ... other logic ...
    
    var params2 = {
        intShippingLineEntityId: current.data.intShippingLineEntityId,
        dtmScheduledDate: current.get('dtmScheduledDate'),
        strOrigin: current.get('strOriginPort'),
        strDestination: current.get('strDestinationPort')
    };
    
    i21.ModuleMgr.Logistics.makeAjaxRequest(
        'shipmentload/getshippinglinefreightinfo',
        params2,
        function(data) {
            if (data && data.success) {
                if(data.data) {
                    current.set('strFreightInfo', data.data.strFreightInfo);
                }
                else {
                    current.set('strFreightInfo', null);
                }
            } else {
                i21.functions.showErrorDialog(data.message.statusText);
            }
        },
        'Getting freight info...'
    );
}
```

### Trigger Events

The freight info is fetched when:

1. **Shipping Line is selected** (`onShippingLineSelect`)
   - Triggered when user selects a shipping line from dropdown
   - Happens in Vessel tab

2. **Additional triggers** (potential - needs verification):
   - When origin port changes
   - When destination port changes
   - When scheduled date changes

---

## Data Format

### Display Format

**Pattern:** `[Currency] [Amount] (pc)`

**Examples:**
- `"USD 1,250.00 (pc)"`
- `"EUR 1,100.50 (pc)"`
- `"GBP 950.25 (pc)"`

**Components:**
1. **Currency Code:** From `tblSMCurrency.strCurrency`
2. **Amount:** `dblTotalCostPerContainer` formatted to 2 decimal places
3. **Unit:** `" (pc)"` - indicates "per container"

### Return Object Structure

**C# Model:** `ShippingLineFreightInfo` (defined in `tblLGLoad.cs` line 1107-1112)

```csharp
public class ShippingLineFreightInfo
{
    public string strFreightInfo { get; set; }
    public string strCurrency { get; set; }
    public decimal? dblTotalCostPerContainer { get; set; }
}
```

**JSON Response:**
```json
{
    "data": {
        "strFreightInfo": "USD 1,250.00 (pc)",
        "strCurrency": "USD",
        "dblTotalCostPerContainer": 1250.00
    },
    "success": true
}
```

---

## Business Rules

### Matching Criteria

For freight info to be retrieved, ALL conditions must match:

1. ✅ **Rate Type:** Must be Service Contract (`intType = 1`)
2. ✅ **Shipping Line:** Must match selected entity ID
3. ✅ **Origin Port:** Must exactly match origin port string
4. ✅ **Destination:** Must exactly match destination string
5. ✅ **Date Validity:** Scheduled date must be within valid range

### Selection Priority

When multiple rates match:
- **Most Recent First:** `ORDER BY intFreightRateMatrixId DESC`
- **TOP 1:** Only the first (most recent) match is returned

### No Match Scenario

If no matching rate found:
- `data.data` will be `null`
- `strFreightInfo` field is set to `null`
- Field appears empty in UI

---

## Related Components

### Currency Lookup

**Table:** `tblSMCurrency`

**Join:** `LEFT JOIN tblSMCurrency C ON C.intCurrencyID = F.intCurrencyId`

Used to retrieve currency code for formatting.

### Storage

**Field in Load Table:** `strFreightInfo`

**Table:** `tblLGLoad`  
**Column:** `strFreightInfo` NVARCHAR(200)

**Note:** The freight info displayed is calculated/retrieved in real-time but may also be stored in the load record for reference.

---

## Error Handling

### Frontend Error Handling

**File:** `ShipmentScheduleViewController.js` (line 7508-7510)

```javascript
if (data && data.success) {
    // Success - update field
} else {
    i21.functions.showErrorDialog(data.message.statusText);
}
```

### Loading Indicator

Shows "Getting freight info..." message during API call.

### Null Handling

```javascript
if(data.data) {
    current.set('strFreightInfo', data.data.strFreightInfo);
}
else {
    current.set('strFreightInfo', null);  // Clear field if no data
}
```

---

## Configuration Requirements

### Data Setup Requirements

For freight info to display, the following must be configured:

1. **Freight Rate Matrix Entry:**
   - Create record in `tblLGFreightRateMatrix`
   - Set `intType = 1` (Service Contract)
   - Set `intEntityId` to shipping line entity
   - Set `strOriginPort` to origin port
   - Set `strDestinationCity` to destination
   - Set `dtmValidFrom` and `dtmValidTo` date range
   - Enter `dblTotalCostPerContainer` amount
   - Set `intCurrencyId` for currency

2. **Currency Configuration:**
   - Currency must exist in `tblSMCurrency`
   - Currency code should be set

3. **Load Record:**
   - Must have `intShippingLineEntityId` set
   - Must have `strOriginPort` set
   - Must have `strDestinationPort` set
   - Must have `dtmScheduledDate` set

---

## Example Scenarios

### Scenario 1: Successful Retrieval

**Input:**
- Shipping Line: Maersk (Entity ID: 123)
- Scheduled Date: 2025-09-20
- Origin Port: "New York"
- Destination: "Rotterdam"

**Database Record:**
```sql
SELECT * FROM tblLGFreightRateMatrix WHERE intFreightRateMatrixId = 456
-- Result:
-- intEntityId = 123
-- intType = 1
-- strOriginPort = 'New York'
-- strDestinationCity = 'Rotterdam'
-- dtmValidFrom = '2025-09-01'
-- dtmValidTo = '2025-12-31'
-- dblTotalCostPerContainer = 1250.00
-- intCurrencyId = 1 (USD)
```

**Output:**
```
strFreightInfo: "USD 1,250.00 (pc)"
```

### Scenario 2: No Match Found

**Input:**
- Shipping Line: Maersk (Entity ID: 123)
- Origin Port: "Los Angeles"  ← Not in database
- Destination: "Tokyo"

**Database:** No matching record exists

**Output:**
```
strFreightInfo: null (field empty)
```

### Scenario 3: Date Outside Validity

**Input:**
- Scheduled Date: 2025-08-15  ← Outside valid range

**Database Record:**
```sql
dtmValidFrom = '2025-09-01'
dtmValidTo = '2025-12-31'
```

**Result:** No match (date condition fails)

---

## Troubleshooting

### Freight Field Not Populating

**Checklist:**

1. ✅ Shipping Line selected?
   - Verify `intShippingLineEntityId` is set in load

2. ✅ Origin and Destination set?
   - Check `strOriginPort` and `strDestinationPort` fields
   - Must match exactly (case-sensitive in some database configurations)

3. ✅ Freight Rate Matrix configured?
   - Verify record exists in `tblLGFreightRateMatrix`
   - Check `intType = 1`
   - Verify entity ID matches

4. ✅ Date within validity?
   - Check `dtmScheduledDate` is between `dtmValidFrom` and `dtmValidTo`

5. ✅ Currency configured?
   - Verify `intCurrencyId` links to valid currency
   - Check `tblSMCurrency` has corresponding record

### Debug Queries

**Test Query:**
```sql
SELECT TOP 1 
    F.intFreightRateMatrixId,
    F.intEntityId,
    F.strOriginPort,
    F.strDestinationCity,
    F.dtmValidFrom,
    F.dtmValidTo,
    F.dblTotalCostPerContainer,
    C.strCurrency
FROM tblLGFreightRateMatrix F 
LEFT JOIN tblSMCurrency C ON C.intCurrencyID = F.intCurrencyId 
WHERE F.intType = 1
  AND F.intEntityId = @YourShippingLineId
  AND F.strOriginPort = @YourOriginPort
  AND F.strDestinationCity = @YourDestination
  AND @YourScheduledDate BETWEEN F.dtmValidFrom AND F.dtmValidTo
ORDER BY intFreightRateMatrixId DESC
```

---

## Summary

### Key Points

1. **Data Source:** `tblLGFreightRateMatrix` table
2. **API Endpoint:** `GET /Logistics/api/ShipmentLoad/GetShippingLineFreightInfo`
3. **Method:** `GetShippingLineFreightInfo()` in `ShipmentLoadBl.cs`
4. **Trigger:** When shipping line is selected in Vessel tab
5. **Format:** "Currency Amount (pc)" - e.g., "USD 1,250.00 (pc)"
6. **Read-Only:** Field is automatically populated, not user-editable
7. **Matching Logic:** Entity + Origin + Destination + Date validity + Type = 1

### Field Purpose

The freight field provides users with immediate visibility of the freight cost per container based on:
- Selected shipping line
- Route (origin/destination)
- Scheduled shipment date

This enables quick cost estimation during load scheduling without needing to navigate to separate freight rate screens.

---

## Related Documentation

- **Service Contract Number:** See `Service_Contract_No_LS_Requirements.md`
- **Freight Rate Matrix:** See freight rate matrix setup documentation
- **Shipping Line Setup:** See entity/shipping line configuration




