## Interface Description

Used to close the corresponding browser. You need to specify the profile ID.


## Request URL

- `http://localhost:40185/api/v1/browser/stop`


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
| id | Yes | string | browser id | 539893235657500146 |


## Request Example


```json
{
 "id": "539893235657500146"
}
```


## Example response


```json
{
    "traceId": "123456ABCDEF",
    "code": 0,
    "msg": "success"
}
```


## Error Code


Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../Error%20Codes/Browser_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| -1 | Shutdown failed |
| 43028 | The sub-user does not have permissions for this profile group |

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
