## API Description

Upgrade the current plan. Downgrades must be completed in the GeeLark client.

## Request URL

* `https://openapi.geelark.com/open/v1/pay/plan/upgrade`

## Request Method

* POST

## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter | Required | Type | Description | Example |
| ----------- | -------| -----------|----------- |--------- |
| profilesId   | yes     |   string  | Plan ID. Obtain it from Get Plan List. | 497540679501610040 |
|parallelsNum|yes|integer| Number of parallel sessions; must be at least the current plan’s value. | 1 |
|monthlyRentalNum|yes|integer|Number of monthly rental slots; must be at least the current plan’s value.| 1  |
|days|no|integer| Required if the plan has expired. Allowed values: 30, 90, 180, or 360.| 30 |
|promoCode|no|string|promo code| PromoCode |

## Request Example

```json
{
    "profilesId": "497540679501610040",
    "parallelsNum":1,
    "monthlyRentalNum" : 1
}
```

## Response Example

```json
{
    "traceId": "A3889654BA84B91CBABF8535B83AEABB",
    "code": 0,
    "msg": "success"
}
```

## Response Data Description

| Field | Type | Description |
| --- | --- | --- |
| traceId | string | Request identifier |
| code | integer | `0` = success |
| msg | string | Status message |
| data | object | Response payload (see example) |

## Error Codes

See [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md). Interface-specific codes may also appear in the response `msg` / `code` fields.
