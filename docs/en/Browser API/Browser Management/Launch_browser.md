## Interface Description

Used to start the browser profile with the specified ID. Supports synchronous response and asynchronous WebHook callback notification.

## Request URL

- `http://localhost:40185/api/v1/browser/start`


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request method


- POST


## Request Parameters


| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | browser id| 539893235657500146 |
|webhook|No|string|Callback URL. Notification will be sent after the browser finishes starting|http://localhost:3001

##WebHook Callback
###Trigger Timing
Triggered after the browser startup task is completed.
###Callback URL
Specified by the `webhook` request parameter.
###Callback Method
POST
###Callback Request Headers
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer AZ4LY7J33IY5NQ7IYVQ5D5BR7B6GNWSG" // Same as the Authorization header in the API request
}
```
###Callback Data
```json
{
  "event": "browser_start",
  "timestamp": 1776147008407,
  "data": {
    "id": "612342716134614477",
    "status": "success",
    "debugPort": 11019,
    "ipCheckPass": true
  }
}
```


## Request Example

```json
{
  "id": "612342716134614477",
  "webhook": "http://localhost:3001"
}
```


## Example response


```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "debugPort": 11001
  }
}
```
### Callback Parameters
| Parameter | Type | Description |
| --- | --- | --- |
| event | string | Event type, fixed as `browser_start` |
| timestamp | number | Callback timestamp |
| data.id | string | Browser ID |
| data.status | string | Launch status: `success`/`failed` |
| data.debugPort | number | Browser debugging port |
| data.ipCheckPass | boolean | Whether the proxy check passed |

## Error Code

Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../Error%20Codes/Browser_Error_Codes.md).


| Error Code | Description |
| --- | --- |
| -1 | Startup failed |
| 43007 | The profile is already in use |
| 43008 | The maximum number of open profiles has been reached |
| 46003 | The profile is not included in the plan |
| 43028 | The sub-user does not have permissions for the profile group |
| 90002 | This profile does not exist. |
| 90003 | Insufficient disk space |

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
