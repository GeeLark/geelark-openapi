## API Description



TikTok video posting



## Request URL


* `http://localhost:40185/api/v1/browser/task/tiktokPublish`


## Request Method


* POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Browser/Request_Instructions.md))

## Request Parameters


| Parameter | Required | Type | Description |
| --- | --- | --- | --- |
| eid | Yes | string | Profile ID |
| name | No | string | Task name, up to 128 characters |
| remark | No | string | Remarks, up to 200 characters |
| scheduleAt | Yes | integer | Scheduled time (timestamp in seconds) |
| videoPath | Yes | string | Video path, enter the local file path on your computer, up to 999 characters |
| caption | No | string | Video caption, up to 4000 characters |
| coverPath | No | string | Cover path, enter the local file path on your computer, up to 999 characters |
| location | No | string | Location, up to 999 characters |
| aiLabel | No | bool | AI label, default is false |


## Request Example


```json
{
    "name": "test",
    "remark": "test remark",
    "scheduleAt": 1741846843,
    "eid": "557536075321468390",
    "videoPath": "C:\\video\\demo.mp4",
    "caption": "hello tiktok #funny",
    "coverPath": "C:\\video\\cover.jpg",
    "location": "New York",
    "forcePublic": false,
    "aiLabel": false
}
```


## Response Example


```json
{
    "traceId": "A4D8BCF69B878A71AC589F5CB1D80EAB",
    "code": 0,
    "msg": "success",
    "data": {
        "taskId": "558017255909123564"
    }
}
```

## Related APIs

- [Query task](../Task%20Management/Query_task.md)
- [Task detail](../Task%20Management/Query_task_details.md)
- [Cancel task](../Task%20Management/Cancel_task.md)

## Error Codes

See [error codes](../../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
