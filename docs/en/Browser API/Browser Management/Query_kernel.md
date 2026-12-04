## Interface Description

Query and return the current kernel list.

> Available in v4.3.8 and above

## Request URL

- `http://localhost:40185/api/v1/browser/getKernelsList`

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
    "msg": "success",
    "data": [
		{
		"kernel": "147",
        "isDownloaded": true	//Whether it has been downloaded
		}
	]
}
```

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
