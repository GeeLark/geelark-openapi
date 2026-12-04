## Interface Description

Download or update the specified kernel to the latest version.

> Available in version 4.3.8 and above

## Request URL

- `http://localhost:40185/api/v1/browser/updateKernels`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Example | Description
| --- | --- | --- | --- | --- |
| kernel_version | Yes | string | "143" | Browser kernel version |

## Request Example

```json

{
  "kernel_version":"143",
}
```
## Response Example

```json

{
    "code": 0,
    "msg": "success",
    "data": {
        "status": "complete",
        "progress": 0
    }
}
```

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
