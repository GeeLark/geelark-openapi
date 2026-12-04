## Interface Description
For anyone who want to integrate the 1st and world's best cloud phone, feel free to do it. Contact us if you need any help regarding integration. You can Customize the brand name, brand logo, sidebar entrance, QR code domain name, etc.

Before starting, you should know the following steps:
 1. Have a plan for GeeLark with profiles>=50
 2. Call the [OEM/White Label API](https://open.geelark.com/api/phone-customization "OEM/White Label API") to set OEM/Whilte Label information
 3. Call the [Create Profile API](https://open.geelark.com/api/phone-addNew "Create Profile API") to create a new cloud phone
 4. Call the [Start Profile API](https://open.geelark.com/api/phone-start "Start Profile API") to open a cloud phone. You will see all the OEM/White Label information you have set. This endpoint will return a URL parameter, which you can open in your browser to access your cloud phone



## Request URL


- `https://openapi.geelark.com/open/v1/phone/customization`


## Request Method


- POST



## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters


| Parameter Name | Required | Type          | Description           | Example           |
| -------------- | -------- | ------------- | --------------------- | ----------------- |
| title | No | string | Title, maximum length 64 bytes. If not provided or left empty, the original value remains unchanged. |  Refer to Request Example |
| logo | No | string |Logo URL, maximum length 255 bytes. If not provided or left empty, the original value remains unchanged.|  Refer to Request Example |
| hideHeader | No | bool | Whether to hide the header at the top of the cloud phone. Defaults to false if not provided|  false|
|mirrorUrl|No|string|The QR code and the url opened on the phone's browser in the "Mirror" entrance, limited to 255 characters. if set this value, GeeLark will display the url in the "Mirror" entrance (as shown picture blow).![demo](https://singapore-upgrade.geelark.cn/en_mirror_url_demo.png "demo") When open this url, please redirect to https://mobile.geelark.com/mobile.html with all parameters (it is recommended to use a iframe) )|Refer to Request Example|
| toolBarSettings | No | array[ToolBarSettings] | Control whether the toolbar entrance on the side of the cloud phone should displayed. If not set, all will be displayed by default.The display order of the menu matches the order in which the parameters are passed. The positions of Network quality and App Store indicator are fixed by default and cannot be modified. | See request example |
|hideSidebar|No|bool|Whether to hide the sidebar. Defaults to false if not specified.|true|
|customDomain|No|string|Custom domain name. Maximum length: 255 characters. Do not include the http:// or https:// prefix. Example: phone.example.com. For instructions on configuring a custom domain, please refer to [OEM Custom Domain](https://open.geelark.com/api/OEM-custom-domain) |phone.example.com|

### mirrorUrl
If set the 'mirrorUrl' as `https://www.xxx.com/mobile.html`  the link in 'Mirror' entrance will be 
`https://www.xxx.com/mobile.html?s=xxx&localeCode=xxx` 
When users access this link, you need to embed an iframe on the current page and set the src attribute to 
`https://mobile.geelark.com/mobile.html?s=xxx&localeCode=xxx` 
Then user can open this profile

### ToolBarSettings
| Parameter | Type | Description |
| --- | --- | --- |
| toolBar | string | Toolbar item name. Refer to the item descriptions below. |
| visible | bool | Whether to display the item. If omitted or set to false, the item will not be displayed. |
| iconUrl | string | Icon URL, maximum length 255 bytes; if not provided or left empty, the original value will remain unchanged; supported formats: SVG, PNG, JPG (SVG is recommended). Recommended size: 16×16 |

#### Toolbar Item Descriptions
*   `networkQuality`: Network quality indicator
*   `rotate`: Rotate
*   `screenshot`: Screenshot
*   `upload`: File upload
*   `library`: library. This setting takes effect only when upload is visible; hiding it is effective only in that case.
*   `volumeUp`: Volume up
*   `volumeDown`: Volume down
*   `speedUp`: Speed up
*   `detection`: Network detection
*   `quality`: Video quality
*   `restart`: Restart
*   `appStore`: Application (management)
*   `qcode`: QR code
*   `export`: Export
*   `timing`: Timer
*   `liveStreaming`: Live streaming (recording)
*   `clear`: Clear
*   `teamApp`: Team's applications
*   `coordinate`: Get coordinate


## Request Example
```json
{
    "logo": "https://material.geelark.cn/user-upload/banner0903_cn.jpg",
    "title": "GeeLark",
    "hideHeader": false,
    "mirrorUrl": "https://www.abcd.com/mirror/url",
	"toolBarSettings": [
        {
            "toolBar": "networkQuality",
            "visible": false
        },
		 {
            "toolBar": "rotate",
            "visible": false
        },
		 {
            "toolBar": "screenshot",
            "visible": false
        },
		 {
            "toolBar": "upload",
            "visible": true
        },
		 {
            "toolBar": "library",
            "visible": false
        },
		 {
            "toolBar": "volumeUp",
            "visible": false
        }
    ]
}
```


## Response Example


```json
{
    "traceId": "ADD9A7489BB2198DBC0FB37082684CB0",
    "code": 0,
    "msg": "success"
}
```



## Error Codes


Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).


| Error Code | Description                        |
| ---------- | ---------------------------------- |
| 40015 | Permission limit |
| 60003 | Illegal url |
| 60004 | Invalid file format |