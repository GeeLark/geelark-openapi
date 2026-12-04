## API Description

Add a proxy group.

## Request URL

- `https://openapi.geelark.com/open/v1/proxyGroup/add`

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
| name | Yes | string | Proxy group name, up to 50 characters | Business Group A |

## Request Example

```json
{
	"name": "Business Group A"
}
```

## Response Data

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | Proxy group ID |

## Response Example

```json
{
	"traceId": "31ec87cd-b8a0-40c1-984e-9d6b8a483322",
	"code": 0,
	"msg": "success",
	"data": {
		"id": "123456789012345678"
	}
}
```

## Error Codes

| Error Code | Description |
| --- | --- |
| 40004 | Invalid argument |
| 45010 | proxy group already exists |
| 45011 | proxy group name is not allowed |