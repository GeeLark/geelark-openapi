## API Description

API: Delete  Tags.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/tags/del`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

<table><tbody><tr><td><span>Parameter</span></td><td><span>Required</span></td><td><span>Type</span></td><td><span>Description</span></td><td><span>Example</span></td></tr><tr><td><span>ids</span></td><td><span>Yes</span></td><td><span>array<span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">[string]</span></span></td><td><span>List of tag IDs to delete. At least one tag ID is required.</span></td><td><code dir="ltr"><span><span data-placeholder-token="true" class="text-token-text-primary cursor-text rounded-sm">["628384126517345281"]</span></span></code></td></tr></tbody></table>

## Request Example

```json
{
        "ids": [
            "628384126517345281",
            "628384126517345282"
        ]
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
