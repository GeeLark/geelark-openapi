## API Description

Enable or disable team app keep-alive. Only available for the Pro Plan.
Only Android 12/13/14/15 are supported. One app can be kept alive at max.
On Android 12/13/15, if the app is already running before keep-alive is enabled, please restart the App to take effect.
On Android 14, it will take effect immediately, without the need to restart the App or the cloud phone.

## Request URL


- `https://openapi.geelark.com/open/v1/app/setKeepAlive`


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
| id | Yes | string | Team application ID | 497652752864775437 |
| opera | Yes | integer | Operation, 0 off, 1 on | 1 |


## Request Example


```json
{
 "id": "497652752864775437",
 "opera": 1
}
```


## Response Example


```json
{
 "traceId": "886A92FCBE9B7A52A7F583FCBD2BF6A8",
 "code": 0,
 "msg": "success"
}
```

## Error Codes


Below are specific error codes for this interface. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 44001 | Please upgrade to the Pro plan |