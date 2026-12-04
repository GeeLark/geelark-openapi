## API Description

API: Update Account.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/accounts/update`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | Account ID | 565523829426802069 |
| account | No | string | Platform account, up to 64 characters | myAccount |
| channel | No | integer | Platform | 0: TikTok 1: YouTube 2: Instagram 4: Reddit |
| remark | No | string | Remark | myRemark |
| tagIds | No | array\[string\] | Data Assistant tag ID list. If omitted or an empty array is provided, no tags will be assigned; if a non-empty array is provided, the specified tags will be assigned to the account. Duplicate IDs are automatically removed, and a maximum of 20 tags is supported after deduplication. The tags must belong to the current team and must be Data Assistant tags | `["628384126517345281"]` |

## Request Example

```json
{
        "id": "565523829426802069",
        "account": "abc",
        "tagIds": [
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
        "msg": "success"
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

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
