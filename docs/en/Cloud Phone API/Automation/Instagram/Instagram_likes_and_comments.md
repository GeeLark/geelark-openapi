# Instagram Like


## API Description


Like specified Instagram posts, with optional comments.


## Request URL


`POST https://openapi.geelark.com/open/v1/rpa/task/instagramLike`



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters


| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| name | No | string | Task name, up to 128 characters. |
| remark | No | string | Remarks, up to 200 characters. |
| scheduleAt | Yes | int | Scheduled execution time (Unix timestamp). |
| id | Yes | string | Cloud phone ID. |
| links | Yes | []string | List of links. Supports up to 100 elements, with each link containing a maximum of 100 characters. |
| comments | No | []string | List of comments. Supports up to 100 elements, with each comment containing a maximum of 100 characters. |


## Request Example


```json
{
  "name": "test",
  "remark": "test remark",
  "scheduleAt": 1741846843,
  "id": "557536075321468390",
  "links": ["https://www.instagram.com/p/xxx1/", "https://www.instagram.com/p/xxx2/"],
  "comments": ["nice post", "great"]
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
- [Task detail](../Task%20Management/Task_Detail.md)
- [Cancel task](../Task%20Management/Cancel_task.md)

## Error Codes

See [error codes](../../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
