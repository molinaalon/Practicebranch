# Pick Lot - Lots Not Found with Source Type Allocation - Reasons and Solutions

## Summary

When using **Pick Lot** with **Source Type = Allocation** (`intSourceType = 4`), lots may not appear in the inventory lots grid due to several filtering conditions and data requirements that must be met.

---

## Root Causes

### **1. No Allocation Selected**

**Problem:**
- No allocation is selected in the Sales Order grid
- The system requires an allocation to be selected before lots can be displayed

**Code Reference:**
```1415:1419:i21_logisticsWaMa/i21_logisticsEcom/app/view/PickLotViewController.js
if(selectedPContractId==='')
{
    var lotStore = Ext.create('Ext.data.Store');
    grdInventoryLots.bindStore(lotStore);
    return;
}
```

**Solution:**
- Select an allocation in the Sales Order grid
- Ensure the allocation has available quantity (`dblSUnAllocatedQty > 0`)

---

### **2. Contract Detail ID Mismatch**

**Problem:**
- Lots must be linked to the same Purchase Contract Detail ID as the selected allocation
- The lot's `intContractDetailId` must match the allocation's `intPContractDetailId`

**Code Reference:**
```2351:2359:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
if (current.get('intSourceType') === 4) {
    var filter1 = [
        { column: 'intSubLocationId', value: intSubLocationId, condition: 'eq' },
        { column: 'intOriginId', value: intCountryID, condition: 'eq', conjunction: 'and' },
        { column: 'intItemId', value: intItemId, condition: 'eq', conjunction: 'and' },
        { column: 'dblUnPickedQty', value: '0', condition: 'gt', conjunction: 'and' },
        { column: 'intContractDetailId', value: selectedPContractId, condition: 'eq', conjunction: 'and' },
        {column: 'strLotStatus', value: 'Active', condition: 'eq', conjunction: 'and' }
    ];
}
```

**Solution:**
- Verify lots are linked to the correct purchase contract detail
- Check that `tblICInventoryReceiptItem.intLineNo` matches the allocation's purchase contract detail ID
- Ensure lots were received against the correct purchase contract

---

### **3. Unpicked Quantity is Zero or Negative**

**Problem:**
- Lot's `dblUnPickedQty` must be greater than 0
- If all quantity has been picked, the lot won't appear

**Code Reference:**
```2356:2356:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
{ column: 'dblUnPickedQty', value: '0', condition: 'gt', conjunction: 'and' },
```

**Calculation of `dblUnPickedQty`:**
```38:46:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGPickOpenInventoryLots.sql
,dblUnPickedQty =	CASE WHEN Lot.intWarrantStatus = 2 AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0 THEN
	   								CASE WHEN Lot.dblReleasedQty > 0.0 THEN 
										Lot.dblReleasedQty - ISNULL(PC.dblPickedContainerQty, 0)
									ELSE 0.0 END
								ELSE
									CASE WHEN Lot.dblQty > 0.0 THEN 
										Lot.dblQty - IsNull(SR.dblReservedQty, 0) - ISNULL(PC.dblPickedContainerQty, 0)
									ELSE 0.0 END
							END
```

**Solution:**
- Verify lot has available quantity
- Check if lot has been fully picked in other pick lots
- Verify stock reservations haven't consumed all available quantity

---

### **4. Lot Status is Not Active**

**Problem:**
- Lot status must be "Active" (`strLotStatus = 'Active'`)
- Lots with other statuses (e.g., "Inactive", "Hold") won't appear

**Code Reference:**
```2358:2358:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
{column: 'strLotStatus', value: 'Active', condition: 'eq', conjunction: 'and' }
```

**Solution:**
- Verify lot status is "Active" in Inventory → Lots
- Change lot status to "Active" if needed

---

### **5. Lot Condition is Excluded**

**Problem:**
- Lots with condition "Missing", "Swept", or "Skimmed" are excluded
- These conditions prevent lots from appearing

**Code Reference:**
```254:254:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGPickOpenInventoryLots.sql
AND ISNULL(Lot.strCondition, '') NOT IN ('Missing', 'Swept', 'Skimmed')
```

**Solution:**
- Verify lot condition is not "Missing", "Swept", or "Skimmed"
- Update lot condition if needed

---

### **6. Location/Sub-Location Mismatch**

**Problem:**
- Lot's `intSubLocationId` must match the pick lot header's sub-location
- Location mismatch prevents lots from appearing

**Code Reference:**
```2353:2353:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
{ column: 'intSubLocationId', value: intSubLocationId, condition: 'eq' },
```

**Solution:**
- Verify lot is in the correct warehouse/sub-location
- Ensure pick lot header has the correct sub-location selected

---

### **7. Origin/Country Mismatch**

**Problem:**
- Lot's origin (`intOriginId`) must match the pick lot header's country/origin
- Origin mismatch prevents lots from appearing

**Code Reference:**
```2354:2354:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
{ column: 'intOriginId', value: intCountryID, condition: 'eq', conjunction: 'and' },
```

**Solution:**
- Verify lot's origin matches the pick lot header's origin
- Check item's origin attribute matches

---

### **8. Item ID Mismatch**

**Problem:**
- Lot's `intItemId` must match the pick lot header's item
- Item mismatch prevents lots from appearing

**Code Reference:**
```2355:2355:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
{ column: 'intItemId', value: intItemId, condition: 'eq', conjunction: 'and' },
```

**Solution:**
- Verify lot's item matches the pick lot header's item
- Ensure correct item is selected in pick lot header

---

### **9. Lot Not Posted/Received**

**Problem:**
- Lot must be from a posted inventory receipt or adjustment
- Unposted lots won't appear

**Code Reference:**
```255:260:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGPickOpenInventoryLots.sql
AND ((Lot.intSourceTransactionTypeId = 4 AND Receipt.ysnPosted = 1)
    OR (Lot.intSourceTransactionTypeId IN (47, 4) AND InvAdj.ysnPosted = 1)
    OR (Lot.intSourceTransactionTypeId = 9 AND MW.intStatusId = 13)
    OR (Lot.intSourceTransactionTypeId IN (9,10) AND MW.intStatusId IS NULL)
    OR (Lot.intSourceTransactionTypeId IN (47, 4) AND T.ysnPosted = 1)
)
```

**Solution:**
- Post the inventory receipt that created the lot
- Verify receipt is posted (`ysnPosted = 1`)

---

### **10. Lot Quantity is Zero or Negative**

**Problem:**
- Lot's `dblQty` must be greater than 0
- Zero or negative quantity lots are excluded

**Code Reference:**
```253:253:i21_sqlscriptsWaMa/i21Database/dbo/Views/vyuLGPickOpenInventoryLots.sql
WHERE Lot.dblQty > 0
```

**Solution:**
- Verify lot has positive quantity
- Check lot quantity in Inventory → Lots

---

### **11. Warrant Status is Pledged (If Not Allowed)**

**Problem:**
- If company preference `ysnAllowPledgedLotsForPicking = false`, pledged lots are excluded
- Pledged lots won't appear unless the preference allows it

**Code Reference:**
```2375:2380:i21_logisticsEcom/i21_logisticsEcom/universal/packages/local/Logistics.Web/src/app/view/PickLotViewController.js
ysnAllowPledgedLotsForPicking = iRely.ModuleMgr.Logistics.getCompanyPreference('ysnAllowPledgedLotsForPicking');
if (!ysnAllowPledgedLotsForPicking) {
    filter1.push({
        column: 'strWarrantStatus', value: 'Pledged', condition: 'noteq', conjunction: 'and'
    });
}
```

**Solution:**
- Enable company preference `ysnAllowPledgedLotsForPicking` if needed
- Or release the lot from pledge status

---

### **12. Allocation Not Available**

**Problem:**
- Allocation must have available quantity (`dblAvailableAllocationQty > 0` or `dblAvailableInboundAllocationQty > 0`)
- Fully allocated/shipped allocations won't show lots

**Code Reference:**
```490:501:i21_logisticsWaMa/i21_logisticsEcom/server/iRely.Logistics.BusinessLayer/Implementation/PickLotBl.cs
if (intPurchaseSale == 1)
{
    Expression<Func<vyuLGShipmentOpenAllocationDetail, bool>> predicate = x => x.dblAvailableInboundAllocationQty > 0 && x.intShipmentType == intShipmentType;
    query = _db.GetQuery<vyuLGShipmentOpenAllocationDetail>().Filter(param, true)
    .Where(predicate);
    if (commodityPredicate != null) query = query.Where(commodityPredicate);
}
else
{
    Expression<Func<vyuLGShipmentOpenAllocationDetail, bool>> predicate = x => x.dblAvailableAllocationQty > 0 && x.intPUnitMeasureId == x.intSUnitMeasureId && x.intShipmentType == intShipmentType;
    query = _db.GetQuery<vyuLGShipmentOpenAllocationDetail>().Filter(param, true)
    .Where(predicate);
    if (commodityPredicate != null) query = query.Where(commodityPredicate);
}
```

**Solution:**
- Verify allocation has available quantity
- Check allocation hasn't been fully shipped/picked

---

## Required Conditions Summary

For lots to appear when **Source Type = Allocation**, ALL of the following must be true:

1. ✅ **Allocation selected** in Sales Order grid
2. ✅ **Contract Detail ID matches** - Lot's `intContractDetailId` = Allocation's `intPContractDetailId`
3. ✅ **Unpicked Quantity > 0** - `dblUnPickedQty > 0`
4. ✅ **Lot Status = Active** - `strLotStatus = 'Active'`
5. ✅ **Lot Condition** - Not "Missing", "Swept", or "Skimmed"
6. ✅ **Sub-Location matches** - Lot's `intSubLocationId` = Pick Lot header's `intSubLocationId`
7. ✅ **Origin matches** - Lot's `intOriginId` = Pick Lot header's `intCountryID`
8. ✅ **Item matches** - Lot's `intItemId` = Pick Lot header's `intItemId`
9. ✅ **Lot posted** - Receipt/Adjustment that created the lot is posted
10. ✅ **Lot Quantity > 0** - `dblQty > 0`
11. ✅ **Warrant Status** - Not "Pledged" (unless `ysnAllowPledgedLotsForPicking = true`)
12. ✅ **Allocation available** - Allocation has available quantity

---

## Diagnostic Queries

### **Check Lots Matching Allocation Contract:**

```sql
SELECT 
    Lot.intLotId,
    Lot.strLotNumber,
    Lot.dblQty,
    Lot.intLotStatusId,
    LotStatus.strSecondaryStatus AS LotStatus,
    Lot.strCondition,
    Lot.intSubLocationId,
    Lot.intItemId,
    Item.strItemNo,
    CTDetail.intContractDetailId,
    CTHeader.strContractNumber + '/' + CAST(CTDetail.intContractSeq AS VARCHAR) AS ContractNumber,
    Receipt.ysnPosted AS ReceiptPosted,
    -- Calculate unpicked quantity
    CASE WHEN Lot.intWarrantStatus = 2 AND ISNULL(CP.ysnAllowPledgedLotsForPicking, 0) = 0 THEN
        CASE WHEN Lot.dblReleasedQty > 0.0 THEN 
            Lot.dblReleasedQty - ISNULL(PC.dblPickedContainerQty, 0)
        ELSE 0.0 END
    ELSE
        CASE WHEN Lot.dblQty > 0.0 THEN 
            Lot.dblQty - IsNull(SR.dblReservedQty, 0) - ISNULL(PC.dblPickedContainerQty, 0)
        ELSE 0.0 END
    END AS dblUnPickedQty
FROM tblICLot Lot
LEFT JOIN tblICLotStatus LotStatus ON LotStatus.intLotStatusId = Lot.intLotStatusId
LEFT JOIN tblICItem Item ON Item.intItemId = Lot.intItemId
LEFT JOIN tblICInventoryReceiptItemLot ReceiptLot ON ReceiptLot.intLotId = ISNULL(Lot.intSplitFromLotId, Lot.intLotId)
LEFT JOIN tblICInventoryReceiptItem ReceiptItem ON ReceiptItem.intInventoryReceiptItemId = ReceiptLot.intInventoryReceiptItemId
LEFT JOIN tblICInventoryReceipt Receipt ON Receipt.intInventoryReceiptId = ReceiptItem.intInventoryReceiptId
LEFT JOIN tblCTContractDetail CTDetail ON CTDetail.intContractDetailId = ISNULL(ReceiptItem.intLineNo, Lot.intContractDetailId)
LEFT JOIN tblCTContractHeader CTHeader ON CTHeader.intContractHeaderId = CTDetail.intContractHeaderId
LEFT JOIN tblICCommodityAttribute CA ON CA.intCommodityAttributeId = Item.intOriginId
LEFT JOIN tblSMCountry CP ON CP.intCountryID = CA.intCountryID
OUTER APPLY (SELECT dblReservedQty = SUM(SR.dblQty) from tblICStockReservation SR
            WHERE SR.intLotId = Lot.intLotId AND SR.ysnPosted <> 1) SR
OUTER APPLY (SELECT dblPickedContainerQty = SUM(PLC.dblLotPickedQty)
            FROM tblLGPickLotDetail PLC 
            LEFT JOIN tblLGPickLotHeader PLH ON PLC.intPickLotHeaderId = PLH.intPickLotHeaderId 
            WHERE PLC.intContainerId = ReceiptItem.intContainerId AND PLH.intType = 2) PC
CROSS APPLY tblLGCompanyPreference CP
WHERE Lot.dblQty > 0 
    AND ISNULL(Lot.strCondition, '') NOT IN ('Missing', 'Swept', 'Skimmed')
    AND CTDetail.intContractDetailId = @intPContractDetailId  -- Your allocation's purchase contract detail ID
    AND Lot.intSubLocationId = @intSubLocationId  -- Your pick lot sub-location
    AND CA.intCountryID = @intCountryID  -- Your pick lot origin
    AND Lot.intItemId = @intItemId  -- Your pick lot item
ORDER BY Lot.strLotNumber
```

### **Check Allocation Details:**

```sql
SELECT 
    AD.intAllocationDetailId,
    AD.intPContractDetailId,
    AD.dblPAllocatedQty,
    AD.dblSAllocatedQty,
    AD.dblPAllocatedQty - ISNULL(PL.dblLotPickedQty, 0) AS dblAvailableAllocationQty,
    PCH.strContractNumber + '/' + CAST(PCD.intContractSeq AS VARCHAR) AS PurchaseContract,
    SCH.strContractNumber + '/' + CAST(SCD.intContractSeq AS VARCHAR) AS SalesContract
FROM tblLGAllocationDetail AD
JOIN tblCTContractDetail PCD ON PCD.intContractDetailId = AD.intPContractDetailId
JOIN tblCTContractHeader PCH ON PCH.intContractHeaderId = PCD.intContractHeaderId
JOIN tblCTContractDetail SCD ON SCD.intContractDetailId = AD.intSContractDetailId
JOIN tblCTContractHeader SCH ON SCH.intContractHeaderId = SCD.intContractHeaderId
OUTER APPLY (
    SELECT dblLotPickedQty = SUM(PLD.dblLotPickedQty) 
    FROM tblLGPickLotDetail PLD
    JOIN tblLGPickLotHeader PLH ON PLH.intPickLotHeaderId = PLD.intPickLotHeaderId
    WHERE PLD.intAllocationDetailId = AD.intAllocationDetailId
        AND ISNULL(PLH.ysnCancelled, 0) = 0
) PL
WHERE AD.dblPAllocatedQty - ISNULL(PL.dblLotPickedQty, 0) > 0
ORDER BY AD.intAllocationDetailId
```

---

## Solutions Checklist

### **Step 1: Verify Allocation Selection**
- [ ] Select an allocation in the Sales Order grid
- [ ] Verify allocation has available quantity
- [ ] Check allocation is not fully shipped/picked

### **Step 2: Verify Lot Data**
- [ ] Lot is linked to the correct purchase contract detail
- [ ] Lot has positive quantity (`dblQty > 0`)
- [ ] Lot status is "Active"
- [ ] Lot condition is not "Missing", "Swept", or "Skimmed"
- [ ] Lot has unpicked quantity > 0

### **Step 3: Verify Pick Lot Header**
- [ ] Sub-Location matches lot's sub-location
- [ ] Origin/Country matches lot's origin
- [ ] Item matches lot's item
- [ ] Weight UOM is correct (if applicable)

### **Step 4: Verify Receipt Status**
- [ ] Inventory receipt is posted
- [ ] Lot was created from a posted receipt
- [ ] Receipt item links to correct contract detail

### **Step 5: Check Warrant Status**
- [ ] Lot is not pledged (unless preference allows)
- [ ] Or enable `ysnAllowPledgedLotsForPicking` preference

---

## Common Scenarios

### **Scenario 1: Lots Not Linked to Contract**

**Problem:** Lots were received without linking to a purchase contract detail.

**Solution:**
- Update `tblICInventoryReceiptItem.intLineNo` to point to the correct contract detail ID
- Or re-receive the lots with the correct contract detail

---

### **Scenario 2: All Quantity Already Picked**

**Problem:** All lot quantity has been picked in other pick lots.

**Solution:**
- Check other pick lots for the same lot
- Verify if quantity can be adjusted
- Create new receipt if needed

---

### **Scenario 3: Location Mismatch**

**Problem:** Lot is in a different warehouse/sub-location than the pick lot header.

**Solution:**
- Transfer lot to correct sub-location
- Or change pick lot header's sub-location to match lot

---

### **Scenario 4: Contract Detail Not Matching**

**Problem:** Allocation's purchase contract detail doesn't match lot's contract detail.

**Solution:**
- Verify allocation is linked to correct purchase contract
- Verify lot was received against correct purchase contract
- Update lot's contract detail link if needed

---

## Summary

**Lots won't appear when Source Type = Allocation if:**

1. No allocation is selected
2. Contract detail ID doesn't match
3. Unpicked quantity is zero or negative
4. Lot status is not "Active"
5. Lot condition is excluded ("Missing", "Swept", "Skimmed")
6. Location/sub-location doesn't match
7. Origin/country doesn't match
8. Item doesn't match
9. Lot is not posted/received
10. Lot quantity is zero or negative
11. Warrant status is "Pledged" (if not allowed)
12. Allocation has no available quantity

**To resolve:**
- Verify all filtering conditions are met
- Check lot data matches pick lot header requirements
- Ensure allocation is selected and has available quantity
- Verify lot is linked to correct purchase contract detail

---

*This document explains why lots may not appear in Pick Lot when source type is allocation and provides solutions for each scenario.*


