## API Description

Query the execution result of a video streaming task.

## Request URL

* `https://openapi.geelark.com/open/v1/phone/videoPush/upload/result`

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
| id | Yes | string | Task ID (the `taskId` returned by the video streaming API) |

## Request Example

```json
{
      "id": "2093234110406909952"
    }
```

## Response Example

```json
{
        "traceId": "B4D8563B848F395A98C9AA2BB90975A8",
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
