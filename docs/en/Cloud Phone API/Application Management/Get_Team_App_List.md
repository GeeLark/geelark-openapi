\[TOC\]
## API Description

Get the team app list

## Request URL

- `https://openapi.geelark.com/open/v1/app/teamApp/list`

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
| page | Yes | integer | Page number. The minimum value is 1 | 1 |
| pageSize | Yes | integer | Number of records per page. The minimum value is 1 and the maximum value is 200 | 10 |

## Request Example

```json
{
  "page": 1,
  "pageSize": 5
}
```

## Response Example

```json
{
  "traceId": "97CBBCCB8DAFC8D1BDEFB943945BFC95",
  "code": 0,
  "msg": "success",
  "data": {
    "total": 4,
    "page": 1,
    "pageSize": 1,
    "items": [
      {
        "id": "497652752864775437",
        "appName": "TikTok",
        "appIcon": "https://material.geelark.com/app/icon/20251026/kVAQ8OuTNF.png",
        "versionId": "1793552962123993090",
        "versionCode": 410903,
        "versionName": "41.9.3",
        "status": 0,
        "isUpload": false,
        "uploadStatus": 0,
        "appAuth": 0,
        "appRoot": 0,
        "hideApp": false,
        "envGroups": []
      }
    ]
  }
}
```

## Response Body Description

| Parameter | Type | Description |
| --- | --- | --- |
| total | integer | Total number of records |
| page | integer | Page number |
| pageSize | integer | Number of records per page |
| items | array[AppTeamAppListItem] | App data array |

### App Information AppTeamAppListItem

| Parameter | Type | Description |
| --- | --- | --- |
| id | string | Team app ID |
| appName | string | App name |
| appIcon | string | App icon |
| versionId | string | Version ID |
| versionCode | integer | Version code |
| versionName | string | Version name |
| status | integer | Whether to install the app automatically. 0: No, 1: Yes |
| isUpload | bool | Whether the app was uploaded by the user |
| uploadStatus | integer | Upload status. 0: Uploading, 1: Upload successful, 2: Upload failed, 3: Review rejected |
| appAuth | integer | App authorization. 0: Disabled, 1: Enabled |
| appRoot | integer | App root permission. 0: Disabled, 1: Enabled |
| hideApp | bool | Whether the app is hidden. false: Not hidden, true: Hidden |
| envGroups | array[string] | IDs of the profile groups where the app can be installed. An empty array means all profile groups, and 0 means ungrouped profiles |

## Error Codes

See [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)