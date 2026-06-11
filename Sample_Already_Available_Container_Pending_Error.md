# "Sample is already available for the following container" Error - Causes and Solutions

## Summary

The error message **"Sample is already available for the following container: '1' has status 'Pending', '2' has status 'Pending', '3' has status 'Pending'"** occurs when attempting to create samples for containers that already have samples with a **"Pending"** status in the Quality Management (QM) system.

---

## Root Cause

This error is triggered when:

1. **Containers already have samples** in the `tblQMSample` table
2. **Sample status is "Pending"** (`intSampleStatusId = 1` or `strStatus = 'Pending'`)
3. **Attempting to create new samples** for the same containers
4. **System prevents duplicate pending samples** for the same container

---

## When This Error Occurs

### **Common Scenarios:**

1. **Creating samples from Load Shipment screen:**
   - User tries to create samples for containers that already have pending samples
   - System validates existing samples before allowing new sample creation

2. **Sample import process:**
   - Importing sample data for containers that already have pending samples
   - Validation checks prevent duplicate pending samples

3. **Bulk sample creation:**
   - Creating multiple samples at once for containers
   - Some containers already have pending samples

---

## Technical Details

### **Sample Status Values:**

The system uses `intSampleStatusId` in `tblQMSample`:
- **1 = Pending** (or "Received")
- **2 = In Progress**
- **3 = Approved**
- **4 = Rejected**

### **Container Sample Validation:**

The system checks for existing samples using:
- `strContainerNumber` - Container number
- `intLoadContainerId` - Load container ID
- `intLoadDetailContainerLinkId` - Load detail container link ID
- `intSampleStatusId` - Sample status

### **Validation Logic:**

```sql
-- Example validation check (conceptual)
SELECT COUNT(*) 
FROM tblQMSample S
WHERE S.strContainerNumber = @strContainerNumber
  AND S.intSampleStatusId = 1  -- Pending status
  AND S.intTypeId = 1          -- Active samples
```

If this query returns a count > 0, the system prevents creating a new sample.

---

## Why This Validation Exists

### **Business Reasons:**

1. **Prevents duplicate samples:**
   - Ensures one pending sample per container at a time
   - Maintains data integrity

2. **Quality control workflow:**
   - Samples must be processed (approved/rejected) before new samples can be created
   - Prevents confusion from multiple pending samples

3. **Audit trail:**
   - Maintains clear sample history
   - Tracks sample lifecycle properly

---

## Solutions

### **Solution 1: Complete Existing Pending Samples**

**Steps:**
1. Navigate to **Quality Management → Samples**
2. Find samples with status **"Pending"** for the affected containers
3. **Approve or Reject** the pending samples
4. Once processed, you can create new samples

**Note:** After approving/rejecting, the sample status changes from "Pending" to "Approved" (3) or "Rejected" (4), allowing new samples to be created.

---

### **Solution 2: Delete Pending Samples (If Allowed)**

**Steps:**
1. Navigate to **Quality Management → Samples**
2. Find and **delete** the pending samples for the affected containers
3. Ensure you have proper permissions to delete samples
4. Create new samples after deletion

**Warning:** Only delete if the pending samples are incorrect or no longer needed. This may affect audit trails.

---

### **Solution 3: Check Sample Status in Database**

**Query to find pending samples:**
```sql
SELECT 
    S.intSampleId,
    S.strSampleNumber,
    S.strContainerNumber,
    SS.strStatus AS SampleStatus,
    S.intSampleStatusId,
    S.dtmCreated
FROM tblQMSample S
JOIN tblQMSampleStatus SS ON SS.intSampleStatusId = S.intSampleStatusId
WHERE S.strContainerNumber IN ('1', '2', '3')  -- Your container numbers
  AND S.intSampleStatusId = 1  -- Pending status
  AND S.intTypeId = 1          -- Active samples
ORDER BY S.dtmCreated DESC
```

**To update sample status (if needed):**
```sql
-- Approve pending samples (use with caution)
UPDATE tblQMSample
SET intSampleStatusId = 3  -- Approved
WHERE strContainerNumber IN ('1', '2', '3')
  AND intSampleStatusId = 1  -- Pending
  AND intTypeId = 1
```

---

### **Solution 4: Use Different Container Numbers**

If the containers are not yet linked to samples:
1. Use different container numbers for new samples
2. Or update the container numbers in the Load Shipment

---

## Prevention

### **Best Practices:**

1. **Process samples promptly:**
   - Approve or reject pending samples before creating new ones
   - Don't leave samples in "Pending" status indefinitely

2. **Check before creating:**
   - Verify container sample status before bulk creation
   - Use the Quality Management screen to review existing samples

3. **Workflow management:**
   - Establish clear sample approval workflows
   - Train users on sample status management

---

## Related Database Tables

### **tblQMSample:**
- `intSampleId` - Sample ID
- `strSampleNumber` - Sample number
- `strContainerNumber` - Container number
- `intLoadContainerId` - Load container ID
- `intLoadDetailContainerLinkId` - Load detail container link ID
- `intSampleStatusId` - Sample status ID (1 = Pending)
- `intTypeId` - Type ID (1 = Active)

### **tblQMSampleStatus:**
- `intSampleStatusId` - Status ID
- `strStatus` - Status name ("Pending", "Approved", "Rejected", etc.)

### **tblLGLoadContainer:**
- `intLoadContainerId` - Load container ID
- `strContainerNumber` - Container number
- `intLoadId` - Load ID

---

## Error Message Format

The error message format is:
```
"Sample is already available for the following container: 
'[ContainerNumber1]' has status '[Status]', 
'[ContainerNumber2]' has status '[Status]', 
'[ContainerNumber3]' has status '[Status]'"
```

Where:
- `[ContainerNumber]` = The container number (e.g., '1', '2', '3')
- `[Status]` = The sample status (e.g., 'Pending')

---

## Summary

**The error occurs because:**
- Containers already have samples with "Pending" status
- System prevents creating duplicate pending samples
- Existing samples must be processed (approved/rejected) first

**To resolve:**
1. Approve or reject existing pending samples
2. Delete pending samples (if allowed and appropriate)
3. Check database for pending samples and update status if needed
4. Use different container numbers if applicable

**To prevent:**
- Process samples promptly
- Check sample status before creating new ones
- Follow proper sample workflow management

---

*This document explains the causes and solutions for the "Sample is already available for the following container" error when containers have pending samples.*


