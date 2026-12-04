## API Description

List proxy groups.

A proxy group with `id` set to `0` and `name` set to `Ungrouped Proxies` represents the system virtual ungrouped category. It appears on the first page and is included in `total`.

## Request URL

- `https://api.geelark.com/open/v1/proxyGroup/search`

## Request Method

- POST

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| page | No | integer | Page number, default is 1 | 1 |
| pageSize | Yes | integer | Number of items per page | 20 |
| name | No | string | Proxy group name | Business Group |

## Request Example

```json
{
	"page": 1,
	"pageSize": 20,
	"name": "Business Group"
}
```

## Response Data

| Parameter | Type | Description |
| --- | --- | --- |
| total | integer | Total number of records, including the virtual ungrouped category |
| page | integer | Page number |
| pageSize | integer | Number of items per page |
| list | array[ProxyGroupItem] | Proxy group list |

### ProxyGroupItem

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | Proxy group ID. `0` represents ungrouped proxies |
| name | string | Proxy group name |

## Response Example

```json
{
	"traceId": "31ec87cd-b8a0-40c1-984e-9d6b8a483322",
	"code": 0,
	"msg": "success",
	"data": {
		"total": 2,
		"page": 1,
		"pageSize": 20,
		"list": [
			{
				"id": "0",
				"name": "Ungrouped Proxies"
			},
			{
				"id": "123456789012345678",
				"name": "Business Group A"
			}
		]
	}
}
```

## Error Codes

Please refer to [API Call Instructions](https://showdoc.geelark.com/web/#/602813388/101527801)