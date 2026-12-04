## API Description

Restart a cloud phone. Before calling this API, please ensure that the cloud phone startup callback has been received.

## Request URL

- `https://openapi.geelark.com/open/v1/phone/restart`


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## HTTP Method

- POST

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | Cloud phone ID | Refer to the request example |

## Request Example

```json
{
    "id": "631490227545875981"
}
```

## Response Example
```json
{
    "traceId": "v0G7JFyvR",
    "code": 0,
    "msg": "success"
}
```

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
