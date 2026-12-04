## Interface description

Used to regroup profiles and assign them to corresponding groups by ID.

## Request URL

- `http://localhost:40185/api/v1/browser/moveGroup`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request parameters

| Parameter name | Must be selected | Type | Example | Description
| --- | --- | --- | --- | --- |
| envIds | Yes | array[string] | ["123456789","987654321"] | browser IDs, up to 100 |
| groupId | Yes | string | "123456789" | group ID, and "0" is moved to ungrouped |

## Request example

```json
{
    "envIds":["123456789","987654321"],
    "groupId":"0"
}
```

## Response examples

```json
{
"traceId": "123456ABCDEF",
    "code": 0,
    "msg": "success",
}
```

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
