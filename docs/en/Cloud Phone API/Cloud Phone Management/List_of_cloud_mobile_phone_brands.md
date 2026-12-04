## API Description

- Get a list of cloud phone brands

## Request URL

- `https://openapi.geelark.com/open/v1/phone/brand/list`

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
| androidVer | Yes | integer | android version, 10-16 | 10 |

## Request Example

```json
{
	"androidVer" : 10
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
			"surfaceBrandName": "samsung",
			"surfaceModelName": "Galaxy S20+"
		}
	]
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| surfaceBrandName | string | mobile phone brand|
| surfaceModelName | string | mobile phone model|

Error Codes
-----------

For error codes, please refer to  [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)

## Error Codes

See [error codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
