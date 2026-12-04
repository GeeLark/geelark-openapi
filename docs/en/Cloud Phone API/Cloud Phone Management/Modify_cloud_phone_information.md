## Interface Description

###  Warning: Do not operate this api while calling the API to start the cloud phone.

- Modify cloud phone information.
- Support modifying the cloud phone name.
- Support modifying the cloud phone remark.
- Support modifying the cloud phone tags.
- Support modifying the cloud phone proxy configuration.
- Support modifying the cloud phone group.
- Support modifying the cloud phone charge mode.
- Support modifying the cloud phone number ( It needs to be in a shutdown state)

## Request URL

- `https://openapi.geelark.com/open/v1/phone/detail/update`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description |
| -------------- | -------- | ------------- | ------------------------- |
| id | Yes | string | Cloud phone ID |
| name | No | string | New cloud phone name, up to 100 characters |
| remark | No | string | New cloud phone remark, up to 1500 characters |
| groupID | No | string | New cloud phone group ID |
| tagIDs | No | array[string] | New cloud phone tag IDs |
| proxyConfig | No | Proxy | New cloud phone proxy config |
|proxyQueryChannel|No|integer|Proxy detection channel, takes effect when using proxyConfig, 1-ip-api, 2-IP2Location, default is 2|
| proxyId | No | string | Proxy Id |
|chargeMode|No|integer|Billing mode, 0-on-demand, 1-monthly, default is on-demand|
| phoneNumber | No | string | custom phone number |

### Proxy 
#### 1.Static Proxy Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| typeId | Yes | integer | Proxy type ID, Please refer to the typeId list| 1 |
| server | Yes | string | Proxy server hostname | server.com |
| port | Yes | integer | Proxy server port | 1234 |
| username | Yes | string | Proxy server username | user |
| password | Yes | string | Proxy server password | password |
|refreshUrl|No|string|Proxy refresh url|http://someaddr|
|autoRefresh|No|integer|auto refresh|0 = disabled (default when omitted); 1 = refresh every hour; 2 = refresh daily|

#### 2.Dynamic Proxy Parameters

Dynamic proxy settings can be configured on the client side first, and then by setting useProxyCfg to true, you can use the already configured information without needing to provide the host, port, and other details again.

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| useProxyCfg | Yes | bool | Whether to use the already configured proxy | true |
| typeId | Yes | integer | Proxy type ID, Please refer to the typeId list | 20 |
| protocol | No | integer | Proxy protocol type: 1 for SOCKS5, 2 for HTTP. | 1 |
| server | No | string | Proxy server hostname | server.com |
| port | No | integer | Proxy server port | 1234 |
| username | No | string | Proxy server username | user |
| password | No | string | Proxy server password | password |
| country | No | string | country, Please refer to [the list of dynamic proxy country codes for possible values.](https://singapore-upgrade.geelark.com/apiResource/proxy-country.txt) | us |
| region | No | string | region, Please refer to the corresponding proxy: [Country Codes](https://singapore-upgrade.geelark.com/apiResource/proxies-country-codes.txt) | Please fill it out based on the proxy you’re using |
| city | No | string | city, Please refer to the corresponding proxy: [Country Codes](https://singapore-upgrade.geelark.com/apiResource/proxies-country-codes.txt) | Please fill it out based on the proxy you’re using |
|sessionType|No|integer|GProxy Session Type:  1  Sticky 2 Rotating, Default 1|1|
|filterMode|No|integer|GProxy FilterMode:  0 MaxPoolSize 1 Quality  2 QualitySpeed 3 Speed, Default|1|


### typeId List
### 1. Static Proxy List

* `1` : socks5
* `2` : http
* `3` : https
* `-1`: Use no proxy. Make sure the client network extension is enabled.

### 2. Dynamic Proxy List

- `21` IPHTML
- `22` kookeey
- `23` Lumatuo(BrightData)
- `24` Proxyma
- `25` SmartProxy
- `26` RolaIP
- `27` NodeMaven
- `29` KookeeyMobile
- `30` GProxy Residential Proxies

## Request Example

```json
{
 "id": "528086284158239744",
 "name": "api update",
 "remark": "api remark",
 "tagIDs": ["528989565877355520", "528989565877289984"],
 "groupID": "528995439832269824",
 "proxyQueryChannel": 1,
 "proxyConfig": {
 "typeId": 1,
 "server": "123.123.123.123",
 "port": 32080,
 "username": "username",
 "password": "password"
 },
 "proxyId": "528989565877355520"
}
```

## Response Example

Success Response

```json
{
 "traceId": "B04B0843BD86D9589AB3BAB6A9EA3D92",
 "code": 0,
 "msg": "success"
}
```

If some tags in the tag list do not exist, there will be `failDetails` data; if none of the tags exist, the request will directly return an error, with the `code` details as shown in the **Error Codes** section below.

```json
{
 "traceId": "8B38AA778DBCD9519FB9B00D8A593DB3",
 "code": 0,
 "msg": "success",
 "data": {
 "failDetails": [
 {
 "code": 43022,
 "id": "52898956587728998",
 "msg": "tag not found"
 }
 ]
 }
}
```

## Response Data Description

| Parameter Name | Type | Description |
| -------------- | ----------------- | -------------------------- |
| failDetails | array[FailDetails] | Tag addition failure info |

### failDetails Tag Addition Failure Info <FailDetails>

| Parameter Name | Type | Description |
| -------------- | ------- | ----------- |
| code | integer | Error code |
| id | integer | Tag ID |
| msg | string | Error msg |

## Error Codes

Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| ---------- | ---------------------------------- |
| 42001 | Cloud phone does not exist |
| 43022 | Tag does not exist |
| 43032 | Group does not exist |
| 45003 | Proxy region not allowed |
| 45004 | Proxy check failed, check config |
| 45008 | Proxy type not allow |