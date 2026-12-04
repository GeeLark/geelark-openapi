## API Description

- Generate a new cloud phone, Applications and data will be cleared

## Request URL

* `https://openapi.geelark.com/open/v2/phone/newOne`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | Cloud Phone ID | See request example |
| changeBrandModel | No | bool | Whether to randomize the brand and model. true: randomize, false: keep unchanged; if not provided, it remains randomize. | true |
| keepNetType | No | bool | Preserve network connection type, defaults to false, random network connection type | true |
| keepPhoneNumber | No | bool | Preserve phone number, defaults to false, random phone number | true |
| keepRegion | No | bool | Preserve region, defaults to false, follow proxy | true |
| keepLanguage | No | bool | Preserve language, defaults to false, use English | true |
| mobileType | No | string | Change mobile type:</br>Android 9</br>Android 10</br>Android 11</br> Android 12</br> Android 13</br>  Android 14</br>  Android 15</br>Android 16 | Android 10 |

## Request Example

```json
{
    "id": "528715748189668352"
}
```

## Response Example

```json
{
 "traceId": "A62BBBF3A294487F9B49B9FFA0F84CA8",
 "code": 0,
 "msg": "success"
}
```
## Error Codes


Below are specific error codes for this interface. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).


| Error Code | Description |
| --- | --- |
| 42001 | cloud phone not exist |
| 44004 | maximum daily cloud phone creation limit reached |
| 43005 | cloud phone is executing task |
| 43006 | cloud phone is occupied by remote |
| 43015 | this cloud phone is not support One-click new machine |
| 45004 | proxy detect fail |
| 43038 | the equipment brand and model have been deleted. |

## Response Data Description

| Field | Type | Description |
| --- | --- | --- |
| traceId | string | Request identifier |
| code | integer | `0` = success |
| msg | string | Status message |
| data | object | Response payload (see example) |

## Error Codes

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
