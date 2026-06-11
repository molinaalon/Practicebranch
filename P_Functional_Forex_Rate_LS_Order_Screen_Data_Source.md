# P. Functional Forex Rate in LS Order Screen - Data Source

## Summary

The **P. Functional Forex Rate** (Purchase Functional Forex Rate) in the Load Shipment (LS) Order screen is calculated using the function `fnLGGetForexRateFromContract` when a purchase contract is selected. This rate converts the contract currency to the functional currency based on the contract's transaction forex rate settings.

---

## Data Source

### **Primary Function: `fnLGGetForexRateFromContract`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Functions\fnLGGetForexRateFromContract.sql`

**Purpose:** Fetches the FX rate for converting Contract Currency to Functional Currency based on the Contract's Transaction Forex Rate setting.

**Parameters:**
```sql
@intContractDetailId    INT      -- Contract Detail ID
@dtmLoadScheduledDate    DATE     -- Load Scheduled Date (optional, for date-based rate lookup)
```

**Returns:** `NUMERIC(18,6)` - The functional forex rate

---

## How It Works

### **Calculation Logic:**

The function determines the functional forex rate using the following priority:

1. **Historical Rate (if applicable):**
   - If `CD.dblHistoricalRate IS NOT NULL` AND `intTransactionForexId = 1`
   - Uses the historical rate from the contract detail

2. **Contract Sequence FX Tab (if enabled):**
   - If `AD.ysnValidFX = 1` (Contract Seq FX tab is set)
   - Uses invoice currency (`intContractInvCurrencyId`) for conversion
   - Calculates based on:
     - **Functional to Foreign Currency:** `1 / TransactionForexRate`
     - **Foreign to Foreign Currency:** Uses FX rate from currency exchange rate table
     - **Foreign Currency to Functional:** Returns 1 if invoice currency = functional currency

3. **Default Calculation:**
   - If contract currency ≠ functional currency
   - Looks up rate from `tblSMCurrencyExchangeRate` and `tblSMCurrencyExchangeRateDetail`
   - Uses the most recent rate valid on or before the load scheduled date
   - Returns 1 if contract currency = functional currency

### **Key Components:**

1. **Contract Currency:**
   - Determined by:
     - If `ysnEnableOutrightPricing = 1` AND pricing type is Outright: Uses `intCashCurrencyId`
     - Otherwise: Uses `intCurrencyId` from contract detail

2. **Invoice Currency:**
   - From `CD.intInvoiceCurrencyId` (used when Contract Seq FX tab is enabled)

3. **Functional Currency:**
   - Retrieved via `dbo.fnSMGetDefaultCurrency('FUNCTIONAL')`

4. **Transaction Forex Rate:**
   - Retrieved via `dbo.fnCTGetTransactionForexRate(@intContractDetailId, @dtmLoadScheduledDate)`
   - Date-based on Load Scheduled Date

---

## Database Tables Involved

| Table | Purpose |
|-------|---------|
| `tblCTContractHeader` | Contract header information, including `intTransactionForexId` |
| `tblCTContractDetail` | Contract detail with currency, historical rate, invoice currency |
| `tblSMCurrency` | Currency master data |
| `tblSMCurrencyExchangeRate` | Currency exchange rate definitions |
| `tblSMCurrencyExchangeRateDetail` | Currency exchange rate details with dates |
| `tblCTCompanyPreference` | Company preferences (e.g., `ysnEnableOutrightPricing`) |
| `vyuLGAdditionalColumnForContractDetailView` | Additional contract detail columns (e.g., `ysnValidFX`) |

---

## Frontend Flow

### **When Contract is Selected:**

1. **User selects a purchase contract** from the Order screen
2. **Frontend retrieves contract data** from `vyuLGLoadOpenContracts` view
3. **Functional forex rate is calculated:**
   - Initially, the view returns `NULL` for `dblFunctionalFxRate`
   - When contract is selected, the system calculates it using `fnLGGetForexRateFromContract`
   - The calculated rate is stored in `dblPFunctionalFxRate` field

### **Code Location:**

**Frontend:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\ShipmentScheduleViewController.js`

**Line 4713:**
```javascript
record.set('dblPFunctionalFxRate', records[0].get('dblFunctionalFxRate'));
```

**Line 5090 (for Sales Contract):**
```javascript
record.set('dblSFunctionalFxRate', records[0].get('dblFunctionalFxRate'));
```

---

## Storage

### **Database Field:**

**Table:** `tblLGLoadDetail`

**Fields:**
- `dblPFunctionalFxRate` - Purchase Functional Forex Rate
- `dblSFunctionalFxRate` - Sales Functional Forex Rate

**Data Type:** `NUMERIC(18,6)`, nullable

---

## Usage in Other Views

### **Load Schedule For Invoice View:**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGLoadScheduleForInvoice.sql`

**Line 119:**
```sql
dblCurrencyExchangeRate = ISNULL(LD.dblSFunctionalFxRate, 
    dbo.fnLGGetForexRateFromContract(CD.intContractDetailId, L.dtmScheduledDate))
```

**Logic:**
- If functional forex rate is already stored in load detail, use it
- Otherwise, calculate it using `fnLGGetForexRateFromContract` function

---

## Calculation Examples

### **Example 1: Historical Rate**

**Scenario:**
- Contract has historical rate: 1.25
- Transaction Forex ID = 1 (Historical)

**Result:** `dblFunctionalFxRate = 1.25`

---

### **Example 2: Contract Seq FX Tab Enabled**

**Scenario:**
- Contract currency: USD
- Invoice currency: EUR
- Functional currency: USD
- Transaction Forex Rate: 0.85 (EUR to USD)

**Calculation:**
- Since invoice currency (EUR) ≠ functional currency (USD)
- And contract currency (USD) = functional currency (USD)
- Result: `1 / 0.85 = 1.1765`

---

### **Example 3: Standard Currency Exchange Rate**

**Scenario:**
- Contract currency: EUR
- Functional currency: USD
- Exchange rate from table: 1.10 (EUR to USD)
- Load scheduled date: 2024-01-15

**Calculation:**
- Looks up most recent rate valid on or before 2024-01-15
- Result: `dblFunctionalFxRate = 1.10`

---

## Key Business Rules

1. **Date-Based Rate Lookup:**
   - Uses Load Scheduled Date (`dtmScheduledDate`) for rate lookup
   - Finds the most recent rate valid on or before that date

2. **Historical Rate Priority:**
   - If historical rate exists and Transaction Forex ID = 1, uses historical rate
   - Overrides all other calculations

3. **Contract Seq FX Tab:**
   - When enabled (`ysnValidFX = 1`), uses invoice currency instead of contract currency
   - Provides more accurate conversion for multi-currency contracts

4. **Outright Pricing:**
   - When outright pricing is enabled, uses cash currency instead of contract currency
   - Applies to specific pricing type combinations

5. **Same Currency:**
   - If contract currency = functional currency, returns 1
   - No conversion needed

---

## API Endpoints

### **Get Open Contracts:**

**Endpoint:** `GET /Logistics/api/ShipmentLoad/GetLoadOpenContracts`

**Controller:** `ShipmentLoadController.cs`

**Business Layer:** `ShipmentLoadBl.cs` → `GetLoadOpenContracts()`

**View Used:** `vyuLGLoadOpenContracts`

**Note:** The view returns `dblFunctionalFxRate = NULL`, but the rate is calculated when the contract is selected in the frontend.

---

## Related Functions

1. **`fnCTGetTransactionForexRate`**
   - Gets transaction forex rate for a contract
   - Used by `fnLGGetForexRateFromContract`

2. **`fnSMGetDefaultCurrency`**
   - Gets default functional currency
   - Used to determine functional currency ID

3. **`fnCTGetAdditionalColumnForDetailView`**
   - Gets additional contract detail columns
   - Provides `ysnValidFX` flag

---

## Summary

### **Key Points:**

1. **Source:** Calculated using `fnLGGetForexRateFromContract` function
2. **Trigger:** When a purchase contract is selected in the LS Order screen
3. **Purpose:** Converts contract currency to functional currency
4. **Storage:** Stored in `tblLGLoadDetail.dblPFunctionalFxRate`
5. **Calculation Priority:**
   - Historical rate (if applicable)
   - Contract Seq FX tab (if enabled)
   - Standard currency exchange rate lookup
6. **Date-Based:** Uses Load Scheduled Date for rate lookup

### **Data Flow:**

```
Contract Selection
    ↓
fnLGGetForexRateFromContract()
    ↓
Check Historical Rate
    ↓
Check Contract Seq FX Tab
    ↓
Lookup Currency Exchange Rate
    ↓
Store in dblPFunctionalFxRate
```

---

*This document explains where the P. Functional Forex Rate comes from in the LS Order screen and how it's calculated.*


