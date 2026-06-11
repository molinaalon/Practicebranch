# GL Discount Configuration - Where to Configure

## Summary

The **GL Discount Account** can be configured in two main locations depending on the module:

1. **AR (Accounts Receivable) Company Preferences** - For sales discounts
2. **AP (Accounts Payable) Company Preferences** - For purchase discounts

---

## Configuration Locations

### **1. AR Company Preferences (Sales Discount)**

**Screen Location:**
- **Module:** Accounts Receivable (AR)
- **Screen:** Company Preferences
- **Field:** Discount Account (`intDiscountAccountId`)

**Navigation Path:**
1. Navigate to **Accounts Receivable** module
2. Go to **Setup** or **Administration**
3. Select **Company Preferences**
4. Find the **Discount Account** field
5. Select the appropriate GL Account

**Database Table:**
- **Table:** `tblARCompanyPreference`
- **Field:** `intDiscountAccountId` (INT, Foreign Key to `tblGLAccount.intAccountId`)

**Code Reference:**
```5:5:i21_sqlscriptsWaMa/i21Database/dbo/Tables/tblARCompanyPreference.sql
[intDiscountAccountId]						INT NULL,
```

**Foreign Key Constraint:**
```66:66:i21_sqlscriptsWaMa/i21Database/dbo/Tables/tblARCompanyPreference.sql
CONSTRAINT [FK_tblARCompanyPreference_tblGLAccount_intDiscountAccountId] FOREIGN KEY ([intDiscountAccountId]) REFERENCES [dbo].[tblGLAccount] ([intAccountId]),
```

---

### **2. AP Company Preferences (Purchase Discount)**

**Screen Location:**
- **Module:** Accounts Payable (AP)
- **Screen:** Company Preferences
- **Field:** Discount Account (`intDiscountAccountId`)

**Navigation Path:**
1. Navigate to **Accounts Payable** module
2. Go to **Setup** or **Administration**
3. Select **Company Preferences**
4. Find the **Discount Account** field
5. Select the appropriate GL Account

**Database Table:**
- **Table:** `tblAPCompanyPreference`
- **Field:** `intDiscountAccountId` (INT, Foreign Key to `tblGLAccount.intAccountId`)

**Code Reference:**
```6:6:i21_sqlscriptsWaMa/i21Database/dbo/Tables/tblAPCompanyPreference.sql
[intDiscountAccountId]          INT NULL,
```

---

## Account Category

### **Sales Discount Account Category:**

The discount account should typically be assigned to the **"Sales Discount"** account category.

**Account Category:**
- **Name:** `Sales Discount`
- **Table:** `tblGLAccountCategory`
- **Category ID:** Retrieved from `tblGLAccountCategory` where `strAccountCategory = 'Sales Discount'`

**Code Reference:**
```81:81:i21_sqlscriptsWaMa/Integration/dbo/Stored Procedures/uspARImportDefaultGLAccounts.sql
SET @AccountCategory ='Sales Discount' -- enter the Category
```

---

## How It's Used

### **AR Discount Account Usage:**

The discount account is used when:
1. **Customer payments** include early payment discounts
2. **Sales invoices** have discount terms applied
3. **Payment processing** calculates discount amounts
4. **GL entries** are created for discount transactions

### **AP Discount Account Usage:**

The discount account is used when:
1. **Vendor payments** include early payment discounts
2. **Purchase vouchers** have discount terms applied
3. **Payment processing** calculates discount amounts
4. **GL entries** are created for discount transactions

---

## Database Structure

### **tblARCompanyPreference:**
```sql
CREATE TABLE [dbo].[tblARCompanyPreference]
(
    [intCompanyPreferenceId] INT NOT NULL PRIMARY KEY IDENTITY, 
    [intARAccountId] INT NULL, 
    [intDiscountAccountId] INT NULL,  -- Sales Discount Account
    [intWriteOffAccountId] INT NULL,
    [intInterestIncomeAccountId] INT NULL,
    -- ... other fields ...
    CONSTRAINT [FK_tblARCompanyPreference_tblGLAccount_intDiscountAccountId] 
        FOREIGN KEY ([intDiscountAccountId]) 
        REFERENCES [dbo].[tblGLAccount] ([intAccountId])
)
```

### **tblAPCompanyPreference:**
```sql
CREATE TABLE [dbo].[tblAPCompanyPreference]
(
    [intCompanyPreferenceId] INT IDENTITY (1, 1) NOT NULL,
    [intDefaultAccountId] INT NULL,
    [intWithholdAccountId] INT NULL,
    [intDiscountAccountId] INT NULL,  -- Purchase Discount Account
    [intInterestAccountId] INT NULL,
    -- ... other fields ...
)
```

---

## Configuration Steps

### **Step 1: Verify GL Account Exists**

1. Navigate to **General Ledger → Accounts**
2. Ensure the discount account exists
3. Verify it has the correct account category:
   - **AR:** "Sales Discount"
   - **AP:** "Purchase Discount" (or appropriate expense category)

### **Step 2: Configure AR Discount Account**

1. Navigate to **Accounts Receivable → Setup → Company Preferences**
2. Find the **Discount Account** field
3. Select the GL account from the dropdown
4. Save the preferences

### **Step 3: Configure AP Discount Account**

1. Navigate to **Accounts Payable → Setup → Company Preferences**
2. Find the **Discount Account** field
3. Select the GL account from the dropdown
4. Save the preferences

---

## Related Account Categories

### **AR Company Preferences Accounts:**

- **AR Account** (`intARAccountId`) - Accounts Receivable account
- **Discount Account** (`intDiscountAccountId`) - Sales Discount account
- **Write-Off Account** (`intWriteOffAccountId`) - Write-Off account
- **Interest Income Account** (`intInterestIncomeAccountId`) - Interest Income account
- **Service Charge Account** (`intServiceChargeAccountId`) - Service Charge account

### **AP Company Preferences Accounts:**

- **Default Account** (`intDefaultAccountId`) - Default AP account
- **Discount Account** (`intDiscountAccountId`) - Purchase Discount account
- **Withhold Account** (`intWithholdAccountId`) - Withholding account
- **Interest Account** (`intInterestAccountId`) - Interest account

---

## Account Category Assignment

### **Sales Discount Account Category:**

When setting up the discount account, ensure it's assigned to the **"Sales Discount"** account category:

**From Integration Script:**
```79:92:i21_sqlscriptsWaMa/Integration/dbo/Stored Procedures/uspARImportDefaultGLAccounts.sql
--SETUP AR DISCOUNT ACCOUNT
SET @Primarycode = (select SUBSTRING(@AR_Discount, 1, CHARINDEX('.', @AR_Discount)-1))-- enter Primary code here
SET @AccountCategory ='Sales Discount' -- enter the Category
UPDATE A
SET A.intAccountCategoryId = ( SELECT intAccountCategoryId
FROM tblGLAccountCategory
WHERE strAccountCategory = @AccountCategory)
FROM tblGLAccountSegment A
INNER JOIN tblGLAccountSegmentMapping B ON A.intAccountSegmentId = B.intAccountSegmentId
INNER JOIN tblGLAccount C ON C.intAccountId = B.intAccountId
WHERE A.strCode = @Primarycode
AND A.intAccountStructureId IN( SELECT intAccountStructureId
FROM tblGLAccountStructure
WHERE strType = 'Primary' )
```

---

## Verification

### **Check Current Configuration:**

**Query AR Discount Account:**
```sql
SELECT 
    ACP.intDiscountAccountId,
    GA.strAccountId,
    GA.strDescription,
    GAC.strAccountCategory
FROM tblARCompanyPreference ACP
LEFT JOIN tblGLAccount GA ON GA.intAccountId = ACP.intDiscountAccountId
LEFT JOIN tblGLAccountSegmentMapping GASM ON GASM.intAccountId = GA.intAccountId
LEFT JOIN tblGLAccountSegment GAS ON GAS.intAccountSegmentId = GASM.intAccountSegmentId
LEFT JOIN tblGLAccountCategory GAC ON GAC.intAccountCategoryId = GAS.intAccountCategoryId
```

**Query AP Discount Account:**
```sql
SELECT 
    APCP.intDiscountAccountId,
    GA.strAccountId,
    GA.strDescription
FROM tblAPCompanyPreference APCP
LEFT JOIN tblGLAccount GA ON GA.intAccountId = APCP.intDiscountAccountId
```

---

## Summary

**GL Discount Account Configuration:**

1. **AR (Sales Discount):**
   - **Location:** Accounts Receivable → Setup → Company Preferences
   - **Field:** Discount Account
   - **Table:** `tblARCompanyPreference.intDiscountAccountId`
   - **Account Category:** "Sales Discount"

2. **AP (Purchase Discount):**
   - **Location:** Accounts Payable → Setup → Company Preferences
   - **Field:** Discount Account
   - **Table:** `tblAPCompanyPreference.intDiscountAccountId`
   - **Account Category:** Appropriate expense category

**Important Notes:**
- The discount account must exist in `tblGLAccount` before it can be assigned
- The account should have the appropriate account category assigned
- Changes to company preferences affect all transactions going forward
- Verify the account is active and properly configured

---

*This document explains where to configure the GL discount account in both AR and AP modules.*


