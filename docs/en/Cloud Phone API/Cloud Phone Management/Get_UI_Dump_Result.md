## API Description
Query the status of cloud phone UI Dump task
After requesting UI Dump, you can actively obtain the result through this interface within 30 minutes. If it expires, the retrieval will fail

## Request URL

- `https://openapi.geelark.com/open/v1/phone/uiDump/result`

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
| taskId | Yes | string | task id | Refer to request example |


## Request Example
```json
{
    "taskId": "1850726441252569088"
}
```


## Response Example

```json
{
    "traceId": "A62BBBF3A294487F9B49B9FFA0F84CA8",
    "code": 0,
    "msg": "success",
    "data": {
        "status": 2,
       "downloadLink": "https://test.com/test.xml"
    }
}
```

## Response Data Description

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| status | integer | 0 Acquisition failed；1 In progress；2 Execution succeeded；3 Execution failed |
| downloadLink | string | UI layout xml file download link |


## Error Codes

For error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).