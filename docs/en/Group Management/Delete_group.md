## Interface Description

- Delete the corresponding groups.

## Request URL

- `https://openapi.geelark.com/open/v1/group/delete`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type          | Description           | Example           |
| -------------- | -------- | ------------- | --------------------- | ----------------- |
| ids            | Yes      | array[string] | List of group IDs to delete | Refer to Request Example |

## Request Example

```json
{
  "ids": ["528994851237200896", "528994851237135360", "528984285433037824"]
}
```

## Response Example

```json
{
  "traceId": "AA69C5B4938EDB00920099719D58C8A9",
  "code": 0,
  "msg": "success",
  "data": {
    "totalAmount": 3,
    "successAmount": 2,
    "failAmount": 1,
    "failDetails": [
      {
        "code": 43032,
        "id": "528984285433037824",
        "msg": "group not found"
      }
    ]
  }
}
```

## Response Data Description

| Parameter Name | Type              | Description          |
| -------------- | ----------------- | -------------------- |
| totalAmount    | integer           | Total delete requests |
| successAmount  | integer           | Total successes      |
| failAmount     | integer           | Total failures       |
| failDetails    | array[FailDetails] | Failure details      |

### failDetails Failure Info <FailDetails>

| Parameter Name | Type    | Description |
| -------------- | ------- | ----------- |
| code           | integer | Error code  |
| id             | string  | Group ID    |
| msg            | string  | Error msg   |

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 43032      | Group does not exist               |
| 43035      | Operation not allowed on ungrouped |