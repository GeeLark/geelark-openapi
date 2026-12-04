## API Description

Update a proxy group name.

## Request URL

- `https://openapi.geelark.com/open/v1/proxyGroup/update`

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
| id | Yes | string | Proxy group ID | 123456789012345678 |
| name | Yes | string | New proxy group name, up to 50 characters | New Group Name |

## Request Example

```json
{
	"id": "123456789012345678",
	"name": "New Group Name"
}
```

## Response Example

```json
{
	"traceId": "31ec87cd-b8a0-40c1-984e-9d6b8a483322",
	"code": 0,
	"msg": "success"
}
```

## Error Codes

| Error Code | Description |
| --- | --- |
| 40004 | Invalid argument |
| 45009 | proxy group not found |
| 45010 | proxy group already exists |
| 45011 | proxy group name is not allowed |