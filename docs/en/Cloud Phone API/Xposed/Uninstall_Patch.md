## API Description

Uninstall patches. Supports Android 12/13/14/15/16.

## Request URL

* `https://openapi.geelark.com/open/v1/phone/patch/uninstall`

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
| id | Yes | string | Cloud phone ID | 643654639442503208 |
| patchId | Required for Android 12/13/15 | string | Patch ID, used only for Android 12/13/15 | sdktest |
| patchName | Required for Android 14/16 | string | Patch name. Must match the `patchName` used during installation. Must be 1–64 characters long and contain only letters, numbers, underscores, and hyphens. Cannot start with a hyphen. | hookplugin-debug |

## Request Example

_See parameter table._

## Response Example

```json
{
        "traceId": "B9C9A787A1B559A6B883A171A7EA129B",
        "code": 0,
        "msg": "success",
        "data": {
            "status": 1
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
