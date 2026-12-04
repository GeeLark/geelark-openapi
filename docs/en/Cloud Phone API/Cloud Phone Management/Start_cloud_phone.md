## API Description

Batch start cloud phones.

## Request URL

* `https://openapi.geelark.com/open/v1/phone/start`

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
| ids | Yes | array\[string\] | List of cloud phone IDs, maximum 200 | See request example |
|width | No | integer | Cloud phone display width in px | Default: 336 (allowed range: 200<=width<=600)|
|center|No|integer|Whether the cloud phone display is centered|0: not centered, 1: centered; default is 1 if not provided|
|~~energySavingMode~~This parameter will be deprecated soon. It is recommended to use the enableEnergySavingModeAfterMinutes parameter instead.|~~No~~|~~integer~~|~~Whether to enable energy-saving mode. When enabled, the cloud phone will automatically shut down after 30 minutes of inactivity(This parameter takes effect only when the cloud phone is opened via a browser. For background-running scenarios, you must call the API to shut down the cloud phone; otherwise, billing will continue).~~|~~0: Disabled, 1: Enabled; default is 0 if not provided~~|
|enableEnergySavingModeAfterMinutes|No|integer|Enables energy-saving mode after the specified number of minutes(This parameter takes effect only when the cloud phone is opened via a browser. For background-running scenarios, you must call the API to shut down the cloud phone; otherwise, billing will continue); the cloud phone will automatically shut down after being idle for that duration. Allowed values: 30, 60, 90; passing 0 disables energy-saving mode.|30|
|cleanupSDcardAfterDays|No|integer|Automatically cleans up data on the SD card older than the specified number of days, which speeds up cloud phone startup. Allowed values: 3, 7; passing 0 disables the cleanup feature, while omitting the parameter keeps the team's default settings.|7|
|materialTagIds|No|array[string]|Material tag ID array, supporting up to 10 elements. When this parameter is provided, the Cloud Phone Library opened by the API will only display materials corresponding to the specified tags. If omitted or empty, all materials are shown by default. This parameter requires [OEM permissions](https://open.geelark.com/api/phone-customization) to take effect.|["611460279938623025"]|
|lang	|No	|string	|Language. If not specified, the default is "en-US". Supported values: "zh-CN","en-US","vi-VN","pt-BR","ru-RU","es-LA","uk-UA","ja-JP","zh-TW","id-ID","tr-TR","fr-FR".|	"en-US"|
| darkMode | No | bool | Dark mode. If omitted or set to false, dark mode is disabled. | true |

## Request Example

```json
{
    "ids":[
        "123456ABCDEF",
        "123456ABCDEF",
        "123456ABCDEF",
        "123456ABCDEF"
    ]
}
```

## Response Example

```json
{
    "code": 0, 
    "msg": "success", 
    "traceId": "12345678ABCDEF", 
    "data": {
        "totalAmount": 3, 
        "successAmount": 1, 
        "failAmount": 2, 
        "failDetails": [
            {
                "code": 43004, 
                "id": "12345678ABCDEFG", 
                "msg": "env is expired"
            }, 
            {
                "code": 42001, 
                "id": "12345678ABCDEFG", 
                "msg": "env not found"
            }
        ], 
        "successDetails": [
            {
                "id": "12345678ABCDEFG", 
                "url": "https://speedup.geelark.com/phone-api", 
                "chargingMethod": "Per-minute usage"
            }
        ]
    }
}

```

## Response Data Description

| Parameter Name | Type | Description |
| --- | --- | --- |
| totalAmount | integer | Total number of requested IDs |
| successAmount | integer | Number of successful starts |
| successDetails | array[SuccessDetails] | Information about successed |
| failAmount | integer | Number of failed starts |
| failDetails | array[FailDetails] | Information about failures |

### SuccessDetails Successed Information

| Parameter Name | Type | Description |
| --- | --- | --- |
| id | string | ID of the cloud phone |
| url | string | remote url, can be opened and visit cloud phone via Browser directly; To configure a custom domain, please refer to [OEM Custom Domain](https://open.geelark.com/api/OEM-custom-domain) |
| chargingMethod | string | Billing type, Per-minute usage, Monthly rental, Parallels |

### FailDetails Failure Information

| Parameter Name | Type | Description |
| --- | --- | --- |
| code | integer | Failure code |
| id | string | ID of the failed cloud phone |
| msg | string | Failure message |



## Error Codes

Below are specific error codes for this interface. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 42001 | Cloud phone does not exist |
| 43004 | Cloud phone has expired |
| 47004 | Device associated with cloud phone does not exist |
| 43007 | Cloud phone is already in use by another user |
| 45002 | Cloud phone proxy is unavailable |
| 47002 | Cloud phone resources are insufficient |
| 43020 | Cloud phone is currently unavailable, please try again later |
| 43029 | The selected cloud phone model is under maintenance, please try again later |