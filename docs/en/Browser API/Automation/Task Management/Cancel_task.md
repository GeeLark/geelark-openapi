## Interface Description

Cancel the browser task; you can cancel it while it's running or waiting to be executed.

## Request URL

- `http://localhost:40185/api/v1/browser/task/cancel`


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
| taskId | Yes | string| task id |497652752864775437 |



## Request Example

```json
{
    "taskId": "497652752864775437"
}
```


## Example response

```json
{
	"traceId":"2XsBK1HDR",
	"code":0,
	"msg":"success"
}
```

## Error Code



Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../../Error%20Codes/Browser_Error_Codes.md).


| Error Code | Description |
| --- | --- |
|48001|Task status does not allow operation|
|48005|Only the creator is allowed to operate|

## Related APIs

- [Query task](Query_task.md)
- [Task detail](Query_task_details.md)
- [Cancel task](Cancel_task.md)

## Error Codes

See [error codes](../../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
