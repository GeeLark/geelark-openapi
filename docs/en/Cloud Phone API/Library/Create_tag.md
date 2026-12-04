## Interface Description
create material tag


## Request URL

- `https://openapi.geelark.com/open/v1/material/tag/create`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type          | Description           | Example           |
| --- | --- | --- | --- | --- |
| name | Yes | string | tag name（Up to 30 characters） | Refer to Request Example  |
| color | No | integer |  tag color: 0 White 1 Red 2 Blue 3 Green 4 Yellow 5 Purple | Refer to Request Example|

## Request Example
```json
{
    "name" : "test",
    "color" : 1
}
```


## Response Example

```json
{
    "traceId": "95D85F2085A6C847B2D68ABAAD591997",
    "code": 0,
    "msg": "success",
    "data": {
        "id": "570461738663674391"
    }
}
```

## Response Data Description

| Parameter Name | Type              | Description          |
| ----------- | -----------|----------- 
| id | string | tag id |

## Error Codes

Below are specific error codes for the API. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 60002 | tag name repeat |