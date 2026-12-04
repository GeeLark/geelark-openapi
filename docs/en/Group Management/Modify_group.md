## Interface Description

- Modify group information including name and remark.

## Request URL

- `https://openapi.geelark.com/open/v1/group/update`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type       | Description           | Example           |
| -------------- | -------- | ---------- | --------------------- | ----------------- |
| list           | Yes      | array[Group] | Group data            | Refer to Request Example |

### list Group Data <Group>

| Parameter Name | Required | Type   | Description | Example           |
| -------------- | -------- | ------ | ----------- | ----------------- |
| id             | Yes      | string | Group ID    | Refer to Request Example |
| name           | No       | string | New group name, up to 50 characters| Refer to Request Example |
| remark         | No       | string | New group remark, up to 500 characters| Refer to Request Example |

- If `name` is provided, it cannot be an empty string.

## Request Example

```json
{
  "list": [
    {
      "id": "528995439832269824",
      "name": "newGroupRemark",
      "remark": "update remark"
    }
  ]
}
```

## Response Example

```json
{
  "traceId": "B068F85E849B683291AE8ECCBB7B3DB9",
  "code": 0,
  "msg": "success",
  "data": {
    "totalAmount": 1,
    "successAmount": 1,
    "failAmount": 0
  }
}
```

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 43030      | Group name is empty                |
| 43032      | Group does not exist               |
| 43035      | Operation not allowed on ungrouped |