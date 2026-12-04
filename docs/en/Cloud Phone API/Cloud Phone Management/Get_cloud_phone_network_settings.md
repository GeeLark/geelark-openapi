## API Description


Get cloud phone network settings, including the access blacklist and the proxy direct-connection whitelist.


## Request URL


- ``https://openapi.geelark.com/open/v1/phone/netConfig/get``


## Request Method


- POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Response Body


| Parameter | Type | Description |
| --- | --- | --- |
| blackList | array[string] | Access blacklist domains |
| proxyDirect | array[string] | Proxy direct-connection whitelist |


## Response Example


```json
{
    "traceId": "B3DAFF64A7BD493CB1169D94A22BFC8D",
    "code": 0,
    "msg": "success",
    "data": {
        "blackList": ["c.com"],
		"proxyDirect": ["test.com"]
    }
}
```

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
