## API Description

Install an app.

## Request URL

*   `https://openapi.geelark.com/open/v1/app/install`

## Request Method

*   POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| envId | Yes | string | Cloud phone profile ID | 1809135651036667904 |
| appVersionId | Yes | string | App version ID | 1793552962140770305 |

## Request Example
```json
{
    "envId" : "1809135651036667904",
    "appVersionId" : "1793552962140770305"
}
```

## Response Example

```json
{
    "traceId": "123",
    "code": 0,
    "msg": "success"
}
```

## Error Codes

The following are specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 42001 | The specified cloud phone does not exist |
| 42002 | The cloud phone is not in running state |
| 42003 | The app is currently being installed |
| 42004 | A higher version of the app is already installed, installing a lower version is not allowed |
| 42006 | app not exist |