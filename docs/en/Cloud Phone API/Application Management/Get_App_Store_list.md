## API Description

Get the app store list. When`getUploadApp` is`true` , only the apps uploaded by yourself are returned; when`false` , the full app store list is returned(not include the apps uploaded by yourself).

## Request URL

- `https://openapi.geelark.com/open/v1/app/shop/list`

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
| key | No | string | Search keyword | tiktok |
| getUploadApp | No | bool | Get uploaded apps | true |
| page | Yes | integer | Page number, minimum is 1 | 1|
| pageSize | Yes | integer | Number of data items per page, minimum is 1, maximum is 200 | 10|

## Request Example

```json
{
    "key" : "tiktok",
	"getUploadApp" : false,
    "page" : 1,
    "pageSize" : 5
}
```

## Response Example

```json
{
	"traceId":"123",
	"code":0,
	"msg":"success",
	"data":{
		"items":[
			{
				"appIcon":"http://cmp1-prod.zxpcloud.com/apps/io.tm.k.drama/K-DRAMA_1716451323126.png",
				"appName":"K-DRAMA",
				"appVersionList":[
					{
						"id":"1793552962140770305",
						"versionCode":21120300,
						"versionName":"1.0.1"
					}
				],
				"id":"1793552962123993090"
			}
		],
		"total":1,
		"page":1,
		"pageSize":5
	}
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| total | integer   | Total number  |
| page | integer   | Page number  |
| pageSize | integer   | Page size  |
| items | array[AmpAppInfo]   | Data array  |

### Application Information AmpAppInfo

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| appIcon | string | Application icon |
| id | string | Application id |
| appName | string | Application name |
| appVersionList | array[AmpAppVersionInfo] | Application version information |

### Application version information AmpAppVersionInfo

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| id | string | Application version id |
| versionCode | integer | Application version code |
| versionName | string | Application version name |

## Error Codes

Please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).