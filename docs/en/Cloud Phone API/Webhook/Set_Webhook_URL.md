## Interface Description
Set the Webhook callback URL

## Request URL

- `https://openapi.geelark.com/open/v1/callback/set`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| url | Yes | string | Callback interface address | http://example.geelark.com/phone/callback/test |

## Request Example
```json
{
    "url": "http://example.geelark.com/phone/callback/test"
}
```

## Response Example

```json
{
    "traceId": "960B32039F84AA489514ADCC9ADA909F",
    "code": 0,
    "msg": "success"
}
```

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
