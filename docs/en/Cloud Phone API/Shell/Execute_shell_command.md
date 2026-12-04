## Interface Description
Execute shell commands on cloud phones.

- Only supports `Android10`/ `Android12`/`Andriod13`/`Andriod14`/`Andriod15`/`Andriod16` models.

## Request URL

- `https://openapi.geelark.com/open/v1/shell/execute`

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
| -------------- | -------- | ------ | --------------------- | ----------------- |
| id | Yes | string | Cloud phone ID | Refer to Request Example |
| cmd | Yes | string | Command to execute | Refer to Request Example |

## Request Example
```json
{
 "id": "528715748189668352",
 "cmd": "pm list packages"
}
```

## Response Example

```json
{
 "traceId": "924A8E4AAC9E0B0B96ABA7B8801B2CBE",
 "code": 0,
 "msg": "success",
 "data": {
 "status": true,
		"output": "com.zhiliaoapp.musically"
 }
}
```

## Response Data Description

| Parameter Name | Type | Description |
| -------------- | ------ | ------------------------------------ |
| status | bool | true: Execution successful, false: Execution failed |
| output | string | Execution result |

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| ---------- | ---------------------------------- |
| 42001 | Cloud phone does not exist |
| 42002 | Cloud phone is not in running state |
| 50001 | Cloud phone does not support shell commands |