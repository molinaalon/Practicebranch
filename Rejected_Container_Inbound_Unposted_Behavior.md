# Rejected Container in Unposted Inbound Shipment - Behavior

## Summary

When a container is rejected in an **unposted inbound shipment**, the rejected container quantity **does NOT immediately revert back to the contract scheduled quantity**. However, when the shipment is **posted**, the rejected container is **excluded from posting**, which effectively returns that quantity to the contract's available scheduled quantity.

---

## Scenario

- **Inbound Shipment:** Not posted (`ysnPosted = 0`)
- **Total Containers:** 5
- **Rejected Containers:** 1
- **Question:** Will the rejected container revert back to contract?

---

## Answer: **Not Immediately, But When Posted**

### **Before Posting (Unposted State):**

**What Happens:**
1. Container is marked as rejected (`ysnRejected = 1` in `tblLGLoadContainer`)
2. **Contract scheduled quantity is NOT updated** (remains unchanged)
3. The rejected container is still visible in the shipment but marked as rejected

**Code Reference:**
```107:115:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGRejectContainer.sql
/* Impact Scheduled Qty only if LS is posted already*/
IF (@ysnPosted = 1)
    EXEC uspCTUpdateScheduleQuantityUsingUOM
                @intContractDetailId	= @intContractDetailId,
                @dblQuantityToUpdate	= @dblContainerLinkQty,
                @intUserId				= @intEntityUserId,
                @intExternalId			= @intLoadDetailId,
                @strScreenName			= @strScreenName,
                @intSourceItemUOMId		= @intLoadDetailItemUOMId
```

**Key Point:** The comment explicitly states **"Impact Scheduled Qty only if LS is posted already"**. Since the shipment is not posted, the contract scheduled quantity is **NOT updated** when rejecting.

---

### **When Posting (After Rejection):**

**What Happens:**
1. **Rejected containers are EXCLUDED** from posting calculations
2. Only **4 containers** (non-rejected) are posted
3. Contract scheduled quantity is updated based on **4 containers only**
4. The rejected container's quantity effectively "reverts" back to contract availability

**Code Reference:**
```366:368:i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGPostInTransitCosting.sql
LEFT JOIN tblLGLoadContainer LC ON LC.intLoadId = L.intLoadId AND ISNULL(LC.ysnRejected, 0) = 0
JOIN tblLGLoadDetailContainerLink LDCL ON LDCL.intLoadContainerId = LC.intLoadContainerId AND LDCL.intLoadDetailId = LD.intLoadDetailId
WHERE  LDC.intLoadId = @intLoadId AND LDC.intLoadDetailId = LD.intLoadDetailId) Container
```

**Key Point:** The `ISNULL(LC.ysnRejected, 0) = 0` condition ensures that **only non-rejected containers** are included in the posting process.

---

## Detailed Flow

### **Step 1: Container Rejection (Unposted)**

**Action:** User rejects 1 container out of 5

**Stored Procedure:** `uspLGRejectContainer`

**What It Does:**
1. Updates `tblLGLoadContainer.ysnRejected = 1` for the rejected container
2. Checks if shipment is posted (`@ysnPosted`)
3. **If NOT posted (`@ysnPosted = 0`):**
   - **Does NOT call `uspCTUpdateScheduleQuantityUsingUOM`**
   - Contract scheduled quantity remains unchanged
   - Container is marked as rejected but still "counts" in the shipment

**Result:**
- Container marked as rejected ✓
- Contract scheduled quantity: **NO CHANGE** ✗
- Shipment still shows 5 containers (1 rejected, 4 accepted)

---

### **Step 2: Posting the Shipment**

**Action:** User posts the inbound shipment

**Stored Procedure:** `uspLGPostInTransitCosting`

**What It Does:**
1. Builds items for posting from load details
2. **Excludes rejected containers** via: `ISNULL(LC.ysnRejected, 0) = 0`
3. Only processes **4 containers** (non-rejected)
4. Creates inventory transactions for 4 containers only
5. Updates contract scheduled quantity based on **4 containers only**

**Result:**
- Only 4 containers are posted ✓
- Contract scheduled quantity updated for 4 containers only ✓
- Rejected container's quantity is **NOT posted**, effectively returning it to contract availability ✓

---

## Contract Scheduled Quantity Behavior

### **Before Rejection:**
- Contract Scheduled Qty: 100 units
- Shipment Scheduled: 5 containers = 50 units
- Remaining Available: 50 units

### **After Rejection (Unposted):**
- Contract Scheduled Qty: **100 units** (unchanged)
- Shipment Scheduled: 5 containers (1 rejected, 4 accepted) = 50 units
- Remaining Available: **50 units** (unchanged)
- **Note:** The rejected container is still "reserved" in the shipment

### **After Posting:**
- Contract Scheduled Qty: **60 units** (updated - only 4 containers posted = 40 units)
- Shipment Posted: 4 containers = 40 units
- Remaining Available: **60 units** (rejected container's 10 units returned)

---

## Why This Design?

### **Business Logic:**

1. **Before Posting:**
   - The shipment is still "in progress"
   - Rejection might be temporary (could be unrejected)
   - Contract scheduled quantity should not change until shipment is finalized (posted)

2. **After Posting:**
   - Shipment is finalized
   - Rejected containers are permanently excluded
   - Contract scheduled quantity reflects actual received quantities

---

## Important Notes

### **1. Rejection Can Be Reversed (Before Posting):**

If you reject a container but then **unreject** it before posting:
- Container is marked as `ysnRejected = 0`
- Container is included in posting
- No impact on contract scheduled quantity (since it wasn't updated when rejected)

### **2. Rejection After Posting:**

If you reject a container **after** posting:
- Contract scheduled quantity **IS updated immediately**
- Creates reversal entries
- More complex process (requires unposting or creating reversal transactions)

### **3. Container Rejection vs. Load Rejection:**

- **Container Rejection:** Individual container within a shipment
- **Load Rejection:** Entire shipment is rejected
- Different procedures handle each scenario

---

## Summary Table

| State | Container Status | Contract Scheduled Qty Updated? | Containers Posted |
|-------|------------------|--------------------------------|-------------------|
| **Before Rejection** | 5 containers (all accepted) | N/A | N/A (not posted) |
| **After Rejection (Unposted)** | 1 rejected, 4 accepted | **NO** | N/A (not posted) |
| **After Posting** | 1 rejected, 4 accepted | **YES** (only 4 containers) | **4 containers only** |

---

## Key Takeaway

**For Unposted Inbound Shipments:**

- **Rejecting a container does NOT immediately revert the quantity back to contract**
- The rejected container is marked but still "counts" in the shipment
- **When you POST the shipment**, the rejected container is excluded
- **Only then** does the rejected container's quantity effectively return to contract availability
- Contract scheduled quantity is updated based on **accepted containers only**

**In your scenario:**
- 5 containers, 1 rejected (unposted)
- When posted: Only 4 containers will be posted
- The rejected container's quantity will be available again in the contract
- Contract scheduled quantity will reflect only the 4 accepted containers

---

*This document explains the behavior of container rejection in unposted inbound shipments and how it affects contract scheduled quantities.*


