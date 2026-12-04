## API Description
- Create a new cloud phone using the same model. The country, time zone, language, and GPS settings are retained; apps and data are not.

## Request URL

- `https://openapi.geelark.com/open/v1/phone/clone`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description |
| --- | --- | --- | --- | --- |
|envId|Yes|string|The ID of the cloud phone to be cloned|
|amount|Yes|integer|The number of clones, ranging from 1 to 100|
|groupId|No|string|The ID of the target group. If not specified, the phone will be placed in an ungrouped area|
|cloneName|No|bool|Whether to clone the name|
|cloneRemark|No|bool|Whether to clone the remark|
|cloneTag|No|bool|Whether to clone the tag|
|cloneProxy|No|bool|Whether to clone the proxy|
|cloneNetType|No|bool|Whether to clone the network type|

## Request Example

```json
{
    "envId": "590711571886417452",
	"amount": 1,
    "groupId": "590711571886417453"
}
```

## Response Body Data Description

| Parameter Name       |     Type   |     Description    |
| ----------- | -----------|----------- |
| ids | array[string] | Cloned cloud phone ID|

## Response Example

```json
{
    "traceId": "B3DAFF64A7BD493CB1169D94A22BFC8D",
    "code": 0,
    "msg": "success",
    "data": {
        "ids": [
            "590711571886417454"
        ]
    }
}
```

## Error Codes

The following are API-specific error codes. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 44001 | Pro Package Limit |
| 42001 | Corresponding Cloud Machine Does Not Exist |
| 43032 | Group Does Not Exist |
| 44002 | Package Profile Quantity Limit Reached |
| 44004 | Today's Profile Creation Limit Reached |
| 44006 | Insufficient Cloud Phone Inventory |
| 43038 | Device Model Deleted |