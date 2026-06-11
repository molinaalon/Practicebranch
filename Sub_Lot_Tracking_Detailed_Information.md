# Sub-Lot Tracking - Detailed Information

## Overview

**Sub-Lot** tracking is a feature that allows dividing a physical lot into smaller sub-units for more granular inventory management, quality tracking, and fulfillment operations. The system supports two main types of sub-lot tracking:

1. **HVI Sub-Lots** - For cotton quality testing (High Volume Instrument)
2. **General Inventory Sub-Lots** - For general inventory lot subdivisions

---

## Types of Sub-Lots

### 1. HVI Sub-Lots (High Volume Instrument)

**Purpose:** Tracks cotton quality test results at a sub-lot level within HVI lots.

**Table:** `tblLGHviSubLot`

**Key Characteristics:**
- Linked to HVI Lots (`intHviLotId`)
- Contains cotton quality attributes
- Used for cotton commodity management
- Supports detailed quality testing data

**Fields:**
```csharp
public int intHviSubLotId { get; set; }
public int intHviLotId { get; set; }              // Parent HVI Lot
public string strSubLotNo { get; set; }           // Sub-lot number
public decimal dblQty { get; set; }               // Quantity
public int intQtyUOMId { get; set; }              // Quantity UOM
public decimal dblWeight { get; set; }            // Weight
public int intWeightUOMId { get; set; }           // Weight UOM

// Cotton Quality Attributes
public string strColorLeafStaple { get; set; }    // Color/Leaf/Staple grade
public decimal? dblMicronaire { get; set; }       // Micronaire (fineness)
public decimal? dblStrength { get; set; }         // Strength (g/tex)
public decimal? dblUniformity { get; set; }       // Uniformity index
public string strExtraneousMatter { get; set; }   // Extraneous matter
public decimal? dblPND { get; set; }             // PND (Premium/No Discount)
public decimal? dblResistance { get; set; }       // Resistance
public decimal? dblSFI { get; set; }             // SFI (Short Fiber Index)
public decimal? dblElongation { get; set; }       // Elongation
public decimal? dblBPlus { get; set; }            // B+ grade
public decimal? dblArea { get; set; }             // Area
public decimal? dblCount { get; set; }            // Count

// Grower/Gin Information
public int? intCropYearId { get; set; }          // Crop year
public string strGinNo { get; set; }             // Gin number
public string strGrowerCode { get; set; }         // Grower code
public DateTime? dtmGinningDate { get; set; }     // Ginning date
public DateTime? dtmDisclosedDate { get; set; }   // Disclosed date
public string strCertificateNo { get; set; }     // Certificate number

// Storage Information
public int? intStorageLocationId { get; set; }    // Storage location
public int? intStorageUnitId { get; set; }       // Storage unit
```

### 2. General Inventory Sub-Lots

**Purpose:** Tracks sub-divisions of regular inventory lots for detailed inventory management.

**View:** `vyuLGInventorySubLot`

**Key Characteristics:**
- Linked to inventory lots (`intLotId`)
- Contains lot-level information
- Used in pick lot operations
- Supports quality attributes (especially for cotton)

**Fields:**
```csharp
public int? intSubLotId { get; set; }
public int? intLotId { get; set; }                // Parent Lot
public string strSubLotNumber { get; set; }       // Sub-lot number
public string strItemNo { get; set; }             // Item number
public string strItemDescription { get; set; }     // Item description
public string strItemUOM { get; set; }            // Item UOM
public decimal? dblQuantity { get; set; }        // Quantity
public decimal? dblGrossWeight { get; set; }      // Gross weight
public decimal? dblTare { get; set; }             // Tare weight
public decimal? dblGrade { get; set; }            // Grade

// Quality Attributes (Cotton-specific)
public string strColorLeafStaple { get; set; }
public decimal? dblMicronaire { get; set; }
public decimal? dblStrength { get; set; }
public decimal? dblUniformity { get; set; }
public string strExtraneousMatter { get; set; }
public string strGinNo { get; set; }
public string strGrowerCode { get; set; }
public DateTime? dtmGinningDate { get; set; }
public decimal? dblPandD { get; set; }
public decimal? dblResistance { get; set; }
public decimal? dblSFI { get; set; }
public decimal? dblElongation { get; set; }
public decimal? dblBPlus { get; set; }
public decimal? dblArea { get; set; }
public decimal? dblCount { get; set; }
```

---

## Sub-Lot Tracking Configuration

### Company Preference

**Preference Name:** `ysnEnableSubLotTracking`

**Location:** Company Preferences (Global Component Engine)

**Purpose:** Enables or disables sub-lot tracking functionality system-wide

**Usage:**
```javascript
iRely.ModuleMgr.GlobalComponentEngine.getCompanyPreference('ysnEnableSubLotTracking')
```

### View Model Logic

**File:** `ShipmentScheduleViewModel.js` (Line 3141-3159)

```javascript
isSubLotTracking: function(get){
    var ysnSubLotTracking = get('current.ysnSubLotTracking');
    if(ysnSubLotTracking){
        return iRely.ModuleMgr.GlobalComponentEngine.getCompanyPreference('ysnEnableSubLotTracking');
    }
    else{
        return false;
    }
},

hideSubLot: function(get){
    var isSubLotTracking = get('isSubLotTracking');
    var isHVILot = get('isHVILot');
    var isPickedLot = get('isPickedLot');
    var isPickLot = get('isPickLot');
    var isContract = get('isContract');

    return ((isSubLotTracking && !(isHVILot || isPickedLot || isContract || isPickLot)) || !isSubLotTracking)
}
```

**Logic:**
- Sub-lot tracking is enabled if:
  1. Current record has `ysnSubLotTracking = true`
  2. AND company preference `ysnEnableSubLotTracking = true`

- Sub-lot fields are shown when:
  - Sub-lot tracking is enabled
  - AND one of: HVI Lot, Picked Lot, Contract, or Pick Lot

---

## HVI Sub-Lots

### Purpose

HVI (High Volume Instrument) sub-lots are used in the cotton industry to track quality test results for different portions of a cotton lot. Each sub-lot can have different quality characteristics even though they're part of the same parent lot.

### Business Context

**Cotton Quality Testing:**
- Cotton lots are tested using HVI equipment
- Different portions of a lot may have different quality characteristics
- Sub-lots allow tracking quality variations within a single lot
- Quality attributes affect pricing and marketability

### Data Structure

**Parent-Child Relationship:**
```
tblLGHviHeader (HVI Header)
    └── tblLGHviLot (HVI Lot)
        └── tblLGHviSubLot (HVI Sub-Lot)
```

**Key Fields:**
- **Sub-Lot Number:** Unique identifier within the HVI lot
- **Quantity & Weight:** Physical measurements
- **Quality Attributes:** Micronaire, strength, uniformity, etc.
- **Grower Information:** Gin number, grower code, ginning date
- **Storage:** Storage location and unit

### Quality Attributes Explained

| Attribute | Description | Unit/Format |
|-----------|-------------|-------------|
| `strColorLeafStaple` | Color, leaf, and staple grade | Text (e.g., "31-3-36") |
| `dblMicronaire` | Fiber fineness | Numeric (typically 3.0-5.5) |
| `dblStrength` | Fiber strength | g/tex |
| `dblUniformity` | Length uniformity index | Percentage |
| `strExtraneousMatter` | Foreign matter content | Text |
| `dblPND` | Premium/No Discount | Numeric |
| `dblResistance` | Resistance measurement | Numeric |
| `dblSFI` | Short Fiber Index | Numeric |
| `dblElongation` | Fiber elongation | Percentage |
| `dblBPlus` | B+ grade measurement | Numeric |
| `dblArea` | Area measurement | Numeric |
| `dblCount` | Count measurement | Numeric |

### API Endpoints

**Get HVI Sub-Lot Data:**
```
GET /Logistics/api/Hvi/GetHviSubLotData
```

**Parameters:**
- Filter by `intHviLotId` (parent HVI lot)

**Returns:** Array of HVI sub-lots with quality attributes

---

## General Inventory Sub-Lots

### Purpose

General inventory sub-lots allow dividing a physical inventory lot into smaller sub-units for:
- More granular inventory tracking
- Quality differentiation within a lot
- Partial lot fulfillment
- Detailed warehouse management

### Use Cases

1. **Quality Variations:**
   - Different portions of a lot have different quality grades
   - Track quality at sub-lot level

2. **Partial Fulfillment:**
   - Fulfill orders using specific sub-lots
   - Track which sub-lots have been picked/shipped

3. **Storage Management:**
   - Different sub-lots stored in different locations
   - Track storage location per sub-lot

4. **Cotton-Specific:**
   - Track cotton quality attributes at sub-lot level
   - Link to HVI test results

### Data Structure

**Relationship:**
```
tblICLot (Inventory Lot)
    └── Sub-Lots (via view/calculation)
        └── Used in Pick Lots, Allocations, etc.
```

**View:** `vyuLGInventorySubLot`

### API Endpoints

**Get Inventory Sub-Lot Data:**
```
GET /Logistics/api/PickLot/GetInventorySubLotData
```

**Get Pick Open Inventory Sub-Lots:**
```
GET /Logistics/api/PickLot/GetPickOpenInventorySubLots
```

**Parameters:**
- Filter by `intLotId` (parent lot)
- Filter by `intSubLotId` (specific sub-lot)
- Additional filters for location, item, etc.

---

## Sub-Lot Usage in Pick Lots

### Pick Lot Integration

**Model:** `PickOpenInventorySubLots`

**Purpose:** Allows selecting specific sub-lots when creating pick lots

**Fields:**
- `intSubLotId` - Sub-lot identifier
- `intLotId` - Parent lot identifier
- `strSubLotNumber` - Sub-lot number
- `strLotNumber` - Parent lot number
- Quantity, weight, and quality attributes

### Selection Logic

**File:** `PickLotViewController.js` (Line 2137-2176)

```javascript
onInvSubLotSelectChange: function (selModel, selectedLots) {
    // Sum quantities and weights of selected sub-lots
    // Group by parent lot ID
    // Update parent lot quantities based on selected sub-lots
}
```

**Behavior:**
- User can select multiple sub-lots
- System aggregates quantities by parent lot
- Parent lot quantities updated based on selected sub-lots
- Enables partial lot picking

---

## Sub-Lot Tracking in Load Shipments

### Visibility Rules

**Function:** `hideSubLot()` in `ShipmentScheduleViewModel.js`

**Sub-lot fields are visible when:**
- ✅ Sub-lot tracking is enabled (`isSubLotTracking = true`)
- ✅ AND one of:
  - HVI Lot (`isHVILot = true`)
  - Picked Lot (`isPickedLot = true`)
  - Contract (`isContract = true`)
  - Pick Lot (`isPickLot = true`)

**Sub-lot fields are hidden when:**
- ❌ Sub-lot tracking is disabled
- ❌ OR none of the above conditions are met

### Use in Load Details

Sub-lots can be:
- Selected for load details
- Tracked through shipment process
- Linked to contracts and allocations
- Used for quality-based fulfillment

---

## Quality Attributes (Cotton-Specific)

### HVI Quality Testing

**High Volume Instrument (HVI)** is automated equipment used to test cotton quality. Sub-lots store the test results.

### Key Quality Measurements

1. **Color/Leaf/Staple (CLS):**
   - Color grade (e.g., 31 = white)
   - Leaf grade (e.g., 3 = light)
   - Staple length (e.g., 36 = 36/32 inches)

2. **Micronaire:**
   - Measures fiber fineness
   - Range typically 3.0-5.5
   - Affects yarn quality and price

3. **Strength:**
   - Fiber strength in g/tex
   - Higher strength = better quality
   - Affects yarn durability

4. **Uniformity:**
   - Length uniformity index
   - Percentage measurement
   - Higher = more consistent fiber length

5. **Extraneous Matter:**
   - Foreign matter content
   - Affects processing and price

6. **Additional Measurements:**
   - Resistance, SFI, Elongation, B+, Area, Count
   - Used for comprehensive quality assessment

### Grower Information

**Fields:**
- `strGinNo` - Gin number (processing facility)
- `strGrowerCode` - Grower identification
- `dtmGinningDate` - Date cotton was ginned
- `dtmDisclosedDate` - Date quality was disclosed
- `strCertificateNo` - Quality certificate number
- `intCropYearId` - Crop year

---

## Business Workflows

### Workflow 1: HVI Testing with Sub-Lots

```
1. Receive Cotton Lot
   ↓
2. Create HVI Header
   ↓
3. Create HVI Lot(s)
   ↓
4. Test Cotton Samples
   ↓
5. Create HVI Sub-Lots
   - Each sub-lot has different quality results
   - Quality attributes recorded per sub-lot
   ↓
6. Quality Data Available
   - Used for pricing
   - Used for contract matching
   - Used for inventory valuation
```

### Workflow 2: Inventory Sub-Lot Management

```
1. Receive Inventory Lot
   ↓
2. Quality Testing/Assessment
   ↓
3. Create Sub-Lots (if needed)
   - Divide lot based on quality
   - Or divide for storage reasons
   ↓
4. Sub-Lots Available for:
   - Pick lot operations
   - Contract fulfillment
   - Allocation assignment
   ↓
5. Track Sub-Lots Through:
   - Picking
   - Shipping
   - Delivery
```

### Workflow 3: Pick Lot with Sub-Lots

```
1. Create Pick Lot Header
   ↓
2. Select Lots to Pick
   ↓
3. If Sub-Lot Tracking Enabled:
   - Show sub-lot grid
   - Select specific sub-lots
   - Aggregate quantities by parent lot
   ↓
4. Create Pick Lot Details
   - Links to selected sub-lots
   - Tracks sub-lot quantities
   ↓
5. Warehouse Picking
   - Pick specific sub-lots
   - Maintain sub-lot traceability
```

---

## Data Relationships

### HVI Sub-Lot Hierarchy

```
tblLGHviHeader
    ├── intHviId (Primary Key)
    └── tblLGHviLot (Collection)
        ├── intHviLotId (Primary Key)
        ├── intHviId (Foreign Key)
        └── tblLGHviSubLot (Collection)
            ├── intHviSubLotId (Primary Key)
            ├── intHviLotId (Foreign Key)
            └── Quality Attributes
```

### Inventory Sub-Lot Relationship

```
tblICLot (Inventory Lot)
    ├── intLotId (Primary Key)
    └── Sub-Lots (via view/calculation)
        ├── intSubLotId
        ├── intLotId (Foreign Key)
        └── Quality/Storage Attributes
```

### Integration Points

**Pick Lots:**
- `tblLGPickLotDetail` can reference sub-lots
- Sub-lots selected for picking operations

**Allocations:**
- Sub-lots can be allocated to contracts
- Track which sub-lots are assigned

**Load Shipments:**
- Sub-lots tracked through shipment process
- Maintain quality traceability

**Contracts:**
- Sub-lots can fulfill contract requirements
- Quality matching based on sub-lot attributes

---

## API and Data Access

### HVI Sub-Lot APIs

**Get HVI Sub-Lot Data:**
```
GET /Logistics/api/Hvi/GetHviSubLotData
```

**Business Logic:** `HviBl.cs`

**Returns:** Array of `tblLGHviSubLot` records

### Inventory Sub-Lot APIs

**Get Inventory Sub-Lot Data:**
```
GET /Logistics/api/PickLot/GetInventorySubLotData
```

**Get Pick Open Inventory Sub-Lots:**
```
GET /Logistics/api/PickLot/GetPickOpenInventorySubLots
```

**Business Logic:** `PickLotBl.cs` - `GetInventorySubLotData` method

**Returns:** Array of `vyuLGInventorySubLot` records

---

## Configuration

### Enabling Sub-Lot Tracking

1. **Company Preference:**
   - Set `ysnEnableSubLotTracking = true` in company preferences
   - Global setting for entire system

2. **Record-Level:**
   - Set `ysnSubLotTracking = true` on specific records
   - Enables sub-lot tracking for that record

3. **UI Visibility:**
   - Sub-lot fields shown when both conditions met
   - Hidden otherwise

### When Sub-Lots Are Used

Sub-lots are typically used for:
- ✅ **HVI Lots** - Cotton quality testing
- ✅ **Picked Lots** - Warehouse picking operations
- ✅ **Contracts** - Contract fulfillment
- ✅ **Pick Lots** - Pick lot operations

---

## Quality Attribute Details

### Cotton Quality Standards

**Color/Leaf/Staple (CLS) Format:**
- Color: 11-51 (11 = whitest, 51 = darkest)
- Leaf: 1-7 (1 = cleanest, 7 = most trash)
- Staple: 26-44 (length in 32nds of an inch)

**Example:** "31-3-36" = White color, Light leaf, 36/32" staple

**Micronaire:**
- Range: 2.5-7.0 (typically 3.0-5.5)
- Lower = finer fiber
- Affects yarn quality and price

**Strength:**
- Measured in g/tex (grams per tex)
- Typical range: 20-35 g/tex
- Higher = stronger yarn

**Uniformity:**
- Percentage: 75-85% typical
- Higher = more consistent length
- Affects yarn quality

---

## Use Cases

### Use Case 1: Cotton Quality Differentiation

**Scenario:** A cotton lot has varying quality across different bales

1. Receive cotton lot (100 bales)
2. HVI testing shows quality variations
3. Create sub-lots:
   - Sub-lot 1: 30 bales, Micronaire 4.2, Strength 28
   - Sub-lot 2: 40 bales, Micronaire 4.5, Strength 30
   - Sub-lot 3: 30 bales, Micronaire 4.0, Strength 26
4. Price each sub-lot differently
5. Fulfill contracts based on quality requirements

### Use Case 2: Partial Lot Picking

**Scenario:** Need to pick 50% of a lot for shipment

1. Lot has 1000 units total
2. Sub-lot tracking enabled
3. Create sub-lots:
   - Sub-lot A: 500 units (Location A)
   - Sub-lot B: 500 units (Location B)
4. Pick Lot operation:
   - Select Sub-lot A only
   - Pick 500 units from Location A
5. Remaining 500 units (Sub-lot B) still available

### Use Case 3: Quality-Based Contract Fulfillment

**Scenario:** Contract requires specific quality grade

1. Contract requires Micronaire 4.2-4.5
2. Lot has multiple sub-lots with different qualities
3. System matches:
   - Sub-lot 1: Micronaire 4.3 ✅ (matches)
   - Sub-lot 2: Micronaire 4.8 ❌ (doesn't match)
   - Sub-lot 3: Micronaire 4.2 ✅ (matches)
4. Allocate only matching sub-lots to contract
5. Fulfill contract with quality-matched sub-lots

---

## Summary

### Key Points

1. **Two Types:**
   - **HVI Sub-Lots:** For cotton quality testing
   - **Inventory Sub-Lots:** For general inventory subdivisions

2. **Purpose:**
   - Granular inventory tracking
   - Quality differentiation
   - Partial lot operations
   - Quality-based fulfillment

3. **Configuration:**
   - Company preference: `ysnEnableSubLotTracking`
   - Record-level: `ysnSubLotTracking`
   - UI visibility based on record type

4. **Integration:**
   - Pick Lots
   - Allocations
   - Contracts
   - Load Shipments
   - HVI Testing

5. **Quality Attributes:**
   - Cotton-specific measurements
   - Micronaire, strength, uniformity
   - Color/leaf/staple grades
   - Grower and gin information

### Benefits

✅ **Granular Tracking:** Track inventory at sub-lot level  
✅ **Quality Management:** Differentiate quality within lots  
✅ **Flexible Fulfillment:** Pick specific sub-lots  
✅ **Traceability:** Maintain quality traceability through supply chain  
✅ **Pricing:** Price based on sub-lot quality  
✅ **Compliance:** Meet quality requirements for contracts

---

## Code Locations

### Frontend:
- **Model:** `HviSubLot.js`, `PickOpenInventorySubLots.js`
- **Store:** `PickOpenInventorySubLots.js`
- **View Model:** `ShipmentScheduleViewModel.js` (sub-lot tracking logic)

### Backend:
- **Model:** `tblLGHviSubLot.cs`, `vyuLGInventorySubLot.cs`
- **Business Layer:** `HviBl.cs`, `PickLotBl.cs`
- **API:** HVI and PickLot controllers

### Database:
- **Table:** `tblLGHviSubLot` (if exists)
- **View:** `vyuLGInventorySubLot` (if exists)

---

*This documentation provides comprehensive information about sub-lot tracking functionality in the Logistics module.*




