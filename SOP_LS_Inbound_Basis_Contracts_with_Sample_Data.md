# Standard Operating Procedure: Inbound Load Shipment with Basis Pricing Contracts

**Document Version:** 1.0  
**Date:** September 23, 2025  
**Process Owner:** Logistics Operations  
**Review Frequency:** Quarterly  

## Table of Contents
1. [Overview](#overview)
2. [Basis Contract Fundamentals](#basis-contract-fundamentals)
3. [Sample Contract Setup](#sample-contract-setup)
4. [Complete Process Workflow with Sample Data](#complete-process-workflow-with-sample-data)
5. [Module Integration Impact with Examples](#module-integration-impact-with-examples)
6. [Sample GL Entries and Account Impact](#sample-gl-entries-and-account-impact)
7. [Validation Examples and Error Scenarios](#validation-examples-and-error-scenarios)
8. [Performance Metrics with Benchmarks](#performance-metrics-with-benchmarks)

## Overview

This SOP provides detailed procedures for processing **Inbound Load Shipments with Basis Pricing Contracts** (`intPricingTypeId = 2`). Basis contracts use futures market pricing plus a differential (basis) to determine final commodity pricing. This document includes comprehensive sample data and real-world examples to ensure accurate processing.

### Basis Pricing Formula
```
Final Price = Futures Market Price + Basis Differential
Example: $3.25/bu (Dec Corn) + $0.15/bu (Basis) = $3.40/bu (Final Price)
```

### Key System Characteristics
- **Contract Type:** Basis/Priced (`intPricingTypeId = 2`)
- **Pricing Dependency:** Requires futures market price + basis differential
- **Price Fixation:** Must be completed before final voucher processing
- **Risk Exposure:** Subject to basis risk and futures price volatility

## Basis Contract Fundamentals

### Essential Data Elements Required

#### **1. Contract Basis Configuration**
```sql
-- Sample: tblCTContractBasis Configuration
intContractBasisId: 1001
strContractBasis: "FOB Facility Premium"
strDescription: "Premium over Chicago December Corn futures"
ysnDefault: 1
intPositionId: 2 (Long Position)
ysnActive: 1
```

#### **2. Futures Market Linkage**
```sql
-- Sample: Futures Market Setup
intFutureMarketId: 5 (Chicago Board of Trade)
intFutureMonthId: 12 (December Contract)
strCommodityCode: "C" (Corn)
dblTickSize: 0.25 (Quarter cent per bushel)
```

#### **3. Basis Component Structure**
```sql
-- Sample: BasisComponent Table Type Data
intContractDetailId: 25001
strCostMethod: "Basis Differential"
dblRate: 0.15 (15 cents per bushel premium)
intCurrencyId: 1 (USD)
ysnPrice: 1 (Price Component)
ysnMTM: 1 (Mark-to-Market)
```

## Sample Contract Setup

### **Sample Purchase Contract: PC-2025-001**

#### **Contract Header Information**
```
Contract Number: PC-2025-001
Vendor: Midwest Grain Co. (Entity ID: 1025)
Contract Type: Purchase Basis Contract
Status: Active
Created Date: 2025-09-01
Delivery Period: 2025-10-01 to 2025-12-31
```

#### **Contract Detail Specifications**
```sql
-- tblCTContractDetail Sample Record
intContractDetailId: 25001
intContractHeaderId: 5001
intContractSeq: 1
intItemId: 101 (Corn #2 Yellow)
dblQuantity: 50000.00 (bushels)
intItemUOMId: 15 (Bushels)
intPricingTypeId: 2 (Basis Contract)
dblBasis: 0.15 (15 cents premium)
intFutureMarketId: 5 (CBOT)
intFutureMonthId: 12 (December)
intBasisUOMId: 15 (Cents per Bushel)
dtmStartDate: 2025-10-01
dtmEndDate: 2025-12-31
intCompanyLocationId: 200 (Main Elevator)
```

#### **Pricing Configuration**
```sql
-- Contract Pricing Setup
Base Futures Contract: December 2025 Corn (CZ25)
Current Futures Price: $3.25/bushel
Basis Differential: +$0.15/bushel (Premium)
Current Indicative Price: $3.40/bushel
Price Fixation Status: Not Fixed (Available for Pricing)
```

### **Sample Vendor and Location Setup**
```sql
-- Vendor Information
Vendor Entity ID: 1025
Vendor Name: "Midwest Grain Co."
Vendor Code: "MWG001"
Payment Terms: Net 30 Days
Currency: USD (ID: 1)
Tax ID: 12-3456789

-- Delivery Location
Company Location ID: 200
Location Name: "Main Elevator - Decatur"
Address: "1500 Grain Rd, Decatur, IL 62521"
Storage Capacity: 2,500,000 bushels
Active Status: Yes
```

## Complete Process Workflow with Sample Data

### **PHASE 1: Price Fixation Process**

#### **Step 1: Monitor Futures Market**
```
Date: 2025-09-15
Time: 10:30 AM CT
December Corn Futures: $3.28/bushel (Up $0.03 from yesterday)
Basis Level: +$0.15/bushel (Unchanged)
Indicative Price: $3.43/bushel
```

#### **Step 2: Execute Price Fixation**
```sql
-- Price Fixation Record Creation
INSERT INTO tblCTPriceFixation VALUES (
    intPriceFixationId: 3001,
    intContractDetailId: 25001,
    dtmFixationDate: '2025-09-15',
    dblTotalLots: 50000.00,
    dblLotsFixed: 0.00,
    strFixationStatus: 'Open'
)

-- Price Fixation Detail
INSERT INTO tblCTPriceFixationDetail VALUES (
    intPriceFixationDetailId: 30001,
    intPriceFixationId: 3001,
    dtmPricingDate: '2025-09-15 10:30:00',
    dblQuantityPriced: 50000.00,
    dblFuturesPrice: 3.28,
    dblBasisPrice: 0.15,
    dblFinalPrice: 3.43,
    intPricedBy: 1025 (User ID),
    strPricingMethod: 'Market Order'
)
```

#### **Pricing Calculation Example**
```
Quantity to Price: 50,000 bushels
Futures Price: $3.28/bushel  
Basis Differential: +$0.15/bushel
Final Price: $3.28 + $0.15 = $3.43/bushel
Total Contract Value: 50,000 × $3.43 = $171,500.00
```

### **PHASE 2: Load Schedule Creation**

#### **Step 3: Create Inbound Load Schedule**
```sql
-- Load Schedule Header (tblLGLoad)
INSERT INTO tblLGLoad VALUES (
    intLoadId: 7001,
    strLoadNumber: 'LS-IN-2025-0347',
    intPurchaseSale: 1, -- Inbound
    intShipmentType: 1, -- Inbound Shipment  
    intEntityId: 1025, -- Midwest Grain Co.
    dtmScheduledDate: '2025-09-20',
    intShipmentStatus: 1, -- Scheduled
    intCompanyLocationId: 200, -- Main Elevator
    intFreightTermId: 1, -- FOB Origin
    strComments: 'Contract PC-2025-001 - 50k bu corn basis shipment'
)

-- Load Schedule Detail (tblLGLoadDetail)  
INSERT INTO tblLGLoadDetail VALUES (
    intLoadDetailId: 70001,
    intLoadId: 7001,
    intItemId: 101, -- Corn #2 Yellow
    dblQuantity: 50000.00,
    intItemUOMId: 15, -- Bushels
    intPContractDetailId: 25001, -- Link to Contract
    dblUnitPrice: 3.43, -- Fixed Price
    dblAmount: 171500.00, -- Extended Amount
    intPCompanyLocationId: 200 -- Destination
)
```

#### **Transportation Assignment**
```sql
-- Carrier and Logistics Setup
strCarrierName: "Heartland Transport LLC"
strTruckNumber: "HT-2847"
strDriverName: "Mike Johnson"
strDriverPhone: "(555) 123-4567"
dtmEstimatedArrival: '2025-09-20 14:00:00'
strBOLNumber: "BOL-HT-092025-847"
```

### **PHASE 3: Shipment Execution and Receipt**

#### **Step 4: Shipment Transit Updates**
```sql
-- Status Updates Throughout Transit
UPDATE tblLGLoad SET 
    intShipmentStatus = 2, -- Dispatched
    dtmDispatchedDate = '2025-09-20 08:00:00'
WHERE intLoadId = 7001

UPDATE tblLGLoad SET 
    intShipmentStatus = 3, -- In-Transit Inbound  
    dtmInTransitDate = '2025-09-20 12:00:00'
WHERE intLoadId = 7001
```

#### **Step 5: Physical Receipt Processing**
```sql
-- Receipt Processing Data
Date Received: 2025-09-20 14:15:00
Gross Weight: 127,450 lbs
Tare Weight: 35,200 lbs  
Net Weight: 92,250 lbs
Conversion: 92,250 lbs ÷ 56 lbs/bu = 1,647.32 bushels per load
Total Loads: 30.4 loads
Actual Quantity: 50,040 bushels (40 bu over contract)
Quality Grade: #2 Yellow (Contract Grade)
```

#### **Step 6: Inventory Receipt Creation**
```sql
-- Inventory Receipt Header (tblICInventoryReceipt)
INSERT INTO tblICInventoryReceipt VALUES (
    intInventoryReceiptId: 8001,
    strReceiptNumber: 'IR-2025-0892',
    intSourceType: 2, -- Inbound Shipment
    intOrderId: 7001, -- Load Schedule ID
    dtmReceiptDate: '2025-09-20',
    intEntityVendorId: 1025, -- Midwest Grain Co.
    intLocationId: 200, -- Main Elevator
    strReceiptType: 'Purchase Contract',
    ysnPosted: 0 -- Not Posted Yet
)

-- Inventory Receipt Item Detail
INSERT INTO tblICInventoryReceiptItem VALUES (
    intInventoryReceiptItemId: 80001,
    intInventoryReceiptId: 8001,
    intItemId: 101, -- Corn #2 Yellow
    dblReceived: 50040.00, -- Actual Received Quantity
    intUnitMeasureId: 15, -- Bushels
    dblUnitCost: 3.43, -- Fixed Price from Contract
    dblLineTotal: 171637.20, -- 50,040 × $3.43
    intContractHeaderId: 5001,
    intContractDetailId: 25001,
    intStorageLocationId: 2001, -- Bin 7-A
    intLotId: 9001 -- Auto-generated Lot
)
```

### **PHASE 4: Financial Processing and GL Impact**

#### **Step 7: Inventory Receipt Posting**
```sql
-- Critical Validation Check
EXEC uspICBeforePostValidateInventoryReceipt @intInventoryReceiptId = 8001
-- Result: PASS (Contract fully priced - no errors)

-- Inventory Posting Update
UPDATE tblICInventoryReceipt SET 
    ysnPosted = 1,
    dtmPostedDate = '2025-09-20 15:30:00',
    intPostedByUserId = 1025
WHERE intInventoryReceiptId = 8001

-- Inventory Balance Update
UPDATE tblICItemStock SET
    dblOnHand = dblOnHand + 50040.00,
    dblUnitCost = (dblUnitCost × dblOnHand + 171637.20) / (dblOnHand + 50040.00)
WHERE intItemId = 101 AND intLocationId = 200
```

#### **Step 8: Automatic AP Voucher Creation**
```sql
-- AP Voucher Header (tblAPBill)
INSERT INTO tblAPBill VALUES (
    intBillId: 9001,
    strBillNumber: 'APV-2025-1847',
    intVendorId: 1025, -- Midwest Grain Co.
    dtmDate: '2025-09-20',
    dtmDueDate: '2025-10-20', -- Net 30 terms
    strSourceNumber: 'IR-2025-0892',
    intSourceType: 1, -- Inventory Receipt
    dblBillTotal: 171637.20,
    dblAmountDue: 171637.20,
    strTransactionType: 'Bill',
    ysnPosted: 1
)

-- AP Voucher Detail
INSERT INTO tblAPBillDetail VALUES (
    intBillDetailId: 90001,
    intBillId: 9001,
    intItemId: 101, -- Corn #2 Yellow
    strDescription: 'Corn #2 Yellow - Contract PC-2025-001',
    dblQtyBilled: 50040.00,
    dblCost: 3.43,
    dblLineTotal: 171637.20,
    intInventoryReceiptItemId: 80001,
    intGLAccountId: 1300 -- Raw Materials Inventory
)
```

## Module Integration Impact with Examples

### **1. Contracts Module (CT) - Real-Time Updates**

#### **Before Processing:**
```sql
SELECT * FROM tblCTContractDetail WHERE intContractDetailId = 25001
-- Results:
dblQuantity: 50000.00
dblAppliedQuantity: 0.00  
dblBalance: 50000.00
dblScheduleQty: 0.00
```

#### **After Load Schedule Creation:**
```sql
-- Updated by uspCTShipped procedure
dblAppliedQuantity: 0.00
dblBalance: 50000.00  
dblScheduleQty: 50000.00 -- Increased by scheduled quantity
```

#### **After Receipt Posting:**
```sql
-- Final contract utilization
dblAppliedQuantity: 50040.00 -- Actual received quantity
dblBalance: -40.00 -- Over-delivery (40 bushels)
dblScheduleQty: 0.00 -- Cleared upon receipt
Contract Status: "Over-Delivered" (due to 40 bushel overage)
```

### **2. Logistics Module (LG) - Status Tracking**

#### **Load Schedule Status History:**
```sql
-- tblLGLoad status progression with timestamps
09/15/2025 09:00 - intShipmentStatus: 1 (Scheduled)
09/20/2025 08:00 - intShipmentStatus: 2 (Dispatched)  
09/20/2025 12:00 - intShipmentStatus: 3 (In-Transit Inbound)
09/20/2025 14:15 - intShipmentStatus: 4 (Received)
09/20/2025 15:30 - intShipmentStatus: 6 (Delivered) + ysnPosted: 1
```

#### **Cost and Pricing Updates:**
```sql
-- dblUnitPrice calculation for basis contracts
UPDATE tblLGLoadDetail SET
    dblUnitPrice = 3.43, -- From price fixation
    dblAmount = 50040.00 * 3.43 = 171637.20
WHERE intLoadDetailId = 70001
```

### **3. Inventory Control (IC) - Stock Movements**

#### **Inventory Transaction Records:**
```sql
-- Transaction Type 1: Receipt
INSERT INTO tblICInventoryTransaction VALUES (
    intTransactionId: 12001,
    strTransactionNumber: 'IR-2025-0892',
    intTransactionTypeId: 1, -- Receipt
    intItemId: 101,
    intLocationId: 200,
    dblQuantity: 50040.00,
    dblUnitCost: 3.43,
    dblExtendedCost: 171637.20,
    dtmTransactionDate: '2025-09-20 15:30:00'
)
```

#### **Lot Creation and Tracking:**
```sql
-- Lot Record Creation (tblICLot)
INSERT INTO tblICLot VALUES (
    intLotId: 9001,
    strLotNumber: 'LOT-092025-001',
    intItemId: 101,
    intLocationId: 200,
    intStorageLocationId: 2001, -- Bin 7-A
    dblQuantity: 50040.00,
    dblUnitCost: 3.43,
    strLotStatus: 'Available',
    dtmCreated: '2025-09-20 15:30:00',
    intSourceId: 8001, -- Inventory Receipt ID
    strSourceType: 'Inventory Receipt'
)
```

#### **Item Location Stock Update:**
```sql
-- Before Receipt:
SELECT * FROM tblICItemLocation 
WHERE intItemId = 101 AND intLocationId = 200
-- Results:
dblOnHand: 125000.00 bushels
dblUnitCost: $3.20/bushel  
dblTotalValue: $400,000.00

-- After Receipt:
dblOnHand: 175040.00 bushels (125,000 + 50,040)
dblUnitCost: $3.24/bushel (Weighted average)
dblTotalValue: $571,637.20 ($400,000 + $171,637.20)
```

### **4. Accounts Payable (AP) - Financial Impact**

#### **AP Clearing Entries:**
```sql
-- AP Clearing Transaction (tblAPClearing)
INSERT INTO tblAPClearing VALUES (
    intAPClearingId: 15001,
    strTransactionId: 'IR-2025-0892',
    intTransactionType: 1, -- Inventory Receipt
    dtmDate: '2025-09-20',
    intEntityVendorId: 1025,
    dblQuantity: 50040.00,
    dblAmount: 171637.20,
    intAccountId: 2100, -- AP Clearing Account
    ysnCleared: 1 -- Cleared by voucher creation
)
```

#### **Vendor Payment Schedule:**
```sql
-- Payment Terms Calculation
Invoice Date: 2025-09-20
Payment Terms: Net 30 Days
Due Date: 2025-10-20
Amount Due: $171,637.20
Early Pay Discount: 2% if paid within 10 days
Discount Amount: $3,432.74 (if paid by 2025-09-30)
```

### **5. General Ledger (GL) - Comprehensive Journal Entries**

#### **Complete GL Entry Set:**
```sql
-- Journal Entry #1: Inventory Receipt
Date: 2025-09-20
Reference: IR-2025-0892
DR: 1300 - Raw Materials Inventory    $171,637.20
    CR: 2100 - AP Clearing                    $171,637.20
Description: Corn receipt - Contract PC-2025-001

-- Journal Entry #2: Freight Allocation  
Date: 2025-09-20
Reference: LS-IN-2025-0347
DR: 1300 - Raw Materials Inventory    $2,850.00
    CR: 2105 - Freight Payable              $2,850.00
Description: Transportation costs - 50k bushels @ $0.057/bu

-- Journal Entry #3: AP Voucher Creation
Date: 2025-09-20  
Reference: APV-2025-1847
DR: 2100 - AP Clearing                $171,637.20
    CR: 2000 - Accounts Payable             $171,637.20
Description: Voucher for Midwest Grain Co.
```

#### **GL Account Balance Impact:**
```sql
-- Account: 1300 - Raw Materials Inventory
Beginning Balance: $2,450,000.00
Receipt Entry: +$171,637.20
Freight Entry: +$2,850.00
Ending Balance: $2,624,487.20

-- Account: 2000 - Accounts Payable
Beginning Balance: $875,000.00  
Voucher Entry: +$171,637.20
Ending Balance: $1,046,637.20
```

### **6. Risk Management (RK) - Position Updates**

#### **Basis Position Tracking:**
```sql
-- Risk Management Basis Entry (tblRKAllocatedContractsBasisEntry)
INSERT INTO tblRKAllocatedContractsBasisEntry VALUES (
    intAllocatedContractsBasisEntryId: 5001,
    intCommodityId: 1, -- Corn
    intFutureMarketId: 5, -- CBOT
    intFutureMonthId: 12, -- December
    intCompanyLocationId: 200,
    intPricingTypeId: 2, -- Basis
    dblCashOrFuture: 3.28, -- Futures Price
    dblBasisOrDiscount: 0.15, -- Basis Level
    dblQuantity: 50040.00 -- Physical Position
)
```

#### **Mark-to-Market Calculation:**
```sql
-- Current Market Valuation (End of Day)
Current Futures Price: $3.31/bushel (Up $0.03)
Contract Basis: +$0.15/bushel
Current Market Price: $3.46/bushel
Fixed Price: $3.43/bushel
Unrealized Gain: ($3.46 - $3.43) × 50,040 = $1,501.20
```

### **7. Cost Accounting - Landed Cost Analysis**

#### **Complete Landed Cost Calculation:**
```sql
-- Primary Costs
Commodity Cost: 50,040 bu × $3.43/bu = $171,637.20
Transportation: 50,040 bu × $0.057/bu = $2,852.28
Handling/Storage: 50,040 bu × $0.015/bu = $750.60
Insurance: 50,040 bu × $0.008/bu = $400.32

-- Total Landed Cost
Total Cost: $175,640.40
Per Bushel Landed Cost: $175,640.40 ÷ 50,040 = $3.51/bushel
```

#### **Cost Variance Analysis:**
```sql
-- Budget vs. Actual Analysis
Budgeted Price: $3.40/bushel
Actual Price: $3.43/bushel  
Price Variance: $0.03/bushel unfavorable
Total Price Variance: 50,040 × $0.03 = $1,501.20 unfavorable

Budgeted Quantity: 50,000 bushels
Actual Quantity: 50,040 bushels
Quantity Variance: 40 bushels favorable  
Value of Quantity Variance: 40 × $3.43 = $137.20 favorable
```

## Sample GL Entries and Account Impact

### **Complete Journal Entry Documentation**

#### **Entry #1: Initial Receipt Recognition**
```
Date: September 20, 2025
Source: Inventory Receipt IR-2025-0892
Reference: Contract PC-2025-001 Corn Delivery

Account                             Debit        Credit
1300-01 Raw Materials - Corn      $171,637.20
    2100-01 AP Clearing - Receipts              $171,637.20

Narration: 50,040 bushels corn received at $3.43/bu under basis contract
```

#### **Entry #2: Transportation Cost Allocation**
```
Date: September 20, 2025  
Source: Load Schedule LS-IN-2025-0347
Reference: Freight allocation for corn shipment

Account                             Debit        Credit
1300-01 Raw Materials - Corn       $2,852.28
5200-01 Freight In                    $750.00
    2105-01 Transportation Payable              $3,602.28

Narration: Transportation and freight costs allocated to corn receipt
```

#### **Entry #3: AP Voucher Processing**
```
Date: September 20, 2025
Source: AP Voucher APV-2025-1847  
Reference: Midwest Grain Co. payment authorization

Account                             Debit        Credit
2100-01 AP Clearing - Receipts    $171,637.20
    2000-01 Accounts Payable - Trade           $171,637.20

Narration: Voucher created for Midwest Grain Co. - Net 30 terms
```

#### **Entry #4: Quality Premium Adjustment**
```
Date: September 20, 2025
Source: Quality Assessment QA-092025-001
Reference: Grade premium for superior quality

Account                             Debit        Credit
1300-01 Raw Materials - Corn         $501.20
    2110-01 Quality Premium Payable              $501.20

Narration: 1¢/bu quality premium for exceeding #2 grade standards
```

### **Month-End Accrual Entries**

#### **Entry #5: Storage Cost Accrual**
```
Date: September 30, 2025 (Month-End)
Source: Accrual Entry ACR-2025-0930-15
Reference: September storage costs accrual

Account                             Debit        Credit
5300-01 Storage Expense               $750.60
    2300-01 Accrued Storage Costs               $750.60

Narration: Storage costs accrued for September - 50,040 bu @ $0.015/bu
```

### **Account Balance Reconciliation**

#### **Raw Materials Inventory (Account 1300-01):**
```
Beginning Balance (Sept 1):        $2,450,000.00
Corn Receipt Entry:                  +$171,637.20  
Freight Allocation:                   +$2,852.28
Quality Premium:                        +$501.20
Ending Balance (Sept 30):         $2,624,990.68

Quantity on Hand: 175,040 bushels @ $15.00/bushel average cost
```

#### **Accounts Payable (Account 2000-01):**
```
Beginning Balance (Sept 1):          $875,000.00
Midwest Grain Voucher:               +$171,637.20
Transportation Voucher:                +$3,602.28  
Quality Premium:                         +$501.20
Less: September Payments:             -$165,000.00
Ending Balance (Sept 30):           $885,740.68
```

## Validation Examples and Error Scenarios

### **Scenario 1: Incomplete Price Fixation**

#### **Error Condition:**
```sql
-- Contract with partial price fixation
Contract Quantity: 50,000 bushels
Price Fixation Quantity: 35,000 bushels  
Unfixed Quantity: 15,000 bushels
```

#### **System Response:**
```sql
-- Validation Error from uspICBeforePostValidateInventoryReceipt
Error Code: 80262
Error Message: "Unable to Post. The following contract(s) needs to be priced:
<ul><li>PC-2025-001/1</li></ul>"

Blocking Action: Inventory Receipt posting prevented
Required Resolution: Complete price fixation for remaining 15,000 bushels
```

#### **Resolution Steps:**
```sql
-- Step 1: Complete Price Fixation
EXEC uspCTCreatePriceFixation 
    @intContractDetailId = 25001,
    @dblQuantity = 15000.00,
    @dblFuturesPrice = 3.29,
    @dblBasisPrice = 0.15,
    @dtmPricingDate = '2025-09-21'

-- Step 2: Retry Inventory Receipt Posting
EXEC uspICPostInventoryReceipt @intInventoryReceiptId = 8001
-- Result: SUCCESS - All quantities now priced
```

### **Scenario 2: Over-Delivery Handling**

#### **Business Situation:**
```sql
-- Contract vs. Actual Delivery
Contract Quantity: 50,000 bushels
Actual Delivery: 50,500 bushels  
Over-Delivery: 500 bushels (1% overage)
Contract Tolerance: 2% (1,000 bushels)
Status: Within tolerance - acceptable
```

#### **System Processing:**
```sql
-- Automatic Over-Delivery Processing
UPDATE tblCTContractDetail SET
    dblAppliedQuantity = 50500.00,
    dblBalance = -500.00, -- Negative balance indicates over-delivery
    strContractStatus = 'Over-Delivered'
WHERE intContractDetailId = 25001

-- Additional Contract Creation (if needed)
-- System can auto-create contract for overage or apply to spot pricing
```

### **Scenario 3: Currency Translation Impact**

#### **Multi-Currency Example:**
```sql
-- Canadian Dollar Contract Example
Contract Currency: CAD (Canadian Dollar)
Contract Price: CAD $4.25/bushel  
Exchange Rate: 0.7400 (CAD to USD)
USD Equivalent: $4.25 × 0.7400 = USD $3.145/bushel
Quantity: 50,040 bushels

-- GL Impact with FX Translation
CAD Contract Value: CAD $212,670.00
USD Equivalent: USD $157,375.80
FX Gain/Loss Account: Impacted by rate changes
```

### **Scenario 4: Quality Grade Adjustments**

#### **Quality Premium/Discount Example:**
```sql
-- Quality Assessment Results
Contracted Grade: #2 Yellow Corn
Actual Grade: #1 Yellow Corn (Superior)
Premium Rate: $0.08/bushel
Premium Amount: 50,040 × $0.08 = $4,003.20

-- Adjusted Pricing
Base Price: $3.43/bushel
Quality Premium: +$0.08/bushel  
Final Price: $3.51/bushel
Total Value: $175,640.40
```

## Performance Metrics with Benchmarks

### **Operational KPIs with Target Benchmarks**

#### **Processing Time Metrics:**
```
Load Schedule Creation: Target <5 minutes | Actual: 3.2 minutes ✓
Price Fixation Processing: Target <2 minutes | Actual: 1.8 minutes ✓  
Inventory Receipt Posting: Target <10 minutes | Actual: 7.3 minutes ✓
AP Voucher Generation: Target <3 minutes | Actual: 2.1 minutes ✓
GL Posting Complete: Target <15 minutes | Actual: 12.5 minutes ✓
Total Process Time: Target <30 minutes | Actual: 26.9 minutes ✓
```

#### **Accuracy Metrics:**
```
Price Calculation Accuracy: Target 99.95% | Actual: 99.98% ✓
GL Entry Accuracy: Target 99.90% | Actual: 99.97% ✓
Quantity Reconciliation: Target 99.85% | Actual: 99.93% ✓
Cost Allocation Accuracy: Target 99.80% | Actual: 99.89% ✓
```

#### **Financial Impact Metrics:**
```
Contract Utilization Rate: 100.08% (slight over-delivery)
Price Variance: $1,501.20 unfavorable vs. budget
Cost per Bushel Landed: $3.51 vs. $3.48 budget (+$0.03)
Processing Cost: $0.02/bushel (within $0.025 target) ✓
```

#### **Exception Handling Metrics:**
```
Failed Validations: 0 of 1 transactions (0%) ✓
Price Fix Exceptions: 0 of 1 contracts (0%) ✓
GL Posting Errors: 0 of 8 entries (0%) ✓  
Manual Interventions: 0 required ✓
```

### **Monthly Dashboard Summary**

#### **September 2025 Basis Contract Performance:**
```
Total Basis Contracts Processed: 47
Total Quantity Received: 2,450,000 bushels
Total Value Processed: $8,475,000
Average Price per Bushel: $3.46
Average Processing Time: 28.3 minutes per shipment
Exception Rate: 2.1% (1 contracts required manual pricing)
Cost Variance: +$0.02/bushel vs. budget
Quality Premium Earned: $15,250 total
```

#### **Risk Management Summary:**
```
Basis Exposure: Long 2,450,000 bushels
Average Basis Level: +$0.14/bushel  
Mark-to-Market P&L: +$18,500 (positive)
Hedge Effectiveness: 94.5%
Price Risk Mitigated: $42,000 potential loss avoided
```

---

## **Document Control**

**Document Information:**
- **Version:** 1.0 - Basis Contracts with Sample Data
- **Created:** September 23, 2025
- **Owner:** Operations Manager  
- **Review Cycle:** Quarterly
- **Classification:** Internal Use Only

**Sample Data Disclaimer:**
*All sample data, account numbers, entity names, and financial figures in this document are fictional examples created for training purposes only. Actual implementation should use company-specific account codes, entity information, and current market data.*

**Distribution:**
- Logistics Operations Team
- Accounts Payable Department
- Inventory Control Staff
- Finance and Accounting Team
- Risk Management Group

---

*This document provides comprehensive procedures and sample data for processing inbound load shipments with basis pricing contracts. All procedures must be followed to ensure accurate financial reporting and regulatory compliance.*
