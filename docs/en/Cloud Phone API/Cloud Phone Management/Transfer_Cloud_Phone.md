## API Description

- Transfer Cloud Phone

## Request URL

- `https://openapi.geelark.com/open/v1/phone/transfer`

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
| account | yes | string | target account | Anna@geelark.com |
| ids | yes | array[string] | The maximum length limit for the array of the cloud phone ID to be transferred is 200, and any part exceeding 200 will be ignored | |
| transferOption | no | arrry[string] |Transfer options with optional parameters：name：cloud phone name，proxy：cloud phone proxy，tag：cloud phone tag，remark：cloud phone remark，files：cloud phone files | [ "name","proxy", "tag","remark" ]| 

## Request Example

```json
{
    "ids": [
        "539893235657500146"
    ],
    "account": "Anna@geelark.com",
    "transferOption": [
        "name",
        "proxy",
        "tag",
        "remark"
    ]
}
```


## Response Example

```json
{
	"traceId": "B0BA8FF29AB60B8ABF4E9A26BF08F7B9",
	"code": 0,
	"msg": "success",
	"data": [
		{
			"successCount": 10,
			"failCount": 2,
			"failEnvIds" : ["539893235657500146"]
		}
	]
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| successCount | integer | success count|
| failCount | integer | fail count|
| failEnvIds | array[string] | transfer failed cloud phone id (currently in use or does not exist)|


Error Codes
-----------

For error codes, please refer to  [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)


| Error Code | Description |
| --- | --- |
| 40013 | target account not found |
| 43022 | can not transfer to myself |

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
