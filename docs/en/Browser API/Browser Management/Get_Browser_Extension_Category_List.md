## API Description

Gets the list of browser extension categories for the current team. This API can be used to retrieve the available `extGroup` values when creating or updating a browser.

## Request URL

* `https://openapi.geelark.com/open/v1/browser/extGroup/list`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| page | No | integer | Page number. The minimum value is 1. Defaults to 1 if not provided. | 1 |
| pageSize | No | integer | Number of records per page. The minimum value is 1 and the maximum value is 100. Defaults to 10 if not provided. | 10 |

## Request Example

```json
{"page": 1, "pageSize": 10}
```

## Response Example

```json
{
      "traceId": "Kvdpn6yvg",
      "code": 0,
      "msg": "success",
      "data": {
        "total": 2, 
    	"page": 1,
    	"pageSize": 10,
        "items": [
          {
            "id": "504916330621701622",
            "name": "Category A"
          },
          {
            "id": "509711117119982738",
            "name": "Category B"
          }
        ]
      }
    }
```

## Response Data Description

| Field | Type | Description |
| --- | --- | --- |
| traceId | string | Request identifier |
| code | integer | `0` = success |
| msg | string | Status message |
| data | object | Response payload (see example) |

## Error Codes

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
