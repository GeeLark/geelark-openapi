## Interface Description

Delete unnecessary profiles. Batch deletion is supported, but the number of profiles that can be deleted at one time cannot exceed 100.


## Request URL

- `http://localhost:40185/api/v1/browser/delete`


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request method


- POST


## Request Parameters


| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| envIds | Yes | array[string] | Browser ID array, up to 100 | [“539893235657500146”] |


## Request Example


```json
{
  "envIds": ["539893235657500146"]
}
```


## Example response


```json
{
	"traceId":"123456ABCDEF",
	"code":0,
	"msg":"success",
	"data":{
		"busyIds":["539893235657500146"],
		"serverErrIds":["539893235657500147"],
		"successIds":["539893235657500148"]
	}
}
```


## Response body data description


| Parameter Name | Type | Description |
| --- | --- | --- |
| successIds | array[string] | IDs of profiles that were successfully deleted |
| busyIds | array[string] | IDs of profiles currently in use |
| serverErrIds | array[string] | IDs of profiles handling exceptions |


## Error Code


Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../Error%20Codes/Browser_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 43028 | The sub-user does not have the permission of the profile group |

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
