\[TOC\]
## API Description

Set the hiding status of a team app. App hiding is supported only on Android 12、Android 13、Android 14、Android 15、Android 16 cloud phones

## Request URL

- `https://openapi.geelark.com/open/v1/app/setHide`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | Team app ID; call the "Get Team App List" API to obtain it | 627129068445269681 |
| opera | Yes | int | Operation type; 1: hide the app, 0: stop hiding the app | 1 |

## Request Example

```json
{
  "id": "627129068445269681",
  "opera": 1
}
```

## Response Example

```json
{
  "traceId": "94r0GGPDg",
  "code": 0,
  "msg": "success"
}
```

## Error Codes

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)