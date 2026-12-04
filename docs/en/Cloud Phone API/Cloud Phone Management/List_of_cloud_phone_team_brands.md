## API Description

- Get a list of custom uploaded team models

## Request URL

- `https://openapi.geelark.com/open/v1/phone/brand/teamList`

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
| page | Yes | integer | Page number, minimum is 1 | 1 |
| pageSize | Yes | integer | Page size, minimum is 1, maximum is 100 | 10 |
| androidVer | Yes | integer | Android version, 9-16 | 10 |

## Request Example

```json
{
	"page": 1,
	"pageSize": 10,
	"androidVer" : 10
}
```


## Response Example

```json
{
	"traceId": "B0BA8FF29AB60B8ABF4E9A26BF08F7B9",
	"code": 0,
	"msg": "success",
	"data": {
		"total": 1,
		"page": 1,
		"pageSize": 10,
		"list": [
			{
				"surfaceBrandName": "HUAWEI",
				"surfaceModelName": "SPN-AL00"
			}
		]
	}
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| total | integer | Total number |
| page | integer | Page number |
| pageSize | integer | Page size |
| list | array[BrandModel] | Array of brand models |

### BrandMode

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| surfaceBrandName | string | mobile phone brand|
| surfaceModelName | string | mobile phone model|

Error Codes
-----------

For error codes, please refer to  [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
