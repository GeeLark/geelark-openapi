## API Description

Set up the cloud phone network connection mode

## Request URL


- `https://openapi.geelark.com/open/v1/phone/net/set`


## Request Method


- POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters


| Parameter Name | Required | Type | Description                 |
| ----------- | ---- | ------------- | -------------------- |
| id          | Yes   | string        | Cloud Phone ID            |
| netType | Yes | integer | Networking. 0-Wi-Fi, 1-Mobile. Only supported on Android 12-16 |
|wifiId|No|string|wifi name, limit: 16 characters|


## Request Example


```json
{
  "id": "528086284158239744",
  "netType": 0
}
```


## Response Example


```json
{
  "traceId": "B04B0843BD86D9589AB3BAB6A9EA3D92",
  "code": 0,
  "msg": "success"
}
```

## Error Codes

For error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 42001 | cloud phone not found |