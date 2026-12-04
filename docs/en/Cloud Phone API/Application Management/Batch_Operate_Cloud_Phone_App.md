## API Description

Batch operation of applications on opened cloud phone

## Request URL


- `https://openapi.geelark.com/open/v1/app/operation/batch`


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
| action | Yes | interger | Operation type 1 Startup; 2. Close; 3. Restart; 4 Installation; 5 Uninstalling | 1 |
| groupIds | No | array[string] | Group ID, operate on the opened cloud phone under the specified group, default to all | ["595681312937911830"] |
| packageName | No | string | Application package name, startup/close/restart/uninstall, choose between packageName/versionId , recommended to use package name | io.tm.k.drama |
| versionId | No| string | Application version ID, required for installation, can be obtained through the/app/teamApp/list interface |1793552962140770305 |


### Request Example


Startup
```json
{
    "action" : 1,
    "groupIds" : ["595681312937911830"],
    "packageName": "io.tm.k.drama"
}
```

Installation
```json
{
    "action" : 4,
    "groupIds" : ["595681312937911830"],
    "versionId": "1793552962140770305"
}
```

## Response Data Description

### items 
| Parameter Name | Type | Description |
| --- | --- | --- |
| id | integer   | cloud phone id  |
| errCode | integer   | Error code 1: The application is currently being installed/uninstalled; 2 corresponding apps not installed  |

### Response Example


```json
{
    "traceId": "A0598A2CA0802A98957B9E1F87EB9289",
    "code": 0,
    "msg": "success",
    "data": {
        "items": [
            {
                "id": "583502967211075086",
                "errCode": 2
            }
        ]
    }
}
```

## Error Codes


Please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).