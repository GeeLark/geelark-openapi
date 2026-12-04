## Interface Description


Update profile information, including account credentials and cookies, proxy information, fingerprint settings, extension categories, and more.



## Request URL


- `http://localhost:40185/api/v1/browser/update`



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Browser/Request_Instructions.md))

## Request method



- POST



## Request Parameters



| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| id | Yes | string | Profile id | 497548067550006541 |
| serialName | No | string | Profile name. If left blank, no change. Maximum 100 characters. | myBrowser |
| groupId | No | string | Profile group id. If omitted, no change. If left blank, the Profile is marked as ungrouped. | 497548067550006541 |
| extGroup | No | string | Extension category ID. If omitted or passed as an empty string, the team extensions will be used.please refer to [Get Browser Extension Category List](https://open.geelark.com/api/browser-extgroup-list)   | 497548067550006541 |
| tagIds | No | array[string] | Profile tag ids. If omitted, no change. If left blank, the profile is marked as untagless. | ["497548067550006541"] |
| remark | No | string | Profile remark. Maximum 1500 characters. If left blank, no change. | myRemark |
| cookie | No | string | Cookie. Supports JSON and Netscape formats. | [{"domain":".example.com","expires":"2025-12-31T23:59:59Z","httpOnly":true,"name":"SESSION_ID","path":"/","sameSite":"Lax","secure":true,"value":"a1b2c3d4e5f67890abcdef1234567890"}] |
| accountPlatform | No | string | Account platform. Will not be changed if not passed. Only supports https://www.tiktok.com/, https://www.facebook.com/ | https://www.tiktok.com/ |
| accountUsername | No | string | Account username. Valid only when accountPlatform is valid. | myUser |
| accountPassword | No | string | Account password. Valid only when accountPlatform is valid. | myPass |
| accountTOTPSecret | No | string | Account 2FA key, only effective if accountPlatform is valid. If not provided, it will not be changed; if empty, it will be left blank. | 7J64V3P3E77J3LKNUGSZ5QANTLRLTKVL |
| openLastPage | No | integer | Restore last access, 1-Yes, 2-No | 1 |
| openSpecPage | No | integer | Open specified URL, 1-Yes, 2-No | 1 |
| openTabs | No | string | Opens the specified webpages. Separate multiple pages with ";". If not passed, no changes will be made. | http://www.b.com |
| browserOs | No | integer | Operating system. If not passed, no changes will be made. 1-win, 2-mac | 1 |
| browserUa | No | string | UserAgent. If not passed, no changes will be made. | Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.7103.93 Safari/537.36 |
| simulateConfig | No | SimulateConfig | Simulate configuration. If not passed, no changes will be made. | See SimulateConfig |
| proxyId | No | string | Proxy ID. Used first. If neither proxyId nor proxyConfig is passed, no changes will be made to the proxy. | 497548067550006541 |
| proxyConfig | No | BrowserApiAddProxy | Proxy information. If neither proxyId nor proxyConfig is passed, the proxy will not be modified. | See BrowserApiAddProxy |
| browserStartArg | No | string | Startup parameters; if not passed, they will not be modified. | -disable-popups |


###  Simulation Configuration SimulateConfig


| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| timeZone | Yes | object | Time zone | - |
| timeZone.switcher | Yes | integer | 1: Matched by IP address, 2: Custom, 3: Local time zone | 2 |
| timeZone.value | Yes | string | Custom value, refer to [Browser Timezone](https://singapore-upgrade.geelark.cn/apiResource/browser_timezone.txt) | GMT-12:00 Etc/GMT+12 |
| language | Yes | object | Language | - |
| language.switcher | Yes | integer | 1: Matched by IP address, 2: Custom | 2 |
| language.value | Yes | string | Custom value, multiple values separated by commas, refer to [Browser Language](https://singapore-upgrade.geelark.cn/apiResource/browser_language.txt) | Albanian |
| resolution | Yes | object | Resolution | - |
| resolution.switcher | Yes | integer | 1: Random, 2: Custom, 3: Default | 2 |
| resolution.value | Yes | string | Custom value, refer to [browser resolution](https://singapore-upgrade.geelark.cn/apiResource/browser_resolution.txt) | 750*1334 |
| webRtc | yes | object | WebRTC | - |
| webRtc.switcher | yes | integer | 1: Privacy, 2: Replace, 3: True, 4: Disable | 1 |
| geoLocation | yes | object | Geolocation | - |
| geoLocation.switcher | yes | integer | 1: Ask, 2: Disable, 3: Allow | 1 |
| geoLocation.baseOnIp | yes | bool | Match based on IP | true |
| geoLocation.longitude | yes | integer | Latitude | 10 |
| geoLocation.latitude | yes | integer | Longitude | 20 |
| geoLocation.accuracy | yes | integer | Accuracy (meters) | 10 |
| canvas | yes | object | Canvas | - |
| canvas.switcher | yes | integer | 1: Noise, 2: True | 1 |
| webglImage | yes | object | WebGL Image | - |
| webglImage.switcher | Yes | integer | 1: Noise, 2: Real | 1 |
| hardware | Yes | object | Hardware Acceleration | - |
| hardware.switcher | Yes | integer | 1: Default, 2: Enabled, 3: Disabled | 1 |
| audioContext | Yes | object | AudioContext | - |
| audioContext.switcher | Yes | integer | 1: Noise, 2: Disabled | 1 |
| mediaDevice | Yes | object | Media Device | - |
| mediaDevice.switcher | Yes | integer | 1: Noise, 2: Disabled | 1 |
| clientRects | Yes | object | ClientRects | - |
| clientRects.switcher | Yes | integer | 1: Noise, 2: Disabled | 1 |
| speechVoise | Yes | object | SpeechVoices | - |
| speechVoise.switcher | Yes | integer | 1: Noise, 2: Off | 1 |
| hardwareConcurrency | Yes | integer | Hardware concurrency | 26 |
| memoryDevice | Yes | integer | Device memory | 8 |
| doNotTrack | Yes | integer | Do Not Track 0: Default, 1: On, 2: Off | 2 |
| bluetooth | Yes | object | Bluetooth | - |
| bluetooth.switcher | Yes | integer | 1: Privacy, 2: True | 1 |
| battery | Yes | object | Battery | - |
| battery.switcher | Yes | integer | 1: Privacy, 2: True | 1 |
| portScanProtection | Yes | object | Port scan protection | - |
| portScanProtection.switcher | Yes | integer | 1: Enable, 2: Disable | 1 |
| portScanProtection.value | Yes | string | Ports allowed to be scanned, comma separated | 80 |


### Proxy Information BrowserApiAddProxy


| Parameter Name | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| typeId | yes | integer | Proxy type ID. -1 represents a direct connection. | 1 |
| server | no | string | Proxy host | server.com |
| port | no | integer | Proxy port | 1234 |
| username | no | string | Proxy username | user |
| password | no | string | Proxy password | password |
| country | no | string | Dynamic proxy country | us |
| region | no | string | Dynamic proxy region | alabama |
| city | no | string | Dynamic proxy city | mobile |
| useProxyCfg | no | bool | Whether to use the configured dynamic proxy. | true |
| protocol | no | integer | Dynamic proxy protocol. 1 represents socks5, 2 represents http. | 1 |
|sessionType|no|integer|GProxy Session Type:  1  Sticky 2 Rotating, Default 1|1|
|filterMode|no|integer|GProxy FilterMode:  0 MaxPoolSize 1 Quality  2 QualitySpeed 3 Speed, Default|1|


### Proxy type id


- `-1` Direct connection
- `1` socks5
- `2` http
- `3` https
- `20` IPIDEA Proxy
- `21` IPHTML Proxy
- `22` kookeey Proxy
- `23` Lumatuo Proxy
- `30` GProxy Residential Proxies



## Request Example



```json
{
    "id":"497548067550006541",
	"extGroup": "497548067550006541",
    "simulateConfig":{
        "timeZone": {
            "switcher": 2,
            "value": "GMT-12:00 Etc/GMT+12"
        },
        "language": {
            "switcher": 2,
            "value": "Albanian"
        },
        "resolution": {
            "switcher": 2,
            "value": "750*1334"
        },
        "webRtc":{
            "switcher":1
        },
        "geoLocation":{
            "switcher":1,
            "baseOnIp":true,
            "longitude":20,
            "latitude":10,
            "accuracy":1
        },
        "canvas":{
            "switcher":1
        },
        "webglImage":{
            "switcher":1
        },
        "hardware":{
            "switcher":1
        },
        "audioContext":{
            "switcher":1
        },
        "mediaDevice":{
            "switcher":1
        },
        "clientRects":{
            "switcher":1
        },
        "speechVoise":{
            "switcher":1
        },
        "hardwareConcurrency":26,
        "memeryDevice":8,
        "doNotTrack":2,
        "bluetooth":{
            "switcher":1
        },
        "battery":{
            "switcher":1
        },
        "portScanProtection":{
            "switcher":1,
            "value":"80"
        }
    }
}
```



## Example response



```json
{
  "traceId": "123456ABCDEF",
  "code": 0,
  "msg": "success"
}
```



## Error Code



Below are specific error codes for this interface. For other error codes, please refer to [Browser Error Codes](../../Error%20Codes/Browser_Error_Codes.md).



| Error Code | Description |
| --- | --- |
| 45006 | Proxy information error |
| 45003 | Proxy not allowed |
| 45004 | Proxy verification failed |
| 43028 | The sub-user does not have permissions for this profile group |

## Error Codes

See [error codes](../../Error%20Codes/Browser_Error_Codes.md). Endpoint-specific codes may also appear in the response `code` / `msg` fields.
