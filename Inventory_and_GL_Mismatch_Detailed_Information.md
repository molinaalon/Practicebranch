# Inventory and GL Mismatch - Detailed Information

## Overview

**Inventory and GL Mismatch** occurs when the inventory transaction amounts in the Inventory Control (IC) module do not match the corresponding General Ledger (GL) entries. This is a critical validation that ensures accounting integrity between inventory transactions and their GL postings.

---

## What is Inventory and GL Mismatch?

### Definition

A mismatch occurs when:
- **Inventory Amount** (from `tblICInventoryTransaction`) ≠ **GL Amount** (from `tblGLDetail`)

### Calculation

**Inventory Amount:**
```sql
ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2)
```

**GL Amount:**
```sql
SUM(ROUND(dblDebit - dblCredit, 2))
```

**Difference:**
```
Difference = Inventory Amount - GL Amount
```

### When It's Detected

Mismatches are detected during:
1. **Posting** inventory transactions
2. **Unposting** inventory transactions
3. **Validation** processes
4. **Reconciliation** reports

---

## Key Stored Procedures

### 1. `uspICValidateICAmountVsGLAmount`

**Purpose:** Validates inventory amounts against GL amounts for specific transactions or date ranges.

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICValidateICAmountVsGLAmount.sql`

**Parameters:**
```sql
@strTransactionId AS NVARCHAR(50) = NULL      -- Specific transaction ID
@strTransactionType AS NVARCHAR(500) = NULL    -- Transaction type filter
@dtmDateFrom AS DATETIME = NULL                -- Start date
@dtmDateTo AS DATETIME = NULL                  -- End date
@ysnThrowError AS BIT = 0                       -- Throw error if mismatch found
@GLEntries RecapTableType READONLY             -- GL entries to validate
@ysnPost AS BIT = NULL                          -- Post/Unpost flag
```

**Functionality:**
1. Compares inventory transaction amounts with GL detail amounts
2. Groups by transaction type and account
3. Calculates differences
4. Throws errors if mismatch exceeds threshold (default: 0.05)
5. Returns comparison results if `@ysnThrowError = 0`

**Error Codes:**
- **80232:** Inventory and GL mismatch in {Transaction Id}. Discrepancy of {#,##0.00} in {Item Description} does not match with {GL Account Description}. Cannot {Post|Unpost}.
- **80233:** Inventory and GL mismatch for {Transaction Id}. Discrepancy of {#,##0.00} is found for {Transaction Type}.

**Threshold:**
- Default threshold: **0.05** (5 cents)
- If difference ≤ threshold, mismatch is ignored
- If difference > threshold, error is thrown (if `@ysnThrowError = 1`)

---

### 2. `uspICCompareValuationVsGL`

**Purpose:** Compares overall inventory valuation with GL balances for a specific date.

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICCompareValuationVsGL.sql`

**Parameters:**
```sql
@dtmAsOfDate AS DATETIME = NULL                -- As of date for comparison
@resultAsHTML AS NVARCHAR(MAX) OUTPUT          -- HTML result output
```

**Functionality:**
1. Calculates total inventory valuation by transaction type from `tblICInventoryTransaction`
2. Calculates total GL balances from `tblGLDetail` for Inventory accounts
3. Compares amounts by transaction type
4. Returns HTML report if mismatches found
5. Excludes 'Consume', 'Produce', and 'Inventory Adjustment - Opening Inventory' from detailed comparison

**Account Categories Checked:**
- 'Inventory'
- 'Inventory In-Transit'

**Output:**
- HTML table showing:
  - Transaction Type
  - IC Amount
  - GL Amount
  - Difference

---

### 3. `uspICFixICvsGLAmountDisrecpany`

**Purpose:** Fixes inventory and GL amount discrepancies.

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICFixICvsGLAmountDisrecpany.sql`

**Parameters:**
```sql
@dtmTargetOpenDate AS DATETIME                 -- Target date for correction entries
@strType AS NVARCHAR(500)                      -- Transaction type to fix
@intMonth AS INT = NULL                        -- Month filter
@intYear AS INT = NULL                         -- Year filter
```

**Functionality:**
1. Identifies discrepancies between IC and GL amounts
2. **If Fiscal Year Period (FYP) is Open:**
   - Updates existing GL entries to match IC amounts
   - Adjusts debit/credit amounts directly
3. **If Fiscal Year Period (FYP) is Closed:**
   - Creates new GL adjustment entries
   - Uses target open date for correction entries
   - Description: "Previous year inventory account out of balance correction"

**Correction Logic:**
- Updates Inventory account entries
- Updates offsetting account entries (non-Inventory accounts)
- Maintains double-entry bookkeeping

---

## How Mismatches Occur

### Common Causes

1. **Manual GL Entry Modifications:**
   - GL entries modified after posting
   - Incorrect amounts entered manually

2. **Transaction Posting Failures:**
   - Partial posting failures
   - Network/system interruptions during posting

3. **Data Corruption:**
   - Database inconsistencies
   - Referential integrity issues

4. **Rounding Differences:**
   - Currency conversion rounding
   - Quantity × Cost calculations

5. **Missing GL Entries:**
   - GL entries not created for inventory transactions
   - Deleted GL entries

6. **Incorrect Account Mapping:**
   - Wrong GL accounts assigned
   - Account category misclassification

7. **Transaction Type Issues:**
   - Special transaction types (Cost Adjustment, Storage Settlement)
   - In-transit transactions

---

## Detection Process

### During Posting/Unposting

**Flow:**
```
1. User posts/unposts inventory transaction
   ↓
2. System creates/updates GL entries
   ↓
3. System calls uspICValidateICAmountVsGLAmount
   ↓
4. Validation compares IC vs GL amounts
   ↓
5. If mismatch > threshold:
   - Transaction is rejected
   - Error message displayed
   - User cannot proceed
```

### Validation Logic

**Step 1: Get Inventory Amounts**
```sql
SELECT
    strTransactionType = ty.strName
    ,strTransactionId = t.strTransactionId
    ,strBatchId = t.strBatchId
    ,dblICAmount = SUM(ROUND(dbo.fnMultiply(t.dblQty, t.dblCost) + ISNULL(t.dblValue, 0), 2))
    ,intAccountId = dbo.fnGetItemGLAccount(t.intItemId, t.intItemLocationId, 'Inventory')
FROM tblICInventoryTransaction t
    INNER JOIN tblICInventoryTransactionType ty ON t.intTransactionTypeId = ty.intTransactionTypeId
    INNER JOIN @glTransactions gl ON t.strTransactionId = gl.strTransactionId AND t.strBatchId = gl.strBatchId
WHERE t.intInTransitSourceLocationId IS NULL
GROUP BY ty.strName, t.strTransactionId, t.strBatchId, intAccountId
```

**Step 2: Get GL Amounts**
```sql
SELECT
    strTransactionType = gd.strTransactionType
    ,dblGLAmount = SUM(ROUND(dblDebit - dblCredit, 2))
FROM tblGLDetail gd
    INNER JOIN tblGLAccount ga ON gd.intAccountId = ga.intAccountId
    INNER JOIN tblGLAccountSegmentMapping gs ON gs.intAccountId = ga.intAccountId
    INNER JOIN tblGLAccountSegment gm ON gm.intAccountSegmentId = gs.intAccountSegmentId
    INNER JOIN tblGLAccountCategory ac ON ac.intAccountCategoryId = gm.intAccountCategoryId
WHERE gd.strTransactionId = @strTransactionId
    AND gd.strBatchId = @strBatchId
    AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
    AND gd.ysnIsUnposted = 0
GROUP BY gd.strTransactionType
```

**Step 3: Compare and Calculate Difference**
```sql
Difference = ISNULL(dblICAmount, 0) - ISNULL(dblGLAmount, 0)
```

**Step 4: Check Threshold**
```sql
IF ABS(@Variance) <= @Threshold  -- Default: 0.05
    SET @OverThresholdLimit = 1  -- Ignore mismatch
ELSE
    -- Throw error
```

---

## Error Messages

### Error 80232

**Message:**
```
Inventory and GL mismatch in {Transaction Id}. Discrepancy of {#,##0.00} in {Item Description} does not match with {GL Account Description}. Cannot {Post|Unpost}.
```

**When:** Specific transaction has mismatch with identifiable item and account

**Example:**
```
Inventory and GL mismatch in INV-001. Discrepancy of 150.00 in Cotton Grade A does not match with Inventory Account - Main Warehouse. Cannot Post.
```

---

### Error 80233

**Message:**
```
Inventory and GL mismatch for {Transaction Id}. Discrepancy of {#,##0.00} is found for {Transaction Type}.
```

**When:** Mismatch found but item/account details not available

**Example:**
```
Inventory and GL mismatch for INV-001. Discrepancy of 150.00 is found for Inventory Receipt.
```

---

## Fixing Mismatches

### Method 1: Automatic Fix (FYP Open)

**When:** Fiscal Year Period is still open

**Process:**
1. Run `uspICFixICvsGLAmountDisrecpany`
2. System updates existing GL entries
3. Adjusts debit/credit amounts to match IC amounts
4. No new entries created

**Code Logic:**
```sql
IF dbo.isOpenAccountingDate(@dtmDate) = 1
BEGIN
    -- Update existing GL entries
    UPDATE gd
    SET gd.dblDebit = CASE WHEN gd.dblDebit <> 0 
                           THEN gd.dblDebit + Debit.[Value] - Credit.[Value]
                           ELSE gd.dblDebit END
        ,gd.dblCredit = CASE WHEN gd.dblCredit <> 0 
                             THEN gd.dblCredit + Credit.[Value] - Debit.[Value]
                             ELSE gd.dblCredit END
    FROM tblGLDetail gd
    WHERE gd.strTransactionId = @strTransactionId
        AND gd.strBatchId = @strBatchId
        AND ac.strAccountCategory IN ('Inventory', 'Inventory In-Transit')
END
```

---

### Method 2: Adjustment Entries (FYP Closed)

**When:** Fiscal Year Period is closed

**Process:**
1. Run `uspICFixICvsGLAmountDisrecpany`
2. System creates new GL adjustment entries
3. Uses target open date for entries
4. Creates offsetting entries

**Adjustment Entry Details:**
- **Date:** Target open date (`@dtmTargetOpenDate`)
- **Description:** "Previous year inventory account out of balance correction"
- **Amount:** Difference amount
- **Accounts:** Inventory account and offsetting account

**Code Logic:**
```sql
ELSE  -- FYP is closed
BEGIN
    -- Create new adjustment entries
    INSERT INTO @GLEntries (
        dtmDate, strBatchId, intAccountId, dblDebit, dblCredit,
        strDescription, strTransactionId, ...
    )
    SELECT
        @dtmTargetOpenDate,
        gd.strBatchId,
        gd.intAccountId,
        Debit.[Value],  -- or Credit.[Value] for offsetting
        Credit.[Value], -- or Debit.[Value] for offsetting
        'Previous year inventory account out of balance correction',
        gd.strTransactionId,
        ...
    FROM tblGLDetail gd
    WHERE ...
END
```

---

## Prevention

### Best Practices

1. **Avoid Manual GL Modifications:**
   - Don't manually edit GL entries for inventory transactions
   - Use system-generated entries only

2. **Complete Posting Process:**
   - Ensure posting completes successfully
   - Don't interrupt posting operations

3. **Regular Reconciliation:**
   - Run `uspICCompareValuationVsGL` regularly
   - Monitor for discrepancies early

4. **Validate Before Closing Periods:**
   - Run validation before closing fiscal periods
   - Fix any discrepancies while FYP is open

5. **Proper Account Mapping:**
   - Ensure correct GL account assignments
   - Verify account categories are correct

6. **Transaction Integrity:**
   - Don't delete GL entries manually
   - Use system unposting functions

---

## Transaction Types Checked

### Included Transaction Types

1. **Inventory Receipt**
2. **Inventory Issue**
3. **Inventory Transfer**
4. **Inventory Adjustment**
5. **Cost Adjustment**
6. **Storage Settlement**
7. **Inventory Return**
8. **Other inventory transaction types**

### Excluded from Detailed Comparison

1. **Consume** - Combined with Produce
2. **Produce** - Combined with Consume
3. **Inventory Adjustment - Opening Inventory** - Excluded from validation

---

## Account Categories

### Inventory Accounts

- **'Inventory'** - Main inventory accounts
- **'Inventory In-Transit'** - In-transit inventory accounts

### Account Structure

**Primary Account Structure Only:**
- Validation checks only accounts in the **Primary** account structure
- Uses `tblGLAccountStructure.strType = 'Primary'`

---

## Reconciliation Reports

### Comparison Report

**Stored Procedure:** `uspICCompareValuationVsGL`

**Output Format:** HTML Table

**Columns:**
- Transaction Type
- IC Amount
- GL Amount
- Difference

**Example Output:**
```html
<h1>IC vs GL Result for Company Name</h1>
<table border="1">
    <tr>
        <th>Type</th>
        <th align="right">IC Amount</th>
        <th align="right">GL Amount</th>
        <th align="right">Difference</th>
    </tr>
    <tr>
        <td>Inventory Receipt</td>
        <td align="right">10,000.00</td>
        <td align="right">9,850.00</td>
        <td align="right">150.00</td>
    </tr>
</table>
```

---

## Technical Details

### Key Tables

| Table | Purpose |
|-------|---------|
| `tblICInventoryTransaction` | Inventory transaction details |
| `tblGLDetail` | General Ledger detail entries |
| `tblGLAccount` | GL account master |
| `tblGLAccountCategory` | Account category definitions |
| `tblICInventoryTransactionType` | Transaction type definitions |

### Key Functions

1. **`dbo.fnMultiply(t.dblQty, t.dblCost)`**
   - Multiplies quantity by cost
   - Handles null values

2. **`dbo.fnGetItemGLAccount(intItemId, intItemLocationId, 'Inventory')`**
   - Gets GL account for item/location
   - Returns account ID

3. **`dbo.fnGetDebit(@dblDiff)`**
   - Returns debit amount for difference
   - Handles positive/negative differences

4. **`dbo.fnGetCredit(@dblDiff)`**
   - Returns credit amount for difference
   - Handles positive/negative differences

5. **`dbo.isOpenAccountingDate(@dtmDate)`**
   - Checks if fiscal year period is open
   - Returns 1 if open, 0 if closed

---

## Workflow

### Detection Workflow

```
┌─────────────────────────────┐
│ User Posts/Unposts          │
│ Inventory Transaction       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ System Creates/Updates      │
│ GL Entries                  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Call uspICValidateICAmount  │
│ VsGLAmount                  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Calculate IC Amount         │
│ (Qty × Cost + Value)        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Calculate GL Amount         │
│ (Sum of Debit - Credit)     │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Calculate Difference        │
│ (IC Amount - GL Amount)     │
└──────────────┬──────────────┘
               │
               ▼
        ┌──────┴──────┐
        │             │
        ▼             ▼
┌──────────────┐ ┌──────────────┐
│ Difference   │ │ Difference   │
│ ≤ Threshold  │ │ > Threshold  │
│ (0.05)       │ │              │
└──────┬───────┘ └──────┬───────┘
       │                │
       ▼                ▼
┌──────────────┐ ┌──────────────┐
│ Allow        │ │ Throw Error  │
│ Transaction  │ │ (80232/80233)│
└──────────────┘ └──────────────┘
```

### Fix Workflow

```
┌─────────────────────────────┐
│ Run uspICFixICvsGLAmount    │
│ Disrecpany                  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Identify Discrepancies      │
│ (IC Amount ≠ GL Amount)     │
└──────────────┬──────────────┘
               │
               ▼
        ┌──────┴──────┐
        │             │
        ▼             ▼
┌──────────────┐ ┌──────────────┐
│ FYP Open?    │ │ FYP Closed?  │
│ (Yes)        │ │ (No)         │
└──────┬───────┘ └──────┬───────┘
       │                │
       ▼                ▼
┌──────────────┐ ┌──────────────┐
│ Update       │ │ Create New   │
│ Existing GL  │ │ Adjustment    │
│ Entries      │ │ Entries      │
└──────────────┘ └──────────────┘
```

---

## Summary

### Key Points

1. **Purpose:** Ensures inventory transaction amounts match GL entries

2. **Detection:** Automatic during posting/unposting via `uspICValidateICAmountVsGLAmount`

3. **Threshold:** Default 0.05 (5 cents) - differences below this are ignored

4. **Error Codes:**
   - **80232:** Specific transaction/item/account mismatch
   - **80233:** General transaction type mismatch

5. **Fixing:**
   - **FYP Open:** Update existing GL entries
   - **FYP Closed:** Create adjustment entries

6. **Prevention:**
   - Don't manually modify GL entries
   - Complete posting processes
   - Regular reconciliation

7. **Reconciliation:** Use `uspICCompareValuationVsGL` for overall comparison

---

## Code Locations

| Component | Location |
|-----------|----------|
| **Validation SP** | `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICValidateICAmountVsGLAmount.sql` |
| **Comparison SP** | `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICCompareValuationVsGL.sql` |
| **Fix SP** | `i21_sqlscriptsWaMa\i21Database\dbo\Stored Procedures\uspICFixICvsGLAmountDisrecpany.sql` |
| **Rebuild View** | `i21_sqlscriptsWaMa\i21Database\dbo\Views\vyuARSearchRebuild.sql` |

---

*This document provides comprehensive information about Inventory and GL Mismatch detection, validation, and resolution in the system.*


