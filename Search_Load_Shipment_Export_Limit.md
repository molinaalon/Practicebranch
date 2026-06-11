# Export Limit for Search Load / Shipment Schedules Screen

## Summary

**Answer: There is NO explicit hard-coded limit on the number of records that can be exported from the Search Load / Shipment Schedules screen.**

However, exports are subject to:
1. **Pagination limits** - The search uses pagination (pageSize: 50)
2. **Performance constraints** - Large exports may timeout or take significant time
3. **Browser/System limitations** - Very large exports may cause browser memory issues

---

## Search Screen Configuration

### **Search Configuration:**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\search\ShipmentSchedule.js`

**API Endpoint:**
```10:18:i21_logisticsWaMa/i21_logisticsEcom/app/search/ShipmentSchedule.js
api: function () {
    var read;
    if (iRely.Configuration.Security.IsContact) {
        read = {read: './Logistics/api/ShipmentScheduleContainerDetailView/Search'};
    } else {
        read = {read: './Logistics/api/ShipmentScheduleView/Search'};
    }
    return read;
},
```

**No Export Limit Specified:**
- The search configuration does NOT specify an `exportLimit` or `maxExport` parameter
- No explicit restriction on export record count

---

## Store Configuration

### **BufferedLoad Store:**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\app\store\BufferedLoad.js`

**Pagination:**
```17:17:i21_logisticsWaMa/i21_logisticsEcom/app/store/BufferedLoad.js
pageSize: 50,
```

**Key Points:**
- **Page Size:** 50 records per page
- **Buffered Store:** Uses ExtJS BufferedStore for efficient data loading
- **No Export Limit:** Store configuration does not restrict export

---

## Backend Search Implementation

### **ShipmentScheduleViewBl.cs:**

**Location:** `i21_logisticsWaMa\i21_logisticsEcom\server\iRely.Logistics.BusinessLayer\Implementation\ShipmentScheduleViewBl.cs`

**Search Method:**
```18:43:i21_logisticsWaMa/i21_logisticsEcom/server/iRely.Logistics.BusinessLayer/Implementation/ShipmentScheduleViewBl.cs
public async override Task<GetSearchResponse> SearchAsync(GetRequest param)
{
    var predicate = Model.Helper.GetBookExpression<vyuLGLoadViewSearch>();
    var commodityPredicate = Security.GetCommodityAndProductExp<vyuLGLoadDetailViewSearch>();

    var intEntityId = Security.GetEntityId();
    var queryLocRolePermission = _db.GetQuery<tblSMUserSecurityCompanyLocationRolePermission>()
                                    .Where(s => s.intEntityId == intEntityId)
                                    .Select(s => s.intCompanyLocationId);
    var locRolePermission = await queryLocRolePermission.ToListAsync();

    var query = _db.GetQuery<vyuLGLoadViewSearch>().Filter(param, true)
                    .Where(predicate)
                    .Where(l => locRolePermission.Contains(l.intUserLoc) || l.intUserLoc == null);

    if (commodityPredicate != null) 
    {
        var detailQuery = _db.GetQuery<vyuLGLoadDetailViewSearch>().Where(commodityPredicate).Select(d => d.intLoadId).ToList();
        query = query.Where(q => detailQuery.Contains(q.intLoadId));
    } 

    return new GetSearchResponse() {
        data = query.ExecuteProjection(param, "intLoadId", "DESC"),
        total = await query.CountAsync(param.cancellationToken)
    };
}
```

**Key Points:**
- Uses `ExecuteProjection` which respects pagination parameters
- Returns total count of all matching records
- **No explicit limit** on the number of records returned

---

## Export Functionality

### **Export Log Table:**

**Location:** `i21_sqlscriptsWaMa\i21Database\dbo\Tables\tblSMExportLog.sql`

**Fields:**
```1:27:i21_sqlscriptsWaMa/i21Database/dbo/Tables/tblSMExportLog.sql
CREATE TABLE [dbo].[tblSMExportLog]
(
    [intExportLogId]        INT NOT NULL PRIMARY KEY IDENTITY,
    [intEntityId]           [int] NOT NULL,
    [strContextId]          [nvarchar](50) COLLATE Latin1_General_CI_AS NULL,
	[strModule]				[nvarchar](MAX) COLLATE Latin1_General_CI_AS NULL,
    [strName]               [nvarchar](MAX) COLLATE Latin1_General_CI_AS NULL,
	[strTab]				[nvarchar](MAX) COLLATE Latin1_General_CI_AS NULL,
    [strType]               [nvarchar](50) COLLATE Latin1_General_CI_AS NULL,
    [strQueueType]          [nvarchar](50) COLLATE Latin1_General_CI_AS NULL,
    [strJsonData]           NVARCHAR(MAX) COLLATE Latin1_General_CI_AS NULL,
    [strStatus]             [nvarchar](50) COLLATE Latin1_General_CI_AS NOT NULL,
    [strMessage]            [varchar](MAX) COLLATE Latin1_General_CI_AS NULL,
    [intTotalColumns]       [int] NULL,
    [intTotalRecords]       [int] NULL,
    [dblExecutionTime]      [float] NULL,
    [dtmCreated]            [datetime] NULL DEFAULT (GETUTCDATE()),
    [dtmStarted]            [datetime] NULL,
    [dtmProcessed]          [datetime] NULL,
    [dtmCompleted]          [datetime] NULL,
	[strFilter]				[nvarchar](MAX) COLLATE Latin1_General_CI_AS NULL,
    [intConcurrencyId]      [int] NOT NULL DEFAULT (1),
    CONSTRAINT [FK_tblSMExportLog_tblEMEntity] FOREIGN KEY ([intEntityId]) REFERENCES [tblEMEntity]([intEntityId]) ON DELETE CASCADE
)
```

**Key Fields:**
- `intTotalRecords` - Tracks the number of records exported
- **No Maximum Value** - Field is `INT` (max value: 2,147,483,647)
- No constraint limiting export size

---

## Practical Limitations

### **1. Pagination:**

**Display Limit:**
- Search results are paginated with 50 records per page
- Users can navigate through pages
- **Export may include all pages** or only current page (depends on export implementation)

### **2. Performance:**

**Large Exports:**
- Very large exports (10,000+ records) may:
  - Take significant time to process
  - Cause browser timeout
  - Consume excessive server memory
  - Result in large file sizes

### **3. Browser Limitations:**

**Memory Constraints:**
- Browser memory limits may affect very large exports
- Excel/CSV file size limits
- Download timeout issues

### **4. Server Timeout:**

**HTTP Timeout:**
- Default HTTP request timeout (typically 30-120 seconds)
- Large exports may exceed timeout limits
- May require async export processing

---

## Export Behavior

### **How Export Works:**

1. **User Clicks Export:**
   - Export button in FloatingSearch component
   - May export all filtered results or current page only

2. **Data Retrieval:**
   - Backend query executes with filters
   - Results are paginated or retrieved in batches
   - Data is formatted for export (Excel/CSV)

3. **Export Generation:**
   - File is generated server-side or client-side
   - May use export queue for large exports
   - Status tracked in `tblSMExportLog`

4. **Download:**
   - File is downloaded to user's computer
   - File size depends on number of records and columns

---

## Recommendations

### **For Large Exports:**

1. **Use Filters:**
   - Apply date range filters
   - Filter by status, location, or other criteria
   - Reduce result set before exporting

2. **Export in Batches:**
   - Export by date range
   - Export by location
   - Export by status

3. **Check Export Log:**
   ```sql
   SELECT 
       intExportLogId,
       strName,
       intTotalRecords,
       strStatus,
       dtmCreated,
       dtmCompleted,
       dblExecutionTime
   FROM tblSMExportLog
   WHERE strModule = 'Logistics'
     AND strName LIKE '%Load%Shipment%'
   ORDER BY dtmCreated DESC
   ```

4. **Monitor Performance:**
   - Check execution time in export log
   - Monitor server resources
   - Consider async export for very large datasets

---

## Verification

### **Check Export Logs:**

```sql
-- Check recent exports
SELECT TOP 100
    intExportLogId,
    strName,
    strModule,
    intTotalRecords,
    strStatus,
    dtmCreated,
    dtmCompleted,
    DATEDIFF(SECOND, dtmStarted, dtmCompleted) AS ExecutionSeconds
FROM tblSMExportLog
WHERE strModule = 'Logistics'
  AND strName LIKE '%Load%Shipment%'
ORDER BY dtmCreated DESC
```

### **Check Maximum Export Size:**

```sql
-- Find largest exports
SELECT TOP 10
    intExportLogId,
    strName,
    intTotalRecords,
    strStatus,
    dtmCreated
FROM tblSMExportLog
WHERE strModule = 'Logistics'
  AND strStatus = 'Completed'
ORDER BY intTotalRecords DESC
```

---

## Summary

### **Answer:**

**There is NO hard-coded limit on the number of records that can be exported from the Search Load / Shipment Schedules screen.**

### **Limitations:**

1. **Pagination:** Display uses 50 records per page
2. **Performance:** Large exports may be slow or timeout
3. **Browser:** Very large exports may cause browser issues
4. **Server:** HTTP timeout limits may affect large exports

### **Best Practices:**

1. ✅ **Use filters** to reduce result set
2. ✅ **Export in batches** for very large datasets
3. ✅ **Monitor export logs** for performance
4. ✅ **Check export status** in `tblSMExportLog`

### **If Export Fails:**

1. Check export log for error messages
2. Reduce result set with additional filters
3. Try exporting in smaller date ranges
4. Contact system administrator if timeout issues persist

---

*This document explains export limits (or lack thereof) for the Search Load / Shipment Schedules screen and provides recommendations for handling large exports.*


