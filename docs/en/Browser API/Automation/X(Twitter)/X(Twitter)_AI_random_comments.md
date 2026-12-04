## API Description


X(Twitter) AI random comments


## Request URL


* `http://localhost:40185/api/v1/browser/task/xAiComment`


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
| name | No | string | Task name, up to 128 characters |
| remark | No | string | Remarks, up to 200 characters |
| scheduleAt | Yes | integer | Scheduled time (timestamp) |
| eid | Yes | string | Profile ID |
| useAI | Yes | integer | Whether to use AI: 1 for AI (only available for Pro users); 2 for not using AI, provide your own comment |
| comment | Yes | string | Comment content, up to 300 characters; required when useAI is 2 |
| links | No | array[string] | Specified links, up to 100 items, each up to 100 characters |
| commentProbability | No | integer | Comment probability, 0-100, default is 30 |
| searchKeywords | No | array[string] | Search keywords, up to 100 items, each up to 100 characters |
| likeVideo | No | bool | Whether to like, default is no |
| imagePath | No | string | Comment image, enter the local file path on your computer, maximum 500 characters. Takes effect when useAI is 2 |


## Request Example
```json
{
 "name":"test",
 "remark":"test remark",
 "scheduleAt": 1741846843,
 "eid":"557536075321468390",
 "useAI":2,
 "comment": "test"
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
