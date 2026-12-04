## API Description
Similar to the "uiautomator dump" command, retrieves the XML layout file of the App page, with support for dynamic pages.

## Request URL

- `https://openapi.geelark.com/open/v1/phone/uiDump`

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
| id | Yes | string | cloud phone id | Refer to request example  |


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
    "msg": "success",
    "data": {
        "taskId": "1850726441252569088"
    }
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| taskId | string | task id |


## Error Codes


The following are specific error codes for this API. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)


| Error Code | Description |
| --- | --- |
| 42001 | Cloud phone does not exist |
| 42002 | Cloud phone is not running |


## Callback Result and Example
Please refer to Callback Example