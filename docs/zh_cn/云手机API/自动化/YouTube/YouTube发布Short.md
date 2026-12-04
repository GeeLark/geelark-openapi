## 请求URL

- `https://openapi.geelark.cn/open/v1/rpa/task/youtubePubShort`


## 请求方法
- POST


## 鉴权

所有请求均为 `POST`，请求头需设置 `Content-Type: application/json`。

必需请求头：

- `traceId`：Version 4 UUID（建议大写）
- **Token 模式：** `Authorization: Bearer YOUR_API_TOKEN`
- **Key 模式：** `appId`、`traceId`、`ts`、`nonce`、`sign`（见 [接口调用说明](../../../使用指南/云手机/接口调用说明.md)）

## 请求参数

| 参数名 | 必选 | 类型 | 说明 |
| --- | --- | --- | --- |
| name | 否 |string| 任务名称，最多128字 |
| remark | 否 |string| 备注，最多200字 |
| scheduleAt | 是 |integer| 计划时间（时间戳）|
| id | 是 |string|云手机id |
| title | 是 |string|标题，最多100字 |
| video | 是 |string|视频，上传视频请参考 [上传临时文件到GeeLark](https://open.geelark.cn/api/upload-getUrl)  |
| sameStyleUrl | 否 |string|同款URL，最多500字 |
| sameStyleVoice | 是 |integer|同款音量，0-100，不传同款URL时传0即可 |
| originalVoice | 是 |integer|原生音量，0-100，不传同款URL时传0即可 |
| isDisclosureMandatory | 否 | bool | 是否强制公开，默认为false |
| coverFirstFrame | 否 | bool | 封面首帧，默认为false  |
| needShareLink | 否 | bool | 是否需要获取分享链接，默认false |

## 请求示例

```json
{
 "name":"test",
 "remark":"test remark",
 "scheduleAt": 1741846843,
 "id":"557536075321468390",
 "title":"title",
 "video": "https://material.geelark.cn/a.mp4",
 "SameStyleUrl": "https://www.abc.com",
 "sameStyleVoice":50,
 "originalVoice":50
}
```

## 响应示例

```json
{
    "traceId": "A4D8BCF69B878A71AC589F5CB1D80EAB",
    "code": 0,
    "msg": "success",
    "data": {
        "taskId": "558017255909123564"
    }
}
```

## 相关接口

- [查询任务](../任务管理/查询任务.md)
- [查询任务详情](../任务管理/查询任务详情.md)
- [取消任务](../任务管理/取消任务.md)

## 错误码

请参阅 [云手机错误码](../../../错误码/云手机错误码.md)；接口特定错误码亦可能出现在响应的 `code` / `msg` 字段中。
