Query Patch Installation Status
===============================

API Description
---------------

Query the patch installation status. This API supports Android 12/13/14/15/16.

*   **Android 12/13/15:** Supports querying by either `patchId` or `taskId`.
    
*   **Android 14/16:** Only supports querying by `taskId`. Querying by `patchId` is not supported.
    

Request URL
-----------

`https://api.geelark.com/open/v1/phone/patch/install/status`

Request Method
--------------

*   POST
    

Request Parameters
------------------

| Parameter | Required | Type | Description | Example |
| --- | --- | --- | --- | --- |
| type | Yes | int | Query type: 1 = Query by `patchId` (Android 12/13/15 only); 2 = Query by `taskId` (Android 12/13/14/15/16) | 1 or 2 |
| patchId | No | string | Patch ID. Required when `type` is 1. Not supported on Android 14/16. | sdktest |
| id | No | string | Cloud phone ID. Required when `type` is 1. | 532930887177274368 |
| taskId | No | string | Task ID. Required when `type` is 2. | 1830906144634757120 |

Request Examples
----------------

**Android 14/16 — Query by taskId:**

    {
      "type": 2,
      "taskId": "1830906144634757120"
    }

**Android 12/13/15 — Query by patchId:**

    {
      "type": 1,
      "patchId": "sdktest",
      "id": "532930887177274368"
    }

Response Data Description
-------------------------

| Parameter | Type | Description |
| --- | --- | --- |
| status | int | Installation status: 0 = Installing; 1 = Installation successful; 2 = Upload failed; 3 = Execution failed or installation success could not be confirmed |

Response Example
----------------

    {
      "traceId": "B9C9A787A1B559A6B883A171A7EA129B",
      "code": 0,
      "msg": "success",
      "data": {
        "status": 1
      }
    }

Error Codes
-----------

The following error code is specific to this API. For other error codes, please refer to the [API Call Instructions](https://showdoc.geelark.cn/web/#/602813388/101527801).

| Error Code | Description |
| --- | --- |
| 42007 | The corresponding task does not exist. |