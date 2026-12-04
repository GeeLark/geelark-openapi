API Description
---------------

Install patches. Supports Android 12/13/14/15/16.

Android 12/13/15 use the existing installation method. Android 14/16 use the apmt installation method and require two additional parameters: `patchName` and `targetApp`.

Request URL
-----------

*   `https://api.geelark.com/open/v1/phone/patch/install`
    

Request Method
--------------

*   POST
    

Request Parameters
------------------

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| apkURL | Yes | string | Application installation file URL (Android 12/13/15 support APK and XAPK; Android 14/16 support APK only).  | [https://material.geelark.cn/user-upload/495622401615203830/apk/uCeztwvXpswsHPH5WFht.apk](https://material.geelark.cn/user-upload/495622401615203830/apk/uCeztwvXpswsHPH5WFht.apk) |
| id | Yes | string | Cloud phone ID | 493188646250219877 |
| patchName | Required for Android 14/16 | string | Patch name, 1–64 characters. Only letters, numbers, underscores, and hyphens are allowed. Cannot start with a hyphen. | geelarkpatch |
| targetApp | Required for Android 14/16 | string | Target application package name for Hook, up to 128 characters. Set to system for System Hook; the backend automatically converts it to android. | com.abc |

Request Examples
----------------

Install a patch on Android 14/16:

    {
        "apkURL": "https://material.geelark.cn/user-upload/495622401615203830/apk/uCeztwvXpswsHPH5WFht.apk",
        "id": "493188646250219877",
        "patchName": "geelarkpatch",
        "targetApp": "com.abc"
    }

Install a patch on Android 12/13/15:

    {
        "apkURL": "https://material.geelark.cn/user-upload/495622401615203830/apk/uCeztwvXpswsHPH5WFht.apk",
        "id": "493188646250219877"
    }

Response Body Description
-------------------------

| Parameter | Type | Description |
| --- | --- | --- |
| taskId | string | Task ID used to query the upload and installation status |

Response Example
----------------

    {
        "traceId": "B82825D58F85FB31B755BD6CA32A30A9",
        "code": 0,
        "msg": "success",
        "data": {
            "taskId": "1830906144634757120"
        }
    }

Error Codes
-----------

For error codes, please refer to the [API Call Instructions](https://showdoc.geelark.cn/web/#/602813388/101527801).