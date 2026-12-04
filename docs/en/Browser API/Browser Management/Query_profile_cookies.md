## API Description

Query and return the cookies of a specified profile. Only one profile can be queried at a time.


## Request URL

- `http://localhost:40185/api/v1/browser/getCookie`

## Request Method


- POST







## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request Parameters


| Parameter | Required | Type | Example | Description
| --- | --- | --- | --- | --- |
| id | Yes | string | "123456789" | Browser ID |


## Request Example


```json
{
    "id": "123456789"
}
```


## Response Example


```json
{
"traceId": "123456ABCDEF",
    "code": 0,
    "msg": "success",
    "data": {
        "cookies": "[]"
    }
}
```

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
