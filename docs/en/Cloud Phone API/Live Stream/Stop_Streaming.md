## API Description

Stop the ongoing video streaming task on the cloud phone.

## Request URL

* `https://openapi.geelark.com/open/v1/phone/videoPush/stop`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description |
| --- | --- | --- | --- |
| id | Yes | string | Cloud phone ID |

## Request Example

```json
{
      "id": "628708996374619612"
    }
```

## Response Example

```json
{
        "traceId": "917887458DA3A9938B9F8223BA4BC096",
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
