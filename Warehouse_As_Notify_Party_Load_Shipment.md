# Can Warehouse Be Selected as Notify Party in Load Shipment?

## Summary

**Answer: No, warehouse cannot be directly selected as a notify party in Load Shipment.**

However, you can select a **Company Location** as a notify party, which may represent a warehouse location.

---

## Valid Notify Party Types

### **View: `vyuLGNotifyParties`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGNotifyParties.sql`

**Valid Entity Types:**
```8:22:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGNotifyParties.sql
WHERE strType IN ('Vendor', 'Customer','Forwarding Agent','Shipping Line','Terminal', 'Broker')

UNION ALL

SELECT 	B.intBankId 			AS intEntityId,
		B.strBankName 			AS strName,
		'Bank' 					AS strEntity
FROM 	tblCMBank 				B

UNION ALL

SELECT 	C.intCompanySetupID 	AS intEntityId,
		C.strCompanyName 		AS strName,
		'Company' 				AS strEntity
FROM tblSMCompanySetup C
```

**Valid Types:**
1. ✅ **Vendor** - Entity type
2. ✅ **Customer** - Entity type
3. ✅ **Forwarding Agent** - Entity type
4. ✅ **Shipping Line** - Entity type
5. ✅ **Terminal** - Entity type
6. ✅ **Broker** - Entity type
7. ✅ **Bank** - From `tblCMBank`
8. ✅ **Company** - From `tblSMCompanySetup`

**Missing:**
- ❌ **Warehouse** - NOT in the list

---

## Frontend Filter

### **Notify Party Combo Box Filter:**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\ShipmentSchedule.js`

**Filter Applied:**
```1469:1475:i21_logisticsWaMa/i21_logisticsEcom/app/view/ShipmentSchedule.js
editor: {
    store: '{notify}',
    defaultFilters: [
        {
            column: 'strEntity',
            value: "Vendor|^|Customer|^|Company|^|Bank",
            conjunction: 'and'
        }
    ]
}
```

**Filtered Types:**
- Vendor
- Customer
- Company
- Bank

**Note:** The frontend filter is even more restrictive than the view, excluding:
- Forwarding Agent
- Shipping Line
- Terminal
- Broker

---

## Why Warehouse Cannot Be Selected

### **1. Warehouse is Not an Entity Type**

**Warehouse Structure:**
- Warehouse is typically a **Sub-Location** (`tblSMCompanyLocationSubLocation`)
- Or a **Storage Location** (`tblICStorageLocation`)
- Not an **Entity** (`tblEMEntity`)

**Entity Types:**
- Entities are stored in `tblEMEntity` with `strType` field
- Valid entity types: Vendor, Customer, Forwarding Agent, Shipping Line, Terminal, Broker, etc.
- **Warehouse is NOT an entity type**

### **2. Notify Party Requires Entity or Special Type**

**Notify Party Table Structure:**
```1:24:i21_sqlscriptsWaMa/i21Database/dbo/Tables/tblLGLoadNotifyParties.sql
CREATE TABLE [dbo].[tblLGLoadNotifyParties]
(
[intLoadNotifyPartyId] INT NOT NULL IDENTITY (1, 1),
[intConcurrencyId] INT NOT NULL, 
[intLoadId] INT NOT NULL,
[strNotifyOrConsignee] NVARCHAR(100) COLLATE Latin1_General_CI_AS NULL,
[strType] NVARCHAR(100) COLLATE Latin1_General_CI_AS NULL,
[intEntityId] INT NULL,
[intCompanySetupID] INT NULL,
[intBankId] INT NULL,
[intEntityLocationId] INT NULL,
[intCompanyLocationId] INT NULL,
[strText] NVARCHAR(1024) COLLATE Latin1_General_CI_AS NULL,
[intLoadNotifyPartyRefId] INT NULL,

CONSTRAINT [FK_tblLGLoadNotifyParties_tblEMEntity_intEntityId] FOREIGN KEY ([intEntityId]) REFERENCES tblEMEntity([intEntityId]),
CONSTRAINT [FK_tblLGLoadNotifyParties_tblSMCompanySetup_intCompanySetupID] FOREIGN KEY ([intCompanySetupID]) REFERENCES [tblSMCompanySetup]([intCompanySetupID]),
CONSTRAINT [FK_tblLGLoadNotifyParties_tblCMBank_intBankId] FOREIGN KEY ([intBankId]) REFERENCES [tblCMBank]([intBankId]),
CONSTRAINT [FK_tblLGLoadNotifyParties_tblEMEntityLocation_intEntityLocationId] FOREIGN KEY ([intEntityLocationId]) REFERENCES [tblEMEntityLocation]([intEntityLocationId]),
CONSTRAINT [FK_tblLGLoadNotifyParties_tblSMCompanyLocation_intCompanyLocationId] FOREIGN KEY ([intCompanyLocationId]) REFERENCES [tblSMCompanyLocation]([intCompanyLocationId])
)
```

**Fields:**
- `intEntityId` - Links to `tblEMEntity` (for Vendor, Customer, etc.)
- `intCompanySetupID` - Links to `tblSMCompanySetup` (for Company)
- `intBankId` - Links to `tblCMBank` (for Bank)
- `intCompanyLocationId` - Links to `tblSMCompanyLocation` (for Company locations)

**No Warehouse Field:**
- ❌ No `intWarehouseId` field
- ❌ No `intSubLocationId` field for warehouse
- ❌ No `intStorageLocationId` field

---

## Workaround: Use Company Location

### **Option 1: Select Company as Notify Party**

**If the warehouse is a Company Location:**
1. Select **"Company"** as the notify party type
2. Select the **Company** (from `tblSMCompanySetup`)
3. Select the **Company Location** (the warehouse location)
4. The warehouse location will be stored in `intCompanyLocationId`

**How It Works:**
```9954:9959:i21_logisticsWaMa/i21_logisticsEcom/app/view/ShipmentScheduleViewController.js
if (strType === 'Company')
{
    current.set('intCompanySetupID', intEntityId);
    current.set('intBankId', null);
    current.set('intEntityId', null);
}
```

**Database Storage:**
- `strType = 'Company'`
- `intCompanySetupID` = Company ID
- `intCompanyLocationId` = Warehouse Location ID

### **Option 2: Create Warehouse as Entity**

**If you need warehouse as a separate entity:**
1. Create a new entity in Entity Management
2. Set entity type to one of the valid types (e.g., "Terminal" or "Forwarding Agent")
3. Name it as the warehouse
4. This entity will then appear in the notify party list

**Note:** This requires system configuration and may not be the intended use.

---

## Notify Party Addresses

### **View: `vyuLGNotifyPartiesAddresses`**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuLGNotifyPartiesAddresses.sql`

**Provides Addresses For:**
1. **Entity Locations** (`tblEMEntityLocation`) - For Vendor, Customer, etc.
2. **Company Locations** (`tblSMCompanyLocation`) - For Company type
3. **Banks** (`tblCMBank`) - For Bank type

**Company Location Addresses:**
```21:34:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGNotifyPartiesAddresses.sql
SELECT	(SELECT Top(1) intCompanySetupID FROM tblSMCompanySetup)		AS intEntityId, 
		L.intCompanyLocationId											AS intEntityLocationId, 
		L.strLocationName,
		L.strAddress, 
		L.strCity, 
		L.strCountry, 
		L.strStateProvince												AS strState, 
		L.strZipPostalCode												AS strZipCode, 
		L.strPhone, 
		L.strFax,
		'Company'														AS strType,
		''																AS strNotes,
		CONVERT(BIT,L.ysnActive) 										AS ysnActive
FROM	tblSMCompanyLocation L
```

**Key Point:** Company Locations (which may include warehouses) are available as notify party locations when the notify party type is "Company".

---

## How Notify Party Selection Works

### **Frontend Logic:**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\view\ShipmentScheduleViewController.js`

**Selection Handler:**
```8998:9028:i21_logisticsWaMa/i21_logisticsEcom/app/view/ShipmentScheduleViewController.js
onNotifyPartySelect: function(combo, records, eOpts) {
    var win = Ext.WindowManager.getActive();

    var grid = combo.up('grid');
    var plugin = grid.getPlugin('cepNotifyParties');
    var current = plugin.getActiveRecord();

    if (combo.column.itemId === 'colNPParty')
    {
        var intEntityId = records[0].get('intEntityId');
        var strType = records[0].get('strEntity');
        current.set('strType', strType);
        if (strType === 'Company')
        {
            current.set('intCompanySetupID', intEntityId);
            current.set('intBankId', null);
            current.set('intEntityId', null);
        }
        else if (strType === 'Bank')
        {
            current.set('intCompanySetupID', null);
            current.set('intBankId', intEntityId);
            current.set('intEntityId', null);
        }
        else
        {
            current.set('intCompanySetupID', null);
            current.set('intBankId', null);
            current.set('intEntityId', intEntityId);
        }
    }
},
```

**Logic:**
- **Company:** Sets `intCompanySetupID`, clears `intEntityId` and `intBankId`
- **Bank:** Sets `intBankId`, clears `intEntityId` and `intCompanySetupID`
- **Other (Vendor, Customer, etc.):** Sets `intEntityId`, clears `intCompanySetupID` and `intBankId`

---

## Database Structure

### **tblLGLoadNotifyParties Fields:**

| Field | Purpose | Links To |
|-------|---------|----------|
| `intEntityId` | Entity ID (Vendor, Customer, etc.) | `tblEMEntity` |
| `intCompanySetupID` | Company ID | `tblSMCompanySetup` |
| `intBankId` | Bank ID | `tblCMBank` |
| `intEntityLocationId` | Entity Location ID | `tblEMEntityLocation` |
| `intCompanyLocationId` | Company Location ID | `tblSMCompanyLocation` |
| `strType` | Type of notify party | 'Vendor', 'Customer', 'Company', 'Bank', etc. |

**Note:** `intCompanyLocationId` can store a warehouse location when `strType = 'Company'`.

---

## Summary

### **Direct Answer:**

**No, warehouse cannot be directly selected as a notify party** because:
1. ❌ Warehouse is not an entity type
2. ❌ Warehouse is not in `vyuLGNotifyParties` view
3. ❌ No warehouse field in `tblLGLoadNotifyParties` table
4. ❌ Frontend filter excludes warehouse

### **Workaround:**

**Yes, you can use Company Location to represent a warehouse:**
1. ✅ Select **"Company"** as notify party type
2. ✅ Select the **Company** (from Company Setup)
3. ✅ Select the **Company Location** (the warehouse location)
4. ✅ Warehouse location stored in `intCompanyLocationId`

### **Steps to Add Warehouse as Notify Party:**

1. **In Load Shipment → Notify Parties tab:**
   - Click "Add" to add a new notify party
   - **Notify/Consignee:** Select "First Notify", "Second Notify", etc.
   - **Party:** Select "Company" from dropdown
   - **Party Location:** Select the warehouse location (Company Location)
   - **Address, City, State, Country:** Auto-populated from location
   - Save

2. **Result:**
   - `strType = 'Company'`
   - `intCompanySetupID` = Company ID
   - `intCompanyLocationId` = Warehouse Location ID
   - Warehouse address displayed in notify party

---

## Verification Query

### **Check Notify Parties with Company Locations:**

```sql
SELECT 
    NP.intLoadNotifyPartyId,
    NP.strNotifyOrConsignee,
    NP.strType,
    CS.strCompanyName AS CompanyName,
    CL.strLocationName AS WarehouseLocation,
    CL.strAddress,
    CL.strCity,
    CL.strStateProvince AS State,
    CL.strCountry
FROM tblLGLoadNotifyParties NP
LEFT JOIN tblSMCompanySetup CS ON CS.intCompanySetupID = NP.intCompanySetupID
LEFT JOIN tblSMCompanyLocation CL ON CL.intCompanyLocationId = NP.intCompanyLocationId
WHERE NP.intLoadId = @intLoadId
  AND NP.strType = 'Company'
```

---

## Key Points

1. **Warehouse is NOT a direct entity type** for notify party
2. **Company Location can represent warehouse** when notify party type is "Company"
3. **Valid notify party types:** Vendor, Customer, Forwarding Agent, Shipping Line, Terminal, Broker, Bank, Company
4. **Frontend filter limits to:** Vendor, Customer, Company, Bank
5. **Workaround:** Use Company + Company Location to represent warehouse

---

*This document explains whether warehouse can be selected as notify party and provides a workaround using Company Location.*


