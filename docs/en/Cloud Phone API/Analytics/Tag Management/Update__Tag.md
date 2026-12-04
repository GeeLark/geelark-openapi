## API Description

API: Update  Tag.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/tags/update`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

<table><tbody><tr><td><span>Parameter</span></td><td><span>Required</span></td><td><span>Type</span></td><td><span>Description</span></td><td><span>Example</span></td></tr><tr><td><span>id</span></td><td><span>Yes</span></td><td><span>string</span></td><td><span>Tag ID</span></td><td><span>628384126517345281</span></td></tr><tr><td><span>name</span></td><td><span>Yes</span></td><td><span>string</span></td><td><span>Tag name. Maximum 100 characters and must not duplicate another tag under the current team.</span></td><td><span>Core Account</span></td></tr><tr><td><span>color</span></td><td><span>No</span></td><td><span>integer</span></td><td><span>Tag color value. The default value is 0.</span></td><td><span>2</span></td></tr></tbody></table>

## Request Example

```json
{
        "id": "628384126517345281",
        "name": "Core Account",
        "color": 2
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
