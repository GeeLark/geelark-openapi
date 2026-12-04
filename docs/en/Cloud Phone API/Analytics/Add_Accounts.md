## API Description

API: Add Accounts.

## Request URL

* `https://openapi.geelark.com/open/v1/analytics/accounts/add`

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
| channel | Yes | integer | Platform | 0: TikTok 1: YouTube 2: Instagram |
| accountsData | Yes | array\[object\] | Account information list. A maximum of 200 accounts is supported per request | See the request example |
| accountsData\[\].account | Yes | string | Platform account, up to 64 characters | myAccount |
| accountsData\[\].remark | No | string | Remark | myRemark |
| accountsData\[\].tagIds | No | array\[string\] | Data Assistant tag ID list. If omitted or an empty array is provided, no tags will be assigned; if a non-empty array is provided, the specified tags will be assigned to the account. Duplicate IDs are automatically removed, and a maximum of 20 tags is supported after deduplication. The tags must belong to the current team and must be Data Assistant tags | `["628384126517345281"]` |

## Request Example

```json
{
        "channel": 0,
        "accountsData": [
            {
                "account": "account-a",
                "remark": "remark-a",
                "tagIds": [
                    "628384126517345281",
                    "628384126517345282"
                ]
            },
            {
                "account": "account-b",
                "remark": "remark-b",
                "tagIds": [
                    "628384126517345283"
                ]
            }
        ]
    }
```

## Response Example

```json
{
        "traceId": "9D1A84D6A2A8F9A8A5CD9BA7B7E84281",
        "code": 0,
        "msg": "success",
        "data": {
            "bizCode": 0,
            "successCount": 2,
            "failCount": 0,
            "repeatCount": 0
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

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
