## Interface Description

- Create groups with specified **name and remark (optional)**.
- Support batch creation.

## Request URL

- `https://openapi.geelark.com/open/v1/group/add`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type             | Description           | Example           |
| -------------- | -------- | ---------------- | --------------------- | ----------------- |
| list           | Yes      | array[GroupItem] | Group data list       | Refer to Request Example |

### list Data List <GroupItem>

| Parameter Name | Required | Type   | Description | Example |
| -------------- | -------- | ------ | ----------- | ------- |
| name           | Yes      | string | Group name, up to 50 characters  | tag     |
| remark         | No       | string | Group remark, up to 500 characters| remark  |

## Request Example

```json
{
  "list": [
    {
      "name": "group"
    },
    {
      "name": "groupRemark",
      "remark": "remark"
    },
    {
      "name": "groupInvalid"
    }
  ]
}
```

## Response Example

```json
{
  "traceId": "AA6849499B949BDCBD7FA792AB1981A5",
  "code": 0,
  "msg": "success",
  "data": {
    "totalAmount": 3,
    "successAmount": 2,
    "failAmount": 1,
    "successDetails": [
      {
        "id": "528994851237135360",
        "name": "group"
      },
      {
        "id": "528994851237200896",
        "name": "groupRemark",
        "remark": "remark"
      }
    ],
    "failDetails": [
      {
        "code": 43031,
        "name": "groupInvalid",
        "msg": "group existed"
      }
    ]
  }
}
```

## Response Data Description

| Parameter Name | Type               | Description          |
| -------------- | ------------------ | -------------------- |
| totalAmount    | integer            | Total requests       |
| successAmount  | integer            | Total successes      |
| failAmount     | integer            | Total failures       |
| successDetails | array[SuccessDetails] | Success details      |
| failDetails    | array[FailDetails]   | Failure details      |

### successDetails Success Info <SuccessDetails>

| Parameter Name | Type   | Description          |
| -------------- | ------ | -------------------- |
| id             | string | Group ID             |
| name           | string | Group name           |
| remark         | string | Remark (not shown if empty) |

### failDetails Failure Info <FailDetails>

| Parameter Name | Type    | Description |
| -------------- | ------- | ----------- |
| code           | integer | Error code  |
| name           | string  | Group name  |
| msg            | string  | Error msg   |

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 43030      | Group name is empty                |
| 43031      | Group name already exists          |