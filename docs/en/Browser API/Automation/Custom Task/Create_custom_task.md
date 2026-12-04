## Interface Description

First, call the custom process query interface to obtain the browser's custom task process, and then create the task using the flow ID.

## Request URL

- `http://localhost:40185/api/v1/browser/task/add`


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Browser/Request_Instructions.md))

## Request method



- POST



## Request Parameters



| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
|eid|Yes|string|Profile ID|497652752864775437|
|name|No|string|Task name, maximum 128 characters|myTask|
|remark|No|string|Remark, maximum 200 characters|myRemark|
|scheduleAt|Yes|integer|Schedule time, second-level timestamp|1741846843|
|flowId|Yes|string|Task flow ID, the ID field returned by the task flow query interface|497652752864775437|
|paramMap|No|object|Task flow parameters, with corresponding parameter types as follows:<br>String: string<br>Batch text: array[string]<br>Number: number<br>Boolean: bool<br>File: array[string]|Refer to request example|


## Request Example

```json
{
    "name":"test",
    "remark":"test remark",
    "scheduleAt": 1741846843,
    "eid":"557536075321468390",
    "flowId": "562316072435344885",
    "paramMap": {
        "Title": "video",
        "Desc": "this is video",
        "Video": ["https://material.geelark.cn/a.mp4"]
    }
}
```


## Example response

```json
{
    "traceId": "A4D8BCF69B878A71AC589F5CB1D80EAB",
    "code": 0,
    "msg": "success",
    "data": {
        "taskId": "558017255909123564"
    }
}
```

## Error Code



Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../../Error%20Codes/Browser_Error_Codes.md).


| Error Code | Description |
| --- | --- |
|43028|User does not have permission for this profile group|
|43027|Profile not supported|
|46002|Package expired, member unavailable|
|46003|Package expired, profile unavailable|

## Related APIs

- [Query task](../Task%20Management/Query_task.md)
- [Task detail](../Task%20Management/Query_task_details.md)
- [Cancel task](../Task%20Management/Cancel_task.md)

## Error Codes

See [error codes](../../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
