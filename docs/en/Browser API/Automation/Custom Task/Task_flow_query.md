## Interface Description

Get browser custom task flow list

## Request URL

- `http://localhost:40185/api/v1/browser/task/flow`


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../../User%20Guide/Browser/Request_Instructions.md))

## Request method



- POST



## Request Parameters



| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| page | No | integer | Page number, defaults to 1 if not specified | 1 |
| pageSize | No | integer | Page size, maximum 100, defaults to 10 if not specified | 10 |



## Request Example

```json
{
    "page": 1,
	"pageSize": 10
}
```

## Response Data Description


| Parameter Name | Type | Description |
| --- | --- | --- |
|total|integer|Total number of records|
|page|integer|Page number|
|pageSize|integer|Page size|
|list|array[Flow]|List of records|

### Flow

| Parameter Name | Type | Description |
| --- | --- | --- |
|id|string|Task Flow ID|
|title|string|Task Flow Title|
|desc|string|Task Flow Remarks|
|params|array[string]|Task Flow Parameter Field Names|

## Example response

```json
{
	"traceId":"2XsBK1HDR",
	"code":0,
	"msg":"success",
	"data":{
		"total":1,
		"page":1,
		"pageSize":10,
		"list":[
			{
				"id":"497652752864775437",
				"title": "video flow",
				"desc": "this is a video flow",
				"params": ["Title","Desc"]
			}
		]
	}
}
```

## Error Code



Please refer to [Browser Error Codes](../../../Error%20Codes/Browser_Error_Codes.md).

## Error Codes

See [error codes](../../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
