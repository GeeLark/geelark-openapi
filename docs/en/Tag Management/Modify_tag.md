## Interface Description

- Modify tag information including name and color.

**Refer to the Create Tag API for the list of tag colors.**

## Request URL

- `https://openapi.geelark.com/open/v1/tag/update`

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
| list           | Yes      | array[Tag] | Array of tags to update | Refer to Request Example |

### list Modify Tag Array <Tag>

| Parameter Name | Required | Type   | Description | Example           |
| -------------- | -------- | ------ | ----------- | ----------------- |
| id             | Yes      | string | Tag ID      | Refer to Request Example |
| name           | No       | string | New tag name, up to 30 characters| Refer to Request Example |
| color          | No       | string | New tag color| Refer to Request Example |

- If the tag information includes a name, it cannot be an empty string.

## Request Example

```json
{
  "list": [
    {
      "id": "528989565894198272",
      "name": "tagEmptyUpdate",
      "color": "red"
    },
    {
      "id": "528994200482481152",
      "name": "tagUpdate",
      "color": "red"
    }
  ]
}
```

## Response Example

```json
{
  "traceId": "B178151A9586E88195C4BF1493BBC98B",
  "code": 0,
  "msg": "success",
  "data": {
    "totalAmount": 2,
    "successAmount": 2,
    "failAmount": 0
  }
}
```

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 43020      | Tag name is empty                  |
| 43022      | Tag does not exist                 |
| 43023      | Tag color not supported            |