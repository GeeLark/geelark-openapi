## API Description
Get root status.

## Request URL

- `https://openapi.geelark.com/open/v1/root/getStatus`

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
| ids | Yes |array[string] | List of cloud phone IDs, minimum 1, maximum 100 | Refer to request example |


## Request Example
```json
{
    "ids" : [
        "526209711930868736"
    ]
}
```


## Response Example
```json
{
    "traceId": "A24A3089958A4BC28E8B89B3AE1A61AC",
    "code": 0,
    "msg": "success",
    "data": {
        "items": [
            {
                "code": 0,
                "msg": "success",
                "id": "543483063829554663",
                "open": true
            },
            {
                "code": 42001,
                "msg": "phone is not exist",
                "id": "543483007558772199",
                "open": false
            }
        ]
    }
}
```

## Response Body
### items
| Parameter Name | Type | Description |
| --- | --- | --- |
| code | integer | Error code. 0 means success; for others, refer to the error code table |
| msg | string | Error message |
| id | string | Cloud phone ID |
| open | bool | Whether root is enabled |


## Error Codes

For error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| ---------- | ---------------------------------- |
| 42001 | cloud phone not found |