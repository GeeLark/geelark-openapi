## API Description
Set root status, please start the cloud phone before setting root status.

## Request URL

- `https://openapi.geelark.com/open/v1/root/setStatus`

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
| ids | Yes |array[string] | List of cloud phone IDs ( currently supports Android 12,13,14,15,16), maximum 100 | Refer to request example |
| open | Yes | bool | open/close | false |


## Request Example
```json
{
    "ids" : [
        "526209711930868736"
    ],
    "open" : true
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
                "code": 42002,
                "msg": "phone is not running",
                "id": "543483007558772199"
            },
            {
                "code": 0,
                "msg": "success",
                "id": "543483063829554663"
            }
        ]
    }
}
```


## Error Codes

For error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 42001 | cloud phone not found |
| 42002 | cloud phone is not running |
| 43016 | this cloud phone does not support root |