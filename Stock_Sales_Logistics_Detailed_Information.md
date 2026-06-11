# Stock Sales in Logistics Module - Detailed Information

## Overview

**Stock Sales** is a Logistics module feature that manages the sale of physical inventory stock (lots) to customers. It creates a bridge between inventory lots, sales contracts, allocations, and pick lots, enabling the tracking and management of stock sales transactions.

---

## Purpose and Business Context

Stock Sales allows businesses to:
1. **Track inventory sales** at the lot level
2. **Link sales to contracts** for customer orders
3. **Manage allocations** of inventory to sales contracts
4. **Coordinate pick lot operations** for fulfillment
5. **Maintain traceability** from inventory to sales

---

## Database Structure

### Primary Table: `tblLGStockSalesHeader`

**Table Schema:**
```sql
CREATE TABLE [dbo].[tblLGStockSalesHeader]
(
    [intStockSalesHeaderId] INT NOT NULL IDENTITY(1, 1), 
    [intConcurrencyId] INT NOT NULL, 
    [strStockSalesNumber] NVARCHAR(100) NOT NULL,  -- Unique Stock Sales Number
    [dtmTransDate] DATETIME NOT NULL,              -- Transaction Date
    [intCustomerEntityId] INT NOT NULL,            -- Customer Entity
    [intCompanyLocationId] INT NOT NULL,           -- Company Location
    [intCommodityId] INT NOT NULL,                 -- Commodity
    [intSubLocationId] INT NULL,                   -- Sub-Location (optional)
    [intWeightUnitMeasureId] INT NOT NULL,         -- Weight UOM
    [dtmCreatedDate] DATETIME NOT NULL,            -- Created Date
    [intUserSecurityId] INT NOT NULL,              -- Created By User
    [intContractHeaderId] INT NULL,                -- Sales Contract (optional)
    [intAllocationHeaderId] INT NULL,              -- Allocation Header (optional)
    [intPickLotHeaderId] INT NULL,                 -- Pick Lot Header (optional)
    [intContractCountryId] INT NULL,               -- Contract Country
    [intContractCityId] INT NULL,                  -- Contract City
    [dblHedgePrice] NUMERIC(18,6),                -- Hedge Price
    [intCompanyId] INT NULL,
    [intBookId] INT NULL,                          -- Book
    [intSubBookId] INT NULL                        -- Sub-Book
)
```

### Child Table: `tblLGStockSalesLotDetail`

**Table Schema:**
```sql
CREATE TABLE [dbo].[tblLGStockSalesLotDetail]
(
    [intStockSalesLotDetailId] INT NOT NULL IDENTITY(1, 1),
    [intStockSalesHeaderId] INT NOT NULL,         -- Parent Header
    [intPickLotDetailId] INT NOT NULL             -- Links to Pick Lot Detail
)
```

**Key Relationships:**
- Links to `tblLGPickLotDetail` to get lot information
- One header can have multiple lot details
- Each lot detail represents a specific lot being sold

---

## Key Fields and Their Meanings

### Header Level Fields

| Field | Type | Description | Required |
|-------|------|-------------|----------|
| `strStockSalesNumber` | NVARCHAR(100) | Unique stock sales transaction number | Yes |
| `dtmTransDate` | DATETIME | Transaction date for the stock sale | Yes |
| `intCustomerEntityId` | INT | Customer entity ID (buyer) | Yes |
| `intCompanyLocationId` | INT | Company location where stock is located | Yes |
| `intCommodityId` | INT | Commodity being sold | Yes |
| `intSubLocationId` | INT | Sub-location within company location | Optional |
| `intWeightUnitMeasureId` | INT | Unit of measure for weight | Yes |
| `intContractHeaderId` | INT | Sales contract header (if linked to contract) | Optional |
| `intAllocationHeaderId` | INT | Allocation header (if created from allocation) | Optional |
| `intPickLotHeaderId` | INT | Pick lot header (if created from pick lots) | Optional |
| `intBookId` | INT | Book for accounting/risk management | Optional |
| `intSubBookId` | INT | Sub-book for accounting/risk management | Optional |
| `dblHedgePrice` | NUMERIC(18,6) | Hedge price for risk management | Optional |

### Lot Detail Level

Each lot detail links to a pick lot detail, which provides:
- **Lot Information:** Lot number, quantity, weight
- **Item Information:** Item ID, description, UOM
- **Contract Information:** Sales contract details
- **Pricing Information:** Price, currency, UOM
- **Physical Attributes:** Gross, tare, net weight
- **Quality Attributes:** Grade, origin, product type, region, season, class

---

## Data Sources and Views

### Primary View: `vyuLGStockSales`

**Purpose:** Aggregates stock sales header and lot detail information with related contract, allocation, and pick lot data.

**Key Data Retrieved:**
- Stock sales header information
- Customer name
- Company location and sub-location
- Commodity information
- Contract details (number, salesperson, pricing type)
- Allocation number (if applicable)
- Pick lot number (if applicable)
- Position information
- Pricing and futures market information
- Shipping status (`ysnShipped`)

**SQL Structure:**
```sql
SELECT 
    SH.intStockSalesHeaderId,
    SH.strStockSalesNumber,
    SLD.intStockSalesLotDetailId,
    SL.strLocationName,
    E.strName AS strCustomerName,
    C.strDescription AS strCommodity,
    CH.strContractNumber,
    AH.strAllocationNumber,
    PLH.strPickLotNumber,
    SP.strName AS strSalesPerson,
    PO.strPosition,
    PT.strPricingType,
    FM.strFutMarketName,
    MO.strFutureMonth,
    ysnShipped = CASE WHEN EXISTS (SELECT 1 FROM tblLGLoadDetail 
        WHERE intSContractDetailId = CD.intContractDetailId) 
        THEN 1 ELSE 0 END
FROM tblLGStockSalesHeader SH
JOIN tblLGStockSalesLotDetail SLD ON SLD.intStockSalesHeaderId = SH.intStockSalesHeaderId
JOIN tblEMEntity E ON E.intEntityId = SH.intCustomerEntityId
JOIN tblCTContractHeader CH ON CH.intContractHeaderId = SH.intContractHeaderId
-- Additional joins...
```

---

## Business Workflow

### Typical Stock Sales Process

```
1. Create Stock Sales Header
   ↓
   - Enter customer
   - Select location and commodity
   - Set transaction date
   ↓
2. Link to Contract (Optional)
   ↓
   - Can link to existing sales contract
   - Or create new contract from stock sales
   ↓
3. Add Lot Details
   ↓
   - Select lots from pick lots
   - Each lot detail links to pick lot detail
   - System retrieves lot information automatically
   ↓
4. Save Stock Sales
   ↓
   - Creates/updates sales contract
   - Creates/updates allocation header
   - Links to pick lot header
   - Updates inventory positions
```

### Integration Points

#### 1. **Sales Contracts (`tblCTContractHeader`)**
- Stock Sales can create new sales contracts
- Or link to existing sales contracts
- Contract contains pricing, terms, and customer information

#### 2. **Allocations (`tblLGAllocationHeader`)**
- Stock Sales can create allocation headers
- Allocations track which inventory is assigned to which contracts
- Enables fulfillment planning

#### 3. **Pick Lots (`tblLGPickLotHeader`)**
- Stock Sales links to pick lot operations
- Pick lots identify specific lots to be picked/shipped
- Provides lot-level traceability

#### 4. **Load Shipments (`tblLGLoad`)**
- Stock Sales lots can be shipped via load schedules
- System tracks if lots have been shipped (`ysnShipped`)
- Links sales contracts to physical shipments

---

## UI Components

### Main Screen: Stock Sales

**File:** `StockSales.js`

**Features:**
- Header form with customer, location, commodity selection
- Tabbed interface for different data entry areas
- Lot details grid showing lots being sold
- Integration with contracts, allocations, and pick lots

**Key Controls:**
- **New Button:** Creates new stock sales record
- **Save Button:** Saves stock sales header and details
- **Search Button:** Opens search dialog
- **Delete Button:** Deletes stock sales record

### View Model: `StockSalesViewModel.js`

**Data Bindings:**
- Customer entity selection
- Location and sub-location selection
- Commodity selection
- Contract information (if linked)
- Lot details collection

---

## API Endpoints

### Controller: `StockSalesController.cs`

**Base Path:** `/Logistics/api/StockSales`

#### **Search Stock Sales**
```
GET /Logistics/api/StockSales/Search
```
**Purpose:** Search for stock sales records  
**Returns:** `SearchResult<vyuLGStockSaleSearch>`

#### **Get Stock Sales**
```
GET /Logistics/api/StockSales/Get
```
**Purpose:** Get stock sales header with details  
**Returns:** `GetResult<tblLGStockSalesHeader>`

#### **Save Stock Sales**
```
POST /Logistics/api/StockSales/Save
```
**Purpose:** Create or update stock sales  
**Returns:** `SaveResult`

---

## Business Logic

### Creating Stock Sales

**File:** `StockSalesBl.cs` - `AddStockSalesHeader` method

**Process:**

1. **Sales Contract Creation:**
   ```csharp
   // Generates contract number if not provided
   strContractNumber = GetStartingNumber("SaleContract", intCompanyLocationId);
   
   // Creates sales contract header via XML
   strXML = await GetSalesContractHeaderXML(stockSalesHeader);
   ExecuteSqlCommand("uspCTInsertINTOTableFromXML ...", ...);
   ```

2. **Allocation Header Creation:**
   ```csharp
   // Generates allocation number
   strAllocationNumber = GetStartingNumber("Allocations", intCompanyLocationId);
   
   // Creates allocation header
   strXML = GetAllocationHeaderXML(stockSalesHeader, strAllocationNumber);
   ExecuteSqlCommand("uspCTInsertINTOTableFromXML ...", ...);
   ```

3. **Pick Lot Header Creation:**
   ```csharp
   // Generates pick lot number
   strPickLotNumber = GetStartingNumber("PickLot", intCompanyLocationId);
   
   // Creates pick lot header
   strXML = GetPickLotHeaderXML(stockSalesHeader, strPickLotNumber);
   ExecuteSqlCommand("uspCTInsertINTOTableFromXML ...", ...);
   ```

4. **Stock Sales Header Creation:**
   - Links to created contract, allocation, and pick lot
   - Saves header and lot details
   - Updates inventory positions

### Lot Detail Information

**Lot details retrieve information from `tblLGPickLotDetail`:**

- **Lot Number:** Physical lot identifier
- **Quantity:** Lot quantity in contract UOM
- **Weight:** Gross, tare, and net weights
- **Item:** Item description and UOM
- **Contract:** Purchase and sales contract numbers
- **Pricing:** Price, currency, UOM
- **Attributes:** Grade, origin, product type, region, season, class

---

## Integration with Other Modules

### 1. Contracts Module (CT)
- **Sales Contracts:** Stock Sales creates or links to sales contracts
- **Contract Details:** Lot details reference contract detail information
- **Pricing:** Uses contract pricing information

### 2. Inventory Module (IC)
- **Lots:** References physical inventory lots
- **Items:** Links to item master data
- **UOM:** Uses inventory unit of measure definitions

### 3. Allocations Module (LG)
- **Allocation Headers:** Stock Sales can create allocation headers
- **Allocation Details:** Links lots to allocations for fulfillment

### 4. Pick Lots Module (LG)
- **Pick Lot Headers:** Stock Sales creates pick lot headers
- **Pick Lot Details:** Lot details link to pick lot details
- **Fulfillment:** Enables warehouse picking operations

### 5. Load Shipments Module (LG)
- **Shipment Tracking:** System tracks if stock sales lots have been shipped
- **Contract Linkage:** Load details link to sales contract details
- **Fulfillment:** Connects sales to physical shipments

---

## Key Relationships

### Entity Relationship Diagram

```
tblLGStockSalesHeader
    ├── tblEMEntity (Customer)
    ├── tblSMCompanyLocation (Location)
    ├── tblICCommodity (Commodity)
    ├── tblCTContractHeader (Sales Contract) [Optional]
    ├── tblLGAllocationHeader (Allocation) [Optional]
    └── tblLGPickLotHeader (Pick Lot) [Optional]
        │
        └── tblLGStockSalesLotDetail
            └── tblLGPickLotDetail
                ├── tblICLot (Physical Lot)
                ├── tblICItem (Item)
                └── tblCTContractDetail (Contract Detail)
```

---

## Use Cases

### Use Case 1: Direct Stock Sale

**Scenario:** Customer wants to buy specific lots from inventory

1. User creates Stock Sales header
2. Selects customer and location
3. Selects commodity
4. Adds lot details (selects specific lots)
5. System creates sales contract automatically
6. System creates allocation header
7. System creates pick lot header
8. Stock Sales saved and ready for fulfillment

### Use Case 2: Contract-Based Stock Sale

**Scenario:** Stock sale is linked to existing sales contract

1. User creates Stock Sales header
2. Links to existing sales contract
3. Adds lot details (lots allocated to contract)
4. System updates allocation if needed
5. Stock Sales saved and linked to contract

### Use Case 3: Allocation-Based Stock Sale

**Scenario:** Stock sale created from allocation

1. User creates Stock Sales from allocation
2. Allocation header is linked
3. Lots from allocation are automatically added
4. Sales contract may be created or linked
5. Stock Sales ready for pick lot operations

---

## Data Flow

### Creating Stock Sales

```
User Input
    ↓
Stock Sales Header Form
    ↓
Validation (Customer, Location, Commodity)
    ↓
Generate Numbers (if needed):
    - Contract Number
    - Allocation Number
    - Pick Lot Number
    ↓
Create Sales Contract (if new)
    ↓
Create Allocation Header (if new)
    ↓
Create Pick Lot Header (if new)
    ↓
Save Stock Sales Header
    ↓
Save Lot Details
    ↓
Update Inventory Positions
    ↓
Transaction Complete
```

### Retrieving Stock Sales

```
API Request
    ↓
Business Layer (StockSalesBl)
    ↓
Query Database (vyuLGStockSales view)
    ↓
Join Related Tables:
    - Contracts
    - Allocations
    - Pick Lots
    - Lots
    - Items
    ↓
Return Aggregated Data
    ↓
Frontend Display
```

---

## Field Mappings and Calculations

### Lot Detail Calculations

**From Pick Lot Detail:**
- Lot quantity (`dblLotPickedQty`)
- Gross weight (`dblGrossWt`)
- Tare weight (`dblTareWt`)
- Net weight (`dblNetWt`)
- Item description
- UOM information

**From Contract Detail View:**
- Price or basis (`dblPriceOrBasis`)
- Currency (`strCurrency`)
- Price UOM (`strPriceUOM`)
- Cash price (if available)
- Basis (if basis contract)

**From Delivery Open Pick Lot Details View:**
- GA shrink factor
- Origin
- Product type
- Grade
- Region
- Season
- Class
- Product line
- Market valuation

---

## Validation Rules

### Required Fields

**Header Level:**
- ✅ Stock Sales Number (auto-generated if not provided)
- ✅ Transaction Date
- ✅ Customer Entity ID
- ✅ Company Location ID
- ✅ Commodity ID
- ✅ Weight Unit Measure ID
- ✅ Created Date
- ✅ User Security ID

**Lot Detail Level:**
- ✅ Pick Lot Detail ID (links to pick lot detail)

### Business Validations

1. **Contract Number Uniqueness:**
   - If contract number provided, must be unique
   - Cannot duplicate existing sales contract number

2. **Location Commodity Match:**
   - Commodity must be available at selected location

3. **Customer Validation:**
   - Customer entity must exist and be active

4. **Lot Availability:**
   - Lots must be available in inventory
   - Lots must not be already allocated (unless replacing)

---

## Status Tracking

### Shipped Status

**Field:** `ysnShipped` (calculated in view)

**Logic:**
```sql
ysnShipped = CASE 
    WHEN EXISTS (
        SELECT TOP 1 1 
        FROM tblLGLoadDetail 
        WHERE intSContractDetailId = CD.intContractDetailId
    ) 
    THEN 1 
    ELSE 0 
END
```

**Meaning:**
- `true` = Stock sales lots have been shipped via load schedule
- `false` = Stock sales lots have not been shipped yet

---

## Number Generation

### Stock Sales Number
- Format: Company-defined numbering sequence
- Uniqueness: Must be unique across all stock sales
- Generation: Auto-generated if not provided

### Contract Number
- Generated when creating new sales contract
- Format: "SaleContract" prefix + location-based sequence
- Method: `GetStartingNumber("SaleContract", intCompanyLocationId)`

### Allocation Number
- Generated when creating new allocation header
- Format: "Allocations" prefix + location-based sequence
- Method: `GetStartingNumber("Allocations", intCompanyLocationId)`

### Pick Lot Number
- Generated when creating new pick lot header
- Format: "PickLot" prefix + location-based sequence
- Method: `GetStartingNumber("PickLot", intCompanyLocationId)`

---

## Reporting and Views

### Search View: `vyuLGStockSaleSearch`

**Purpose:** Search and filter stock sales records

**Key Fields:**
- Stock Sales Number
- Transaction Date
- Contract Number
- Contract Sequence
- Allocation Number
- Customer Name
- Location
- Commodity

### Detail View: `vyuLGStockSales`

**Purpose:** Detailed view with all related information

**Includes:**
- Header information
- Customer details
- Contract details
- Allocation details
- Pick lot details
- Lot information
- Pricing information
- Shipping status

### Lot Detail View: `vyuLGStockSaleLotDetailView`

**Purpose:** Lot-level detail with pricing and attributes

**Includes:**
- Lot number and quantity
- Item information
- Contract details
- Pricing information
- Currency information
- Physical attributes
- Quality attributes

---

## Security and Permissions

### User Access
- Requires Logistics module access
- May require specific permissions for:
  - Creating stock sales
  - Linking to contracts
  - Modifying allocations
  - Accessing inventory lots

### Audit Trail
- Created by user tracked (`intUserSecurityId`)
- Created date tracked (`dtmCreatedDate`)
- Concurrency tracking (`intConcurrencyId`)

---

## Error Handling

### Common Errors

1. **Contract Number Already Exists:**
   - Error: "Contract Number is already available."
   - Resolution: Use different contract number or link to existing contract

2. **Invalid Customer:**
   - Error: Customer entity not found
   - Resolution: Select valid customer entity

3. **Invalid Location:**
   - Error: Location not found or inactive
   - Resolution: Select valid company location

4. **Lot Not Available:**
   - Error: Lot already allocated or not available
   - Resolution: Select available lots

---

## Best Practices

### Data Entry

1. **Always verify customer** before creating stock sales
2. **Check lot availability** before adding lot details
3. **Link to contracts** when possible for better tracking
4. **Use allocations** for fulfillment planning
5. **Review pricing** before saving

### Workflow

1. **Create contract first** if complex pricing required
2. **Use allocations** to plan fulfillment
3. **Create pick lots** for warehouse operations
4. **Link to load shipments** for shipping tracking

### Integration

1. **Coordinate with Contracts module** for pricing
2. **Sync with Inventory module** for lot availability
3. **Use Allocations module** for fulfillment planning
4. **Link to Load Shipments** for shipping

---

## Summary

**Stock Sales** is a comprehensive feature in the Logistics module that:

1. ✅ **Manages inventory sales** at the lot level
2. ✅ **Integrates with contracts** for pricing and terms
3. ✅ **Coordinates with allocations** for fulfillment planning
4. ✅ **Links to pick lots** for warehouse operations
5. ✅ **Tracks shipping status** via load shipments
6. ✅ **Maintains traceability** from inventory to customer

**Key Characteristics:**
- Lot-level granularity
- Multi-module integration
- Automated number generation
- Contract and allocation coordination
- Shipping status tracking

---

## Code Locations

### Frontend:
- **View:** `StockSales.js`
- **Controller:** `StockSalesViewController.js`
- **Model:** `StockSalesHeader.js`
- **Store:** Stock Sales stores

### Backend:
- **Controller:** `StockSalesController.cs`
- **Business Layer:** `StockSalesBl.cs`
- **Interface:** `IStockSalesBl.cs`
- **Model:** `tblLGStockSalesHeader.cs`, `tblLGStockSalesLotDetail.cs`

### Database:
- **Table:** `tblLGStockSalesHeader.sql`
- **Table:** `tblLGStockSalesLotDetail.sql`
- **View:** `vyuLGStockSales.sql`
- **View:** `vyuLGStockSaleSearch.sql`
- **View:** `vyuLGStockSaleLotDetailView.sql`

---

*This documentation provides comprehensive information about Stock Sales functionality in the Logistics module.*




