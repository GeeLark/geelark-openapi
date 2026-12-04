## API Description

- Hide the accessibility service from specified apps.
- Currently supports Android 12, 13, 14, 15, 16 devices.
- It will overwrite the old configuration

## Request URL

- `https://openapi.geelark.com/open/v1/phone/hideAccessibility`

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
| ids | Yes | array[string] | clound phone id array | ["599257164413959866"] |
| pkgName | Yes | array[string] | App package name array. If your App's package name is com.example.app, please pass com.example.app directly on Android 14/16. On Android 12/13/15, please pass the package name of the App you want to hide from, for example, to hide from TikTok, pass com.zhiliaoapp.musically. |  ["com.zhiliaoapp.musically"] |

## Request Example

```json
{
	"ids": ["599257164413959866"],
	"pkgName" : ["com.zhiliaoapp.musically"]
}
```

## Response Data Description
### failDetails 
| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| id | integer   | cloud phone id  |
| code | integer   | error code  |
| msg | string   | error msg  |

## Response Example

```json
{
	"traceId": "A17A45A3B3A49AB5A1BDB654B7C82B81",
	"code": 0,
	"msg": "success",
	"data": {
		"failDetails": [
			{
				"id": "599257164413959866",
				"code": 42001,
				"msg": "env not found"
			}
		]
	}
}
```

## Error Codes

Below are specific error codes for this interface. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 42001 | Cloud phone doesn't exist |
| 43037 | These devices are not supported. |