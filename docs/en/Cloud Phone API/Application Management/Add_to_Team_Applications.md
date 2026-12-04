## API Description

Add the app to the team Applications and it will be automatically installed after the cloud phone is started

## Request URL

- `https://openapi.geelark.com/open/v1/app/add`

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
| id | yes | string | Application id; Please call the “Get Application List” API to obtain it. | 1793552962123993090 |
| versionId | yes | string | Version id; Please call the “Get Application List” API to obtain it. | 1793552962140770305 |
| installGroupIds | no | array[string] | Profile groups allowed for installation. Defaults to all profile groups. "0" indicates no grouping;Please call the query group API first to obtain the group ID. | ["528715748189668352"] |

## Request Example

```json
{
 "id": "1793552962123993090",
 "versionId": "1793552962140770305",
 "installGroupIds": ["0"]
}
```

## Response Example

```json
{
 "traceId": "886A92FCBE9B7A52A7F583FCBD2BF6A8",
 "code": 0,
 "msg": "success"
}
```

## Error Codes

Please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).