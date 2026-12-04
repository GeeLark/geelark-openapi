[toc]

# Account Video Data


## Request URL


* `https://openapi.geelark.com/open/v1/analytics/accounts/videoList`


## Request Method


* POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Interface Description


Fetch the video data list of an account by account ID. Only TikTok accounts are supported.


## Request Parameters


| Parameter Name | Required | Type    | Description                                                                                                                        | Example         |
| -------------- | -------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| accountId      | Yes      | string  | Account ID,The id field of [Get account data](https://open.geelark.com/api/analytics-data)                                                                                                                             | 581465531480044822 |
| sortType       | No       | integer | Sort type: 0 - Latest, 1 - Trending. Default: 0                                                                                     | 0               |
| sortField      | No       | string  | Data sort field: createTime / diggCount / playCount / commentCount / collectCount / shareCount. Empty means no sorting                | playCount       |
| sortOrder      | No       | string  | Sort order: asc - ascending, desc - descending. Default: desc                                                                       | desc            |


## Request Example


```
{
    "accountId": "581465531480044822",
    "sortType": 0,
    "sortField": "playCount",
    "sortOrder": "desc"
}
```


## Response Data Description


| Parameter Name | Type        | Description                                                              |
| -------------- | ----------- | ------------------------------------------------------------------------ |
| items          | array[item] | Video data list. Returns an empty array when the account is invalid      |


## Response Data Description <item>


| Parameter Name | Type    | Description   |
| -------------- | ------- | ------------- |
| awemeId        | string  | Video ID      |
| desc           | string  | Video title   |
| cover          | string  | Cover URL     |
| createTime     | integer | Publish time  |
| playCount      | integer | Play count    |
| diggCount      | integer | Like count    |
| commentCount   | integer | Comment count |
| collectCount   | integer | Save count    |
| shareCount     | integer | Share count   |


## Response Example


```
{
    "traceId": "B8899554AA90BB168406A5CB8A089AB2",
    "code": 0,
    "msg": "success",
    "data": {
        "items": [
            {
                "awemeId": "7437xxxxxxxxxxxx",
                "desc": "video title",
                "cover": "https://p16-sign-va.tiktokcdn.com/xxx.webp",
                "createTime": 1756110064,
                "playCount": 1000,
                "diggCount": 200,
                "commentCount": 30,
                "collectCount": 50,
                "shareCount": 10
            }
        ]
    }
}
```


## Error Codes


The following are interface-specific error codes. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md)


| Error Code | Description                                                                 |
| ---------- | --------------------------------------------------------------------------- |
| 40004      | Parameter validation failed (including accounts not on the TikTok channel)  |
| 40005      | Account not found                                                           |
| 40007      | Too many requests in a short time                                           |
| 43002      | Please upgrade to the Pro package before using it                           |