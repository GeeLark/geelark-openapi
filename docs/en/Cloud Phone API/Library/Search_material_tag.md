## Interface Description
search material tag


## Request URL

- `https://openapi.geelark.com/open/v1/material/tag/search`


## Request Method
- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| page | No | integer | page | Refer to Request Example  |
| pageSize | No | integer | page size （max: 200） | Refer to Request Example  |
| name | No | string | search tag name | Refer to Request Example  |


## Request Example
```json
{
    "page" : 1,
    "pageSize" : 50 ,
    "name" : ""
}
```


## Response Example

```json
{
    "traceId": "8B6AC3809AAAE8099E94B124A7181BB9",
    "code": 0,
    "msg": "success",
    "data": {
        "total": 2,
        "page": 1,
        "pageSize": 50,
        "list": [
            {
                "id": "569577514586891738",
                "name": "2",
                "color": 4
            }
        ]
    }
}
```

## Response Data Description

| Parameter Name | Type              | Description          |
| ----------- | -----------|----------- 
| total | integer | total data |
| page | integer |current page  |
| pageSize | integer | current page size  |
| list | array[TagData] | tag data |

## TagData Data Description

| Parameter Name | Type              | Description          |
| ----------- | -----------|----------- |
| id | integer | tag id |
| name | string |tag name  |
| color | integer | tag color: 0 White 1 Red 2 Blue 3 Green 4 Yellow 5 Purple |


## Error Codes

Below are specific error codes for the API. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).