## API Description

API: List  Tags.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/tags/list`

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
| name | No | string | Tag name. Fuzzy search is supported. | Important Account |
| page | No | integer | Page number. The default value is 1. | 1 |
| pageSize | No | integer | Number of records per page. The default and maximum value is 200. | 200 |

## Request Example

```json
{
        "name": "Important",
        "page": 1,
        "pageSize": 200
    }
    

To retrieve tags without filtering by name, use:

    {
        "page": 1,
        "pageSize": 200
    }
```

## Response Example

```json
{
        "traceId": "9D1A84D6A2A8F9A8A5CD9BA7B7E84281",
        "code": 0,
        "msg": "success",
        "data": {
            "total": 2,
            "page": 1,
            "pageSize": 200,
            "list": [
                {
                    "id": "628384126517345281",
                    "name": "Important Account",
                    "color": 1
                },
                {
                    "id": "628384126517345282",
                    "name": "Pending Follow-up",
                    "color": 2
                }
            ]
        }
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
