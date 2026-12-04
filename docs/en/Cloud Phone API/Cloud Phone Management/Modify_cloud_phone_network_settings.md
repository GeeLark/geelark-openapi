## API Description


Modify cloud phone network settings, including the access blacklist and the proxy direct-connection whitelist.


### Access Blacklist


Up to three entries. Takes effect immediately once set. The cloud phone cannot access domains in the blacklist. Only supported on Android 9/10/11/12/13/15 cloud phones.


### Proxy Direct-Connection Whitelist


Up to three entries. Specified domains bypass the proxy and connect directly, effectively saving traffic. Only supported on Android 12/13/14/15/16 cloud phones.


## Request URL


- ``https://openapi.geelark.com/open/v1/phone/netConfig/set``


## Request Method


- POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters


| Parameter | Required | Type | Description |
| --- | --- | --- | --- |
| blackList | No | array[string] | Access blacklist domains. If not passed, no update is performed; passing an empty array clears it. |
| proxyDirect | No | array[string] | Proxy direct-connection whitelist. If not passed, no update is performed; passing an empty array clears it. Example: entering example.com automatically includes its subdomains, so no * wildcard is needed. |


## Request Example
```json
 {
    "blackList": ["c.com"]
}
```


## Response Example


```json
{
    "traceId": "A62BBBF3A294487F9B49B9FFA0F84CA8",
    "code": 0,
    "msg": "success"
}
```

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
