## Interface Description

Get Browser Task Details

## Request URL

- `http://localhost:40185/api/v1/browser/task/detail`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Browser/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| ----------- | -------| -----------|----------- |----------- |
| taskId | Yes | string | Task ID | 497652752864775437 |


## Request Example

```json
{
    "taskId": "497652752864775437"
}
```

## Response Body Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
|id|string|Task ID|
|eid|string|Profile ID|
|name|string|Task Name|
|remark|string|Task Remark|
|serialName|string|Profile Name|
|status|integer|Task Status, 1-Waiting for Execution 2-Executing 3-Task Completed 4-Task Failed 7-Canceled |
|startAt|integer|Start time, timestamp in seconds|
|finishAt|integer|End time, timestamp in seconds|
|cost|integer|Time elapsed in seconds|
|resultCode|integer|Task result code, refer to task failure codes and reasons|
|resultDesc|string|Task result description, refer to task failure codes and reasons|
|scheduleAt|integer|Task scheduled execution time, timestamp in seconds|
|logs|array[string]|Task logs|

### Task Failure Codes and Reasons

| Failure Code | Failure Reason |
| - | - |
|20001|Task start time is earlier than current time|
|20002|Browser failed to start|
|29999|Task was interrupted|

## Response Example

```json
{
	"traceId":"2XsBK1HDR",
	"code":0,
	"msg":"success",
	"data":{
		"id":"609019758523737585",
		"eid":"600729455865921210",
		"name":"task20260303182734",
		"remark":"",
		"serialName":"",
		"status":3,
		"startAt":1772533706,
		"finishAt":1772533707,
		"cost":1,
		"resultCode":0,
		"resultDesc":"success",
		"scheduleAt":1772533659,
		"logs":["[2026-03-03 10:28:26 118] New Tab:"]
	}
}
```

## Related APIs

- [Query task](Query_task.md)
- [Task detail](Query_task_details.md)
- [Cancel task](Cancel_task.md)

## Error Codes

See [error codes](../../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
