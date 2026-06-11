# Should Outbound Load Shipment Allow Posting When Lots Have "Pledged" Status?

## Summary

**Currently, outbound Load Shipment CAN be posted even when lots have "Pledged" warrant status. There is NO validation in the posting stored procedure that prevents this.**

However, based on business logic and the handling of pledged lots in other parts of the system, **it may be advisable to add validation** to prevent or warn about posting pledged lots, depending on business requirements.

---

## Current State: No Validation for Pledged Lots

### **Posting Stored Procedure: `uspLGPostInventoryShipment`**

**File:** `uspLGPostInventoryShipment.sql`

**Validation Checks:**
1. ✅ Transaction exists
2. ✅ Date validation (fiscal year periods)
3. ✅ Already posted/unposted check
4. ✅ User self-post permission
5. ✅ Currency validation (all contracts same currency)
6. ✅ Contract pricing validation
7. ✅ Lot quantity matching
8. ❌ **NO check for Pledged warrant status**

**Key Finding:**
- The stored procedure does **NOT validate** lot warrant status
- Pledged lots can be posted without restriction
- No error is raised for pledged lots

---

## Pledged Lot Status Definition

### **Warrant Status Values:**

**File:** `vyuLGInventoryLots.sql` (Line 31-35)

```sql
strWarrantStatus = CASE Lot.intWarrantStatus
    WHEN 1 THEN 'Pledged'           -- Lot is pledged (collateral)
    WHEN 2 THEN 'Partially Released' -- Some quantity released
    WHEN 3 THEN 'Released'          -- Fully released
    ELSE '' END
```

**Business Meaning:**
- **Pledged (1):** Lot is used as collateral for trade finance/warrant
- **Partially Released (2):** Some quantity is still pledged
- **Released (3):** Lot is no longer pledged

---

## How Pledged Lots Are Handled Elsewhere

### **1. Pick Lot Screen:**

**File:** `PickLotViewController.js` (Line 2375-2380)

```javascript
ysnAllowPledgedLotsForPicking = iRely.ModuleMgr.Logistics.getCompanyPreference('ysnAllowPledgedLotsForPicking');
if (!ysnAllowPledgedLotsForPicking) {
    filter1.push({
        column: 'strWarrantStatus', value: 'Pledged', condition: 'noteq', conjunction: 'and'
    });
}
```

**Behavior:**
- **If `ysnAllowPledgedLotsForPicking = false`:** Pledged lots are **filtered out** from pick lot selection
- **If `ysnAllowPledgedLotsForPicking = true`:** Pledged lots can be selected

### **2. Pick Open Inventory Lots View:**

**File:** `vyuLGPickOpenInventoryLots.sql` (Line 38-46)

```sql
dblUnPickedQty = CASE WHEN Lot.intWarrantStatus = 2 AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0 THEN
    CASE WHEN Lot.dblReleasedQty > 0.0 THEN 
        Lot.dblReleasedQty - ISNULL(PC.dblPickedContainerQty, 0)
    ELSE 0.0 END
ELSE
    CASE WHEN Lot.dblQty > 0.0 THEN 
        Lot.dblQty - IsNull(SR.dblReservedQty, 0) - ISNULL(PC.dblPickedContainerQty, 0)
    ELSE 0.0 END
END
```

**Behavior:**
- **If pledged and preference disallows:** Uses `dblReleasedQty` instead of `dblQty`
- **If not pledged or preference allows:** Uses full `dblQty`

### **3. Inventory Shipment Posting:**

**File:** `uspICPostInventoryShipment.sql` (Line 236-253)

```sql
-- Check if non-active lots slipped through the shipment screen
DECLARE @strLotNo NVARCHAR(100)
SELECT TOP 1 @strLotNo = l.strLotNumber
FROM tblICInventoryShipmentItemLot sl
    INNER JOIN tblICInventoryShipmentItem si ON si.intInventoryShipmentItemId = sl.intInventoryShipmentItemId
    INNER JOIN tblICInventoryShipment s ON s.intInventoryShipmentId = si.intInventoryShipmentId
    INNER JOIN tblICLot l ON l.intLotId = sl.intLotId
    LEFT OUTER JOIN tblICLotStatus stat ON stat.intLotStatusId = l.intLotStatusId
WHERE s.intInventoryShipmentId = @intTransactionId
    AND stat.strPrimaryStatus <> 'Active'

IF @strLotNo IS NOT NULL
BEGIN
    -- Unable to post lot %s. Only active lots are allowed to be shipped.
    EXEC uspICRaiseError 80208, @strLotNo;
    GOTO With_Rollback_Exit
END
```

**Behavior:**
- **Checks lot status** (Active vs non-Active)
- **Does NOT check warrant status** (Pledged)
- Only validates that lot status is "Active"

---

## Business Considerations

### **Why Pledged Lots Might Be Restricted:**

1. **Trade Finance/Warrant Collateral:**
   - Pledged lots are used as collateral for financing
   - Shipping pledged lots may violate financing agreements
   - May affect bank/warrant holder rights

2. **Inventory Control:**
   - Pledged lots may be under bank control
   - Shipping without release may cause legal/financial issues
   - May require warrant release before shipping

3. **Risk Management:**
   - Prevents accidental shipment of collateral
   - Ensures proper warrant release process
   - Maintains inventory integrity

### **Why Pledged Lots Might Be Allowed:**

1. **Released Quantity:**
   - Partially released lots may have available quantity
   - Only released quantity should be shipped
   - System tracks `dblReleasedQty` for this purpose

2. **Business Flexibility:**
   - Some businesses may allow shipping pledged lots
   - May have arrangements with warrant holders
   - Company preference controls this behavior

3. **Operational Needs:**
   - May need to ship before full release
   - May have alternative release mechanisms
   - May require manual approval process

---

## Recommended Validation Logic

### **Option 1: Prevent Posting (Strict)**

**Add validation to `uspLGPostInventoryShipment.sql`:**

```sql
-- Check if lots have Pledged status (if not allowed)
IF EXISTS (
    SELECT TOP 1 1
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus = 1  -- Pledged
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0
) AND @ysnPost = 1
BEGIN
    DECLARE @strPledgedLotNo NVARCHAR(100)
    SELECT TOP 1 @strPledgedLotNo = Lot.strLotNumber
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus = 1
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0

    RAISERROR('Unable to post. Lot %s has Pledged warrant status. Please release the warrant before posting.', 16, 1, @strPledgedLotNo)
    GOTO Post_Exit
END
```

### **Option 2: Allow with Released Quantity (Flexible)**

**Check released quantity for pledged lots:**

```sql
-- Check if pledged lots have sufficient released quantity
IF EXISTS (
    SELECT TOP 1 1
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus IN (1, 2)  -- Pledged or Partially Released
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0
        AND LDL.dblLotQuantity > ISNULL(Lot.dblReleasedQty, 0)
) AND @ysnPost = 1
BEGIN
    DECLARE @strPledgedLotNo NVARCHAR(100)
    DECLARE @dblRequiredQty NUMERIC(18, 6)
    DECLARE @dblReleasedQty NUMERIC(18, 6)
    
    SELECT TOP 1 
        @strPledgedLotNo = Lot.strLotNumber,
        @dblRequiredQty = LDL.dblLotQuantity,
        @dblReleasedQty = ISNULL(Lot.dblReleasedQty, 0)
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus IN (1, 2)
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0
        AND LDL.dblLotQuantity > ISNULL(Lot.dblReleasedQty, 0)

    RAISERROR('Unable to post. Lot %s is Pledged. Required quantity: %s, Released quantity: %s. Please release additional quantity before posting.', 
        16, 1, @strPledgedLotNo, @dblRequiredQty, @dblReleasedQty)
    GOTO Post_Exit
END
```

### **Option 3: Warning Only (Permissive)**

**Allow posting but log warning:**

```sql
-- Log warning for pledged lots (but allow posting)
IF EXISTS (
    SELECT TOP 1 1
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus = 1  -- Pledged
) AND @ysnPost = 1
BEGIN
    -- Log to audit log or system log
    -- Do not prevent posting
    -- May want to notify warrant holder
END
```

---

## Company Preference

### **Existing Preference:**

**`ysnAllowPledgedLotsForPicking`**
- **Location:** `tblLGCompanyPreference`
- **Purpose:** Controls whether pledged lots can be selected in Pick Lot screen
- **Current Usage:** Only affects Pick Lot screen, not posting

### **Recommended New Preference:**

**`ysnAllowPledgedLotsForPosting`**
- **Purpose:** Controls whether pledged lots can be posted in outbound shipments
- **Default:** `false` (prevent posting)
- **Usage:** Check in posting stored procedure

---

## Implementation Recommendation

### **Recommended Approach:**

**Add validation that respects company preference and released quantity:**

1. ✅ **Check company preference** `ysnAllowPledgedLotsForPicking` (or new preference)
2. ✅ **If preference disallows:**
   - For **fully pledged** lots (`intWarrantStatus = 1`): **Prevent posting**
   - For **partially released** lots (`intWarrantStatus = 2`): **Check released quantity**
   - Only allow posting if shipped quantity ≤ released quantity
3. ✅ **If preference allows:** Allow posting without restriction
4. ✅ **Error message:** Clear message indicating which lot is pledged and what action is needed

### **Validation Location:**

**Add to `uspLGPostInventoryShipment.sql`** after line 163 (after contract pricing validation):

```sql
-- Check if lots have Pledged status (if not allowed)
IF EXISTS (
    SELECT TOP 1 1
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus IN (1, 2)  -- Pledged or Partially Released
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0
        AND (
            Lot.intWarrantStatus = 1  -- Fully pledged - prevent
            OR (Lot.intWarrantStatus = 2 AND LDL.dblLotQuantity > ISNULL(Lot.dblReleasedQty, 0))  -- Partially released - check quantity
        )
) AND @ysnPost = 1
BEGIN
    DECLARE @strPledgedLotNo NVARCHAR(100)
    DECLARE @dblRequiredQty NUMERIC(18, 6)
    DECLARE @dblReleasedQty NUMERIC(18, 6)
    DECLARE @intWarrantStatus INT
    
    SELECT TOP 1 
        @strPledgedLotNo = Lot.strLotNumber,
        @dblRequiredQty = LDL.dblLotQuantity,
        @dblReleasedQty = ISNULL(Lot.dblReleasedQty, 0),
        @intWarrantStatus = Lot.intWarrantStatus
    FROM tblLGLoad L
    INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
    INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
    INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
    CROSS APPLY tblLGCompanyPreference CP
    WHERE L.intLoadId = @intTransactionId
        AND Lot.intWarrantStatus IN (1, 2)
        AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0
        AND (
            Lot.intWarrantStatus = 1
            OR (Lot.intWarrantStatus = 2 AND LDL.dblLotQuantity > ISNULL(Lot.dblReleasedQty, 0))
        )

    IF @intWarrantStatus = 1
    BEGIN
        RAISERROR('Unable to post. Lot %s has Pledged warrant status. Please release the warrant before posting.', 16, 1, @strPledgedLotNo)
    END
    ELSE
    BEGIN
        RAISERROR('Unable to post. Lot %s is Partially Released. Required quantity: %s, Released quantity: %s. Please release additional quantity before posting.', 
            16, 1, @strPledgedLotNo, @dblRequiredQty, @dblReleasedQty)
    END
    
    GOTO Post_Exit
END
```

---

## Verification Queries

### **Check Pledged Lots in Load:**

```sql
-- Check if load contains pledged lots
SELECT 
    L.intLoadId,
    L.strLoadNumber,
    LD.intLoadDetailId,
    LDL.intLoadDetailLotId,
    Lot.strLotNumber,
    Lot.intWarrantStatus,
    CASE Lot.intWarrantStatus
        WHEN 1 THEN 'Pledged'
        WHEN 2 THEN 'Partially Released'
        WHEN 3 THEN 'Released'
        ELSE 'Unknown'
    END AS WarrantStatus,
    LDL.dblLotQuantity AS RequiredQty,
    Lot.dblReleasedQty AS ReleasedQty,
    CASE 
        WHEN Lot.intWarrantStatus = 1 THEN 'Cannot Post (Fully Pledged)'
        WHEN Lot.intWarrantStatus = 2 AND LDL.dblLotQuantity > ISNULL(Lot.dblReleasedQty, 0) 
            THEN 'Cannot Post (Insufficient Released Qty)'
        WHEN Lot.intWarrantStatus = 2 AND LDL.dblLotQuantity <= ISNULL(Lot.dblReleasedQty, 0) 
            THEN 'Can Post (Sufficient Released Qty)'
        ELSE 'Can Post'
    END AS PostingStatus
FROM tblLGLoad L
INNER JOIN tblLGLoadDetail LD ON L.intLoadId = LD.intLoadId
INNER JOIN tblLGLoadDetailLot LDL ON LDL.intLoadDetailId = LD.intLoadDetailId
INNER JOIN tblICLot Lot ON Lot.intLotId = LDL.intLotId
WHERE L.intLoadId = @intLoadId
    AND Lot.intWarrantStatus IN (1, 2)  -- Pledged or Partially Released
ORDER BY Lot.strLotNumber
```

### **Check Company Preference:**

```sql
-- Check company preference for pledged lots
SELECT 
    ysnAllowPledgedLotsForPicking,
    CASE 
        WHEN ISNULL(ysnAllowPledgedLotsForPicking, 0) = 0 THEN 'Pledged lots NOT allowed for picking'
        ELSE 'Pledged lots allowed for picking'
    END AS PreferenceStatus
FROM tblLGCompanyPreference
```

---

## Summary

### **Current State:**

❌ **NO validation** prevents posting outbound LS with pledged lots  
✅ **Pledged lots CAN be posted** without restriction  
⚠️ **No warning or error** is raised for pledged lots

### **Recommendation:**

✅ **SHOULD add validation** to prevent posting pledged lots (unless preference allows)  
✅ **Respect company preference** `ysnAllowPledgedLotsForPicking`  
✅ **Check released quantity** for partially released lots  
✅ **Provide clear error messages** indicating which lot is pledged

### **Business Rule:**

**Outbound Load Shipment should NOT be allowed to post if:**
1. Lot has **Pledged** status (`intWarrantStatus = 1`) AND
2. Company preference **disallows** pledged lots (`ysnAllowPledgedLotsForPicking = false`)

**Exception:**
- **Partially Released** lots (`intWarrantStatus = 2`) may be posted if:
  - Shipped quantity ≤ Released quantity (`dblReleasedQty`)
  - OR company preference allows pledged lots

---

*This document explains the current state of pledged lot validation in outbound Load Shipment posting and provides recommendations for adding validation to prevent posting pledged lots when appropriate.*
