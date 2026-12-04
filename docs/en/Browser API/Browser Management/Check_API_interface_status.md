## Interface Description

Used to check the availability of the current device's API interface.

## Request URL

- `http://localhost:40185/api/v1/status`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Response Example

```json

{
"code": 0,

"msg": "success"

}```

## Error Codes

Please refer to [Browser Error Codes](../../Error%20Codes/Browser_Error_Codes.md).