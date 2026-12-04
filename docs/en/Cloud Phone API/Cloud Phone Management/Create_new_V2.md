## API Description

- The Basic plan supports the creation of only one cloud phone at a time, while the Pro plan supports batch creation.
- Supports model selection. Please first call the cloud phone brand list API to obtain supported brand model information.
- Proxy information, added proxy, dynamic proxy must specify one, added proxy is used first, followed by proxy information.

## Request URL

- `https://openapi.geelark.com/open/v1/phone/addNew`

## Request Method

- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| mobileType | Yes | string | Cloud phone type, can be set</br>Android 9</br>Android 10</br>Android 11</br> Android 12</br> Android 13</br> Android 14</br> Android 15</br>Android 16 | Android 10 |
|chargeMode|No|integer|Billing mode, 0-on-demand, 1-monthly, default is on-demand|0|
|region|No|string|Specify the cloud phone server location. Optional parameters: cn(China), sgp(Singapore), us(United States)| cn|
|data|Yes|array[EnvRowApi]|Profile parameter array, up to 100|Reference Request Example|

### Profile parameter <EnvRowApi>

| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| mobileType | Yes | string | Cloud phone type, can be set</br>Android 9</br>Android 10</br>Android 11</br> Android 12</br> Android 13</br> Android 14</br> Android 15</br>Android 16</br>Optional. Falls back to the mobileType above if not specified. | Android 10 |
|profileName|Yes|string|Cloud Phone Name|myPhone|
|proxyInformation|No|string|Proxy information, supports http, https, socks5 types; If you are using no proxy, set this field to "LocalNetwork" and make sure the client network extension is enabled|socks5://AD00xx004:3000xxx0002@100.200.200.100:30000|
|refreshUrl|No|string|Proxy refresh url|http://someaddr|
|proxyQueryChannel|No|integer|Proxy detection channel, takes effect when using proxyInformation, 1-ip-api, 2-IP2Location, default is 2|2|
|proxyNumber|No|integer|The serial number of the added proxy|1|
|dynamicProxy|No|string|Saved dynamic proxy, can be set IPHTML/kookeey/Luminati(BrightData)/rolaip/Proxyma/DECODO/NodeMaven/kookeeyMobile/GProxyResidential|NodeMaven|
|dynamicProxyLocation|No|string| Dynamic proxy country, required when specifying a dynamic proxy. Please refer to [the list of dynamic proxy country codes for possible values.](https://singapore-upgrade.geelark.com/apiResource/proxy-country.txt) | us |
| mobileRegion | No | string | Cloud phone region. If not specified, it will follow the proxy. Please refer to [Cloud Phone Region List](https://singapore-upgrade.geelark.com/apiResource/region.txt) | USA-US |
| mobileProvince | No | string | State. Only the United States is currently supported. Please refer to [State-City Mapping Table](https://singapore-upgrade.geelark.com/apiResource/timezone.json)| Alabama |
| mobileCity | No | string | City. Only the United States is currently supported. Please refer to [State-City Mapping Table](https://singapore-upgrade.geelark.com/apiResource/timezone.json)| Abbeville |
|mobileLanguage|No|string|The language of the cloud phone. If you set baseOnIP, it will be based on the proxy settings. If you set default or do not set it, it will be in English. For custom language values, please refer to the [Language List](https://singapore-upgrade.geelark.com/apiResource/language.txt).|default|
|profileGroup|No|string|Group name, if it does not exist, create a new one automatically|myGroup|
|profileTags|No|array[string]|Tag name, if it does not exist, create a new one automatically|Reference Request Example |
|profileNote|No|string|Remark|remark|
| surfaceBrandName | No | string | Mobile phone brand, get from the [brand list API](https://open.geelark.com/api/phone-brand-list "brand list API") or [custom brand list API](https://open.geelark.com/api/phone-brand-teamList "custom brand list API"), and the brand model should be transmitted at the same time | samsung |
| surfaceModelName | No | string | Mobile phone model, get from the [brand list API](https://open.geelark.com/api/phone-brand-list "brand list API") or [custom brand list API](https://open.geelark.com/api/phone-brand-teamList "custom brand list API"), and the brand model should be transmitted at the same time | Galaxy S23 |
| isTeamBrand | No | bool | Whether it is the team brand model. If true, the brand model must also be passed. | true |
| netType | No | integer | Networking. 0-Wi-Fi, 1-Mobile. Only supported on Andorid 12/Andorid 13/Andorid 14/Andorid 15/Andorid 16. Default to mobile network | 0 |
| phoneNumber | No | string | Mobile phone number, automatically generated if empty | +66817806147 |
| phoneName | No | string | Device name, automatically generated by default, not supported in Android 9/11. | myDevice |
|wifiId|No|string|wifi name, limit: 16 characters|TP-link|
| protocol | No | int | GProxy protocol type: 1 socks5，2 http. Default socks5 | 1 |
|sessionType|No|integer|GProxy Session Type:  1  Sticky 2 Rotating, Default 1|1|
|filterMode|No|integer|GProxy FilterMode:  0 MaxPoolSize 1 Quality  2 QualitySpeed 3 Speed, Default|1|



## Request Example
```json
{
  "mobileType": "Android 12",
  "chargeMode": 0,
  "data": [
    {
      "profileName": "myPhone",
      "proxyInformation": "socks5://AD00xx004:3000xxx0002@100.200.200.100:30000",
	  "proxyQueryChannel": 1,
      "mobileLanguage": "default",
      "profileGroup": "myGroup",
      "profileTags": ["myTag"],
      "profileNote": "remark"
    }
  ]
}
```


## Response Example

```json
{
    "traceId": "123456ABCDEF",
    "code": 0,
    "msg": "success",
    "data": {
        "totalAmount": 1,
        "successAmount": 1,
        "failAmount": 0,
        "details": [
            {
                "index": 1,
                "code": 0,
                "msg": "success",
				"id": "497652752864775437",
                "profileName": "22 ungrouped",
                "envSerialNo": "22",
				"equipmentInfo": {
					"countryName": "Thailand",
					"phoneNumber": "+66877382166",
					"enableSim": 1,
					"imei": "863406055475987",
					"osVersion": "Android 11.0",
					"wifiBssid": "1C:1D:67:B1:C1:76",
					"mac": "9C:A5:C0:5F:C5:AD",
					"bluetoothMac": "D0:15:4A:5B:7E:AE",
					"timeZone": "Asia/Bangkok"
			 	}
            }
        ]
    }
}
```

## Response Data Description

| Parameter Name | Type | Description |
| --- | --- | --- |
| totalAmount | integer | Total number of cloud phones created |
| successAmount | integer | Number of successful creations |
| failAmount | integer | Number of failed creations |
| details | array | Creation response details |

### details Creation Response

| Parameter Name | Type | Description |
| --- | --- | --- |
| index | integer | Creation index |
| code | integer | Result code, 0 for success |
| msg | string | Result message |
| id | string | Cloud phone ID |
| profileName | string | Cloud phone name |
| envSerialNo | string | Cloud phone serial number |
| equipmentInfo  | EquipmentInfo    | cloud phone equipment info |

#### equipmentInfo Cloud phone equipment info <EquipmentInfo>

| Parameter Name | Type | Description |
| ----------- | -----------|----------- |
| countryName | string | country name |
| phoneNumber | string | phone number |
| enableSim | integer | is Sim enable : 0 unable 1 enable |
| imei | string | IMEI |
| osVersion | string | system version |
| wifiBssid | string | Wi-Fi MAC Address |
| mac | string | phone Wi-Fi MAC Address |
| bluetoothMac | string | bluetooth Mac Address |
| timeZone | string | timezone |
|deviceBrand|string|brand|
|deviceModel|string|model|

## Error Codes

Below are specific error codes for this interface. For other error codes, please refer to [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| --- | --- |
| 44001 | Batch creation is not allowed, please upgrade to the Pro plan |
| 44002 | Batch creation is not allowed, cloud phone creation limit reached for the plan |
| 44004 | Batch creation is not allowed, maximum daily cloud phone creation limit reached |
| 43029 | The selected cloud phone model is under maintenance, please try again later |
| 45005 | Incorrect time zone setting on the cloud phone |
| 50000 | Unknown error |