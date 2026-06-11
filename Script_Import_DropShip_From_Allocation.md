# Script: Import / Create Drop Ship from Existing Allocation

Use this when the **allocation already exists** and you want to bulk-create **Drop Ship** load schedules without using the UI.

---

## Recommended approach

| Approach | Best for | Uses business rules |
|----------|----------|---------------------|
| **SQL stored procedure** (below) | DBA / scheduled SQL jobs | Yes — schedule qty, costs, audit |
| **Generate Load API** | Integration / PowerShell | Yes — same as UI Generate Load |
| **Load CSV import** | Not suitable | No — creates Inbound only |

---

## Option 1 — SQL bulk import (recommended)

### Step 1 — Deploy the procedure

Run in your i21 database:

`i21_sqlscriptsWaMa/i21Database/dbo/Stored Procedures/uspLGImportCreateDropShipFromAllocation.sql`

**Before production:** confirm starting number IDs in `tblSMStartingNumber`:

- `39` = Load Schedule  
- `40` = Batch Load  

Adjust `@intStartingNumberId` in the procedure if your environment differs.

### Step 2 — Staging table (one-time)

```sql
IF OBJECT_ID('dbo.tblLGImportDropShipStaging', 'U') IS NULL
BEGIN
    CREATE TABLE dbo.tblLGImportDropShipStaging (
        intStagingId            INT IDENTITY(1,1) PRIMARY KEY,
        strAllocationNumber     NVARCHAR(100) NOT NULL,
        dblQuantity             NUMERIC(38, 20) NOT NULL,
        dtmScheduledDate        DATETIME NULL,
        strExternalLoadNumber   NVARCHAR(100) NULL,
        strPVendorReference     NVARCHAR(100) NULL,
        strSCustomerReference   NVARCHAR(100) NULL,
        intTransUsedBy          INT NULL,           -- 1=None, 3=Transport Load
        intTransportationMode   INT NULL,           -- 1=Truck, 2=Ocean
        ysnProcessed            BIT NOT NULL DEFAULT 0,
        intLoadId               INT NULL,
        strLoadNumber           NVARCHAR(100) NULL,
        strImportResult         NVARCHAR(MAX) NULL
    )
END
```

### Step 3 — Load your file into staging

Example rows (allocation must already exist):

```sql
INSERT INTO dbo.tblLGImportDropShipStaging (
    strAllocationNumber, dblQuantity, dtmScheduledDate,
    strExternalLoadNumber, strPVendorReference, strSCustomerReference
)
VALUES
    ('P254', 160, '2026-05-20', 'DS-001', 'VendorRef1', 'CustomerRef1'),
    ('P254', 160, '2026-05-21', 'DS-002', 'VendorRef1', 'CustomerRef1')
```

You can also `BULK INSERT` from CSV with the same columns.

### Step 4 — Validate allocations before import

```sql
SELECT
    S.intStagingId,
    S.strAllocationNumber,
    S.dblQuantity,
    A.dblGenerateLoadOpenQuantity AS OpenQty,
    A.strPContractNumber,
    A.strSContractNumber,
    A.strVendor,
    A.strCustomer,
    CASE
        WHEN A.intAllocationDetailId IS NULL THEN 'Allocation not found / not open'
        WHEN S.dblQuantity > ISNULL(A.dblGenerateLoadOpenQuantity, 0) THEN 'Qty exceeds open allocation'
        ELSE 'OK'
    END AS ValidationStatus
FROM dbo.tblLGImportDropShipStaging S
LEFT JOIN dbo.vyuLGGenerateLoadOpenAllocationDetails A
    ON A.strAllocationNumber = S.strAllocationNumber
WHERE S.ysnProcessed = 0
```

### Step 5 — Run import loop

```sql
DECLARE @intStagingId INT
DECLARE @intLoadId INT
DECLARE @strLoadNumber NVARCHAR(100)
DECLARE @strMessage NVARCHAR(MAX)
DECLARE @intUserId INT = 1   -- replace with importing user intEntityId

DECLARE cur CURSOR LOCAL FAST_FORWARD FOR
    SELECT intStagingId
    FROM dbo.tblLGImportDropShipStaging
    WHERE ysnProcessed = 0
    ORDER BY intStagingId

OPEN cur
FETCH NEXT FROM cur INTO @intStagingId

WHILE @@FETCH_STATUS = 0
BEGIN
    SELECT
        @intLoadId = NULL,
        @strLoadNumber = NULL,
        @strMessage = NULL

    EXEC dbo.uspLGImportCreateDropShipFromAllocation
        @strAllocationNumber   = S.strAllocationNumber,
        @dblQuantity           = S.dblQuantity,
        @dtmScheduledDate      = S.dtmScheduledDate,
        @strExternalLoadNumber = S.strExternalLoadNumber,
        @strPVendorReference   = S.strPVendorReference,
        @strSCustomerReference = S.strSCustomerReference,
        @intTransUsedBy        = S.intTransUsedBy,
        @intTransportationMode = S.intTransportationMode,
        @intUserId             = @intUserId,
        @intLoadId             = @intLoadId OUTPUT,
        @strLoadNumber         = @strLoadNumber OUTPUT,
        @strMessage            = @strMessage OUTPUT
    FROM dbo.tblLGImportDropShipStaging S
    WHERE S.intStagingId = @intStagingId

    UPDATE dbo.tblLGImportDropShipStaging
    SET ysnProcessed    = 1,
        intLoadId       = @intLoadId,
        strLoadNumber   = @strLoadNumber,
        strImportResult = @strMessage
    WHERE intStagingId = @intStagingId

    FETCH NEXT FROM cur INTO @intStagingId
END

CLOSE cur
DEALLOCATE cur

SELECT * FROM dbo.tblLGImportDropShipStaging ORDER BY intStagingId
```

### Step 6 — Single-row test

```sql
DECLARE @intLoadId INT, @strLoadNumber NVARCHAR(100), @strMsg NVARCHAR(MAX)

EXEC dbo.uspLGImportCreateDropShipFromAllocation
    @strAllocationNumber   = 'P254',
    @dblQuantity         = 160,
    @dtmScheduledDate    = GETDATE(),
    @strExternalLoadNumber = 'DS-TEST-001',
    @intUserId           = 1,
    @intLoadId           = @intLoadId OUTPUT,
    @strLoadNumber       = @strLoadNumber OUTPUT,
    @strMessage          = @strMsg OUTPUT

SELECT @intLoadId AS intLoadId, @strLoadNumber AS strLoadNumber, @strMsg AS strMessage
```

---

## Import file columns (minimum)

| Column | UI equivalent | Required |
|--------|---------------|----------|
| **Allocation Number** | Allocation Reference (Generate Load) | Yes |
| **Quantity** | Units Per Load | Yes |
| **Date** | Scheduled Date | No (defaults today) |
| **External Load Number** | External Load # | No |
| **P Customer Reference** | P Customer Reference | No |
| **S Customer Reference** | S Customer Reference | No |
| **Trans. Used By** | Trans. Used By | No (company default) |
| **Transport Mode** | Transportation Mode | No (company default) |

You do **not** need purchase/sales contract numbers in the file if the allocation already links them.

---

## Option 2 — Generate Load API (PowerShell sketch)

Same path as **Logistics → Load / Shipment Schedules → Generate → Drop Ship → Allocation Reference**.

```powershell
# 1) Search open allocation
$alloc = Invoke-RestMethod -Uri "https://your-server/logistics/api/generateloads/getgenerateloadopenallocationdetails?filter=[{\`"c\`":\`"strAllocationNumber\`",\`"v\`":\`"P254\`",\`"co\`":\`"eq\`"}]" -Headers $authHeaders

# 2) POST generate load batch (structure simplified)
$body = @(
    @{
        intType = 3
        intSourceType = 2
        intAllocationDetailId = $alloc.data[0].intAllocationDetailId
        intPContractDetailId = $alloc.data[0].intPContractDetailId
        intSContractDetailId = $alloc.data[0].intSContractDetailId
        intPEntityId = $alloc.data[0].intPEntityId
        intSEntityId = $alloc.data[0].intSEntityId
        intPCompanyLocationId = $alloc.data[0].intPCompanyLocationId
        intSCompanyLocationId = $alloc.data[0].intSCompanyLocationId
        intItemId = $alloc.data[0].intPItemId
        intItemUOMId = $alloc.data[0].intPItemUOMId
        intUnitMeasureId = $alloc.data[0].intPUnitMeasureId
        dblUnitsPerLoad = 160
        intNumberOfLoads = 1
        dblQuantity = 160
        dtmTransDate = (Get-Date).ToString("yyyy-MM-dd")
        tblLGLoads = @(
            @{
                intPurchaseSale = 3
                intShipmentStatus = 1
                intShipmentType = 1
                intSourceType = 2
                intGenerateSequence = 1
                strRowState = "Added"
            }
        )
    }
) | ConvertTo-Json -Depth 6

Invoke-RestMethod -Method Post -Uri "https://your-server/logistics/api/generateloads" -Headers $authHeaders -Body $body -ContentType "application/json"
```

Use the SQL procedure when you do not want to maintain API auth in a script.

---

## What the script creates

For each successful row:

| Object | Values |
|--------|--------|
| `tblLGGenerateLoad` | Drop Ship (`intType=3`), linked to `intAllocationDetailId` |
| `tblLGLoad` | Drop Ship (`intPurchaseSale=3`), Scheduled (`intShipmentStatus=1`) |
| `tblLGLoadDetail` | P + S contracts, `intAllocationDetailId`, qty |
| Schedule qty | Updated on **both** purchase and sales contracts |
| `tblLGLoadCost` | Non-basis contract costs copied |
| Audit | Load Schedule created entry |

---

## Preconditions

1. Allocation exists in **Logistics → Allocations** and appears in `vyuLGGenerateLoadOpenAllocationDetails`.
2. `dblGenerateLoadOpenQuantity > 0` for the allocation.
3. Purchase and sales UOM on allocation detail must match (view filter: `intPUnitMeasureId = intSUnitMeasureId`).
4. Contracts are approved and have available balance.
5. Run as a valid i21 user (`@intUserId` = `intEntityId` with Logistics access).

---

## Troubleshooting

| Error | Check |
|-------|--------|
| Allocation not found / not open | `SELECT * FROM vyuLGGenerateLoadOpenAllocationDetails WHERE strAllocationNumber = 'P254'` |
| Qty exceeds open allocation | Sum pending generate loads; reduce import qty |
| Starting number failure | `tblSMStartingNumber` for Load Schedule / Batch Load |
| Load saves in UI but script fails | Compare starting number IDs and company location on user |

---

## Related files

- `uspLGImportCreateDropShipFromAllocation.sql` — create procedure  
- `PRD_Drop_Shipment_Load_Import.md` — product spec for CSV import enhancement  
- `GenerateLoadsBl.cs` — UI Generate Load backend reference  
- `vyuLGGenerateLoadOpenAllocationDetails` — open allocation view for validation  
