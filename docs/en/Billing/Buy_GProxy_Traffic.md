[toc]

# Buy GProxy Traffic

## API Description

Buy GProxy traffic, charged from the team wallet balance.

Traffic must be a fixed tier.
Traffic options: 5/10/20/50/100/150/200/300/400/500/600/700/800/900/1000/2000/3000/4000/5000 GB. Otherwise the API returns a wrong argument error.

## Request URL

* `https://openapi.geelark.com/open/v1/pay/proxies/buy`

## Request Method

* POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter   | Required | Type    | Description                                 | Example   |
| ----------- | -------- | ------- | ------------------------------------------- | --------- |
| traffic     | yes      | integer | traffic size (GB), must be a valid tier     | 10        |
| promoCode   | no       | string  | promo code                                  | PromoCode |

## Request Example

```
{
    "traffic": 10,
    "promoCode" : "GeeLark666"
}
```

## Response Example

```
{
    "traceId": "A3889654BA84B91CBABF8535B83AEABB",
    "code": 0,
    "msg": "success"
}
```

## Error Codes

Please refer to the [Cloud Phone Error Codes](../Error%20Codes/Cloud_Phone_Error_Codes.md)

| Error Code | Description                              |
| ---------- | ---------------------------------------- |
| 41001      | balance not enough                       |
| 41003 | invalid promo code      |