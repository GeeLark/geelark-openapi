## API Description

API: Create  Tag.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/tags/create`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| name | Yes | string | Tag name. Maximum 100 characters and must be unique within the current team. | Important Account |
| color | No | integer | Tag color value. The default value is 0. | 1 |

## Request Example

```json
{
        "name": "Important Account",
        "color": 1
    }
```

## Response Example

```json
{
        "traceId": "9D1A84D6A2A8F9A8A5CD9BA7B7E84281",
        "code": 0,
        "msg": "success",
        "data": null
    }
```

## Response Data Description

| Field | Type | Description |
| --- | --- | --- |
| traceId | string | Request identifier |
| code | integer | `0` = success |
| msg | string | Status message |
| data | object | Response payload (see example) |

## Error Codes

See [Cloud Phone Error Codes](../../../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
