## Interface Description


- Query the GProxy residential proxy traffic information of the team, including proxy status, used traffic and available traffic.
- Traffic values are in bytes.
- The used traffic is obtained in real time from the proxy provider; results within the last 3 minutes may be served from cache.
- When no residential proxy has been purchased, `residentialStatus` is `0` and both traffic values are `0`.


## Request URL


- `https://openapi.geelark.com/open/v1/pay/gproxy/info`


## Request Method


- POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters


None. The request body can be empty.


## Request Example


```json
{}
```


## Response Example


```json
{
    "traceId": "81CA3BD0B7BBB924A1C6B836B298ADA7",
    "code": 0,
    "msg": "success",
    "data": {
        "residentialStatus": 2,
        "residentialUsedBytes": 1073741824,
        "residentialAvailBytes": 9625927680
    }
}
```


Not purchased:


```json
{
    "traceId": "81CA3BD0B7BBB924A1C6B836B298ADA7",
    "code": 0,
    "msg": "success",
    "data": {
        "residentialStatus": 0,
        "residentialUsedBytes": 0,
        "residentialAvailBytes": 0
    }
}
```


## Response Data Description


### data <GproxyTraffic>
| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| residentialStatus | integer | Residential proxy status: `0` not purchased; `1` initializing; `2` available |
| residentialUsedBytes | integer | Used traffic, in bytes |
| residentialAvailBytes | integer | Available (remaining) traffic, in bytes |


## Error Codes


Below are the specific error codes for this interface. For other error codes, please refer to the [Open API Error Codes](https://open.geelark.com/api/error-codes).