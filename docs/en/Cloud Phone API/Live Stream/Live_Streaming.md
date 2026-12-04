## API Description

Upload a video file to a cloud phone and start streaming. MP4 video files are recommended.

## Request URL

* `https://openapi.geelark.com/open/v1/phone/videoPush/upload`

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
| fileUrl | Yes | string | File URL |
| isLoop | Yes | int | Whether to stream the video in a loop (1 - Yes, 0 - No) |

## Request Example

```json
{
      "id": "628708996374619612",
      "fileUrl": "https://material.geelark.com/open-upload/497521349346987872/20260828/HCgv7sfC.mp4",
      "isLoop": 1
    }
```

## Response Example

```json
{
        "traceId": "AE3AA1ECB69B4B1D839783FFB9798780",
        "code": 0,
        "msg": "success",
        "data": {
            "taskId": "2093234110406909952"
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
