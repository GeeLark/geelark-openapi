## API Description

Delete proxy groups in batches.

After a proxy group is deleted, proxies in that group are automatically moved to the ungrouped category. Deleting an already deleted group, a nonexistent group, or group ID `0` is treated as successful.

## Request URL

- `https://openapi.geelark.com/open/v1/proxyGroup/del`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| ids | Yes | array[string] | Proxy group ID list. Duplicate IDs are counted only once | See request example |

## Request Example

```json
{
	"ids": [
		"123456789012345678",
		"223456789012345678"
	]
}
```

## Response Data

| Parameter | Type | Description |
| --- | --- | --- |
| totalAmount | integer | Total number of items processed. Duplicate IDs are counted only once |
| successAmount | integer | Number of successfully deleted proxy groups |
| failAmount | integer | Number of failed deletions |
| failDetails | array[FailDetail] | Failed proxy group details |

### FailDetail

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | Proxy group ID |
| code | integer | Error code |
| msg | string | Error message |

## Response Example

```json
{
	"traceId": "31ec87cd-b8a0-40c1-984e-9d6b8a483322",
	"code": 0,
	"msg": "success",
	"data": {
		"totalAmount": 2,
		"successAmount": 2,
		"failAmount": 0,
		"failDetails": []
	}
}
```

## Error Codes

Please refer to [API Call Instructions](https://showdoc.geelark.com/web/#/602813388/101527801)