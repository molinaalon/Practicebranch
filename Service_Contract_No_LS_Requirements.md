# Service Contract Number in Load Schedule (LS) Requirements

## Overview

The **Service Contract Number** (`strServiceContractNumber`) is a critical field in the Load Schedule (LS) module that links load shipments to specific shipping line service contracts. This field enables proper freight costing, contract management, and documentation for ocean freight shipments.

---

## Database Schema

### Primary Table: `tblLGLoad`

**Field Definition:**
```sql
[strServiceContractNumber] NVARCHAR(100) COLLATE Latin1_General_CI_AS NULL
```

**Location in Schema:** Line 60 of `tblLGLoad.sql`

**Properties:**
- **Data Type:** NVARCHAR(100)
- **Nullable:** Yes
- **Purpose:** Stores the service contract number associated with the shipping line
- **Related Field:** `intShippingLineEntityId` (links to shipping line entity)

---

## Related Database Objects

### 1. `tblLGShippingLineServiceContractDetail`
Maintains detailed service contract information.

```sql
[intShippingLineServiceContractDetailId] INT NOT NULL PRIMARY KEY
[intShippingLineServiceContractId] INT NOT NULL
[strServiceContractNumber] NVARCHAR(100) NOT NULL
[dtmContractDate] DATETIME NOT NULL
[strAmendmentNumber] NVARCHAR(100)
[dtmAmendmentDate] DATETIME
[dtmValidFrom] DATETIME
[dtmValidTo] DATETIME
[strOwner] NVARCHAR(500) NULL
[strFreightClause] NVARCHAR(MAX) NULL
```

**Key Relationships:**
- Links to `tblLGShippingLineServiceContract` (parent contract)
- References origin via `tblICCommodityAttribute` (intOriginId)

### 2. `vyuLGGetLoadData` View
Extracts Service Contract owner information using an OUTER APPLY:

```sql
OUTER APPLY (SELECT TOP 1 strOwner FROM tblLGShippingLineServiceContractDetail SLSCD
    INNER JOIN tblLGShippingLineServiceContract SLSC 
        ON SLSCD.intShippingLineServiceContractId = SLSC.intShippingLineServiceContractId
    WHERE SLSC.intEntityId = L.intShippingLineEntityId 
        AND SLSCD.strServiceContractNumber = L.strServiceContractNumber) SLSC
```

This retrieves the **Service Contract Owner** based on:
- Shipping Line Entity ID match
- Service Contract Number match

---

## Business Requirements

### When Service Contract Number is Required

1. **Ocean Freight Shipments**
   - Required when `intShipmentType` indicates ocean freight
   - Links to shipping line for rate calculation
   - Used in Bill of Lading generation

2. **Shipping Line Assignment**
   - Must be provided when a `intShippingLineEntityId` is selected
   - Validates against existing service contracts in the system
   - Determines freight rates from `tblLGFreightRateMatrix`

3. **Documentation Requirements**
   - Appears on Shipping Instructions
   - Included in Bill of Lading documents
   - Required for customs and trade finance documents

### Data Validation Rules

1. **Format Requirements:**
   - Maximum 100 characters
   - Alphanumeric with special characters allowed
   - Case-insensitive matching

2. **Referential Integrity:**
   - Service contract must exist in `tblLGShippingLineServiceContractDetail`
   - Must be valid for the selected shipping line
   - Date validity check (dtmValidFrom to dtmValidTo)

3. **Business Logic:**
   ```sql
   -- Validation query
   SELECT TOP 1 strOwner 
   FROM tblLGShippingLineServiceContractDetail SLSCD
   INNER JOIN tblLGShippingLineServiceContract SLSC 
       ON SLSCD.intShippingLineServiceContractId = SLSC.intShippingLineServiceContractId
   WHERE SLSC.intEntityId = @intShippingLineEntityId 
       AND SLSCD.strServiceContractNumber = @strServiceContractNumber
       AND GETDATE() BETWEEN dtmValidFrom AND dtmValidTo
   ```

---

## UI Integration

### Frontend Fields

The Service Contract Number field is displayed in multiple screens:

1. **Shipment Schedule (`ShipmentSchedule.js`)**
   - Field Label: "Service Contract No."
   - Displayed in shipping line section
   - Auto-populated when shipping line service contract is selected

2. **Load Schedule Details**
   - Linked with `intShippingLineServiceContractDetailId`
   - Field: `strServiceContractNumber`
   - Used to validate and populate freight information

### Model Properties (ExtJS)

```javascript
{ 
    name: 'strServiceContractNumber', 
    type: 'string',
    allowNull: true,
    critical: true 
}
```

**Location in Model Files:**
- `Logistics.Shared/src/model/Load.js` (line 126)
- `app/model/Load.js` (line 126)

---

## Freight Rate Matrix Integration

The Service Contract Number is used in freight rate lookups:

### Integration Points

1. **Freight Rate Matrix (`tblLGFreightRateMatrix`)**
   - Records with `intType = 1` are "Service Contract" type
   - Must have matching shipping line and service contract number
   - Contains: `strServiceContractNo`, `dtmValidFrom`, `dtmValidTo`

2. **Rate Lookup Logic:**
   ```sql
   SELECT dblBasicCost, dblAdditionalCost, intCurrencyId
   FROM tblLGFreightRateMatrix
   WHERE intEntityId = @ShippingLineEntityId
       AND strServiceContractNo = @ServiceContractNumber
       AND GETDATE() BETWEEN dtmValidFrom AND dtmValidTo
       AND intType = 1  -- Service Contract
   ```

3. **Warehouse Rate Matrix**
   - Optional link in `tblLGWarehouseRateMatrixHeader`
   - Field: `strServiceContractNo`
   - Used for warehouse storage pricing

---

## Import/Export Requirements

### CSV Import Format

When importing shipment schedules via CSV:

**CSV Header:**
```
Shipping Line,Service Contract No.,Owner,Shipping Mode,Forwarding Agent,Container Type
```

**Expected Format:**
```
"Maersk Line","MA-2025-SC-001","Company XYZ","FCL","Global Freight","40HC"
```

### Import Processing

Located in: `ShipmentLoadBl.cs`

```csharp
csvRecord.strServiceContractNo = csv[csv.GetFieldIndex("Service Contract No.")].ToString().Trim();
```

### Export Template

Generated header for export:
```csharp
"Shipping Line,Service Contract No.,Owner,Shipping Mode,Forwarding Agent,Container Type," +
"Quantity,Unit Price,Currency,Status,ETD,ETA"
```

---

## Audit Trail

Service Contract Number changes are tracked in audit logs:

### Audit Configuration

**Stored Procedure:** `uspLGAddImportLoadAuditLog.sql`

```sql
SELECT @intLogId, @intLoadId, 
    'strServiceContractNumber', 
    @strServiceContractNumber, 
    @strServiceContractNumber_Cur, 
    'Service Contract No.', 
    1, 0, @intLoadAuditParentId, 1
```

**Change Detection:**
- Field Name: `'strServiceContractNumber'`
- Display Label: `'Service Contract No.'`
- Tracks both old and new values

### Location in View Layer

References in metadata views:
- `ShipmentSchedule.js` - Line 3524, 3566
- Metadata view - Lines 10676, 10720, 12050, 12088

---

## Reporting

### Shipping Instruction Report

The Service Contract Number appears on reports in multiple sections:

1. **Section 8 - Service Contract**
   - Label: "Service Contract"
   - Displays service contract number
   - May show service contract number with owner details

2. **Document Tracking**
   - Used in container tracking (`vyuLGLoadWarehouseContainerView`)
   - Links service contracts to warehouse transactions

3. **Excel Export Templates**
   - Column name: "Service Contract #"
   - Included in load detail exports

---

## Stored Procedures

### Key Procedures Using Service Contract Number

1. **`uspLGGetLoadData`**
   - Retrieves service contract owner via OUTER APPLY
   - Populates `strServiceContractOwner` field

2. **`uspLGGetShippingInstructionReport`**
   - Includes service contract in report generation
   - Lines 1063: Changes tracked in audit log

3. **`uspIPProcessSAPShippingInstruction`**
   - Processes SAP integration
   - Tracks service contract number changes

---

## Data Flow

### Typical Workflow

```
1. User selects Shipping Line Entity
   ↓
2. System queries tblLGShippingLineServiceContract for available contracts
   ↓
3. User selects or enters Service Contract Number
   ↓
4. System validates:
   - Contract exists for shipping line
   - Contract is within validity period
   - Owner information retrievable
   ↓
5. Freight rates looked up from tblLGFreightRateMatrix
   ↓
6. Service Contract owner populated in load record
   ↓
7. Appears in documentation and reports
```

---

## Error Handling

### Validation Errors

**Error Condition:** Service Contract Not Found
```
"Service Contract # {contractNumber} does not exist for 
{entityName}"
```

**Error Condition:** Invalid Date Range
```javascript
i21.functions.showErrorDialog('Service contract is not selected.');
```

**Error Condition:** Required Field Missing
- Model validation: `allowNull: true` (optional but critical)
- Business validation enforces when shipping line is present

---

## Best Practices

### For Implementation

1. **Always validate** service contract exists before saving
2. **Check date validity** (dtmValidFrom/To) before allowing selection
3. **Use cached lookups** for performance in user interface
4. **Track changes** in audit logs for compliance
5. **Link to freight rate matrix** for automatic pricing

### For Data Entry

1. **Enter exact service contract number** as provided by shipping line
2. **Verify owner information** matches organizational records
3. **Confirm validity dates** before committing shipments
4. **Document amendments** when contract numbers change

---

## Technical Notes

### Indexes

No specific indexes exist for `strServiceContractNumber`, but related indexes:

```sql
-- Index on Shipping Line Entity ID
NONCLUSTERED INDEX [IX_tblLGLoad_intLoadId] 
ON [dbo].[tblLGLoad] ([intLoadId] ASC)
INCLUDE ([intShippingLineEntityId], ...)
```

### Foreign Key Constraints

No direct FK constraint, but logical relationship:
- `intShippingLineEntityId` → `tblEMEntity.intEntityId`
- Service Contract validated via OUTER APPLY in views

### Concurrency

Service Contract Number is included in:
- Concurrency checking via `intConcurrencyId`
- Optimistic locking during updates
- Conflict resolution in multi-user scenarios

---

## Configuration

### Maintenance Menu

Service Contract maintenance:
- **Menu Name:** "Shipping Line Service Contract"
- **Module:** Logistics
- **Parent:** Maintenance
- **Path:** `Logistics.view.ShippingLineServiceContract?showSearch=true`

### User Access

Typical user groups requiring access:
- Logistics Coordinators
- Freight Forwarders
- Shipping Line Managers
- Trade Finance Personnel

---

## Version History

- **Field Added:** Early version of Load Schedule module
- **Current Schema:** NVARCHAR(100), nullable
- **Related Objects:** Introduced with Shipping Line Service Contracts feature
- **Last Updated:** Maintained across multiple version updates

---

## Summary

The **Service Contract Number** is a critical linking field in the Load Schedule system that:

1. **Connects** shipment schedules to shipping line service contracts
2. **Enables** freight rate automation from rate matrices
3. **Tracks** contract ownership for compliance
4. **Supports** international shipping documentation
5. **Integrates** with trade finance and customs processing

**Key Relationships:**
- Load Schedule → Service Contract Detail → Shipping Line Contract
- Service Contract Number + Shipping Line Entity ID → Owner
- Service Contract Number + Shipping Line + Dates → Freight Rates

**Critical for:**
- ✅ Ocean freight shipments
- ✅ Bill of Lading generation
- ✅ Freight cost calculation
- ✅ Customs documentation
- ✅ Trade finance compliance




