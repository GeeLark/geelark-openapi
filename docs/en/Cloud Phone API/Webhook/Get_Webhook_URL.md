## Interface Description
Retrieve the callback interface URL set by the user.

## Request URL

- `https://openapi.geelark.com/open/v1/callback/get`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Response Example

```json
{
    "traceId": "9CEA6CC9B5BB68BBAE4ABDF9BE5AC89D",
    "code": 0,
    "msg": "success",
    "data": {
        "url": "http://example.geelark.com/phone/callback/test"
    }
}
```

## Response Body Data Description

| Parameter Name | Type | Description |
| ----------- | ----------- | ----------- |
| url | string | The set callback URL |

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 51001 | Callback URL not set |