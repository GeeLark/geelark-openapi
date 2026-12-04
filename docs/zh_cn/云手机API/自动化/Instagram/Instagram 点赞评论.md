# Instagram点赞


## 接口说明


对指定 Instagram 链接进行点赞，支持同时提交评论内容。


## 请求地址


`POST https://openapi.geelark.cn/open/v1/rpa/task/instagramLike`


## 请求参数


| 参数名 | 必选 | 类型 | 说明 |
|--------|------|------|------|
| name | 否 | string | 任务名称，最多128字 |
| remark | 否 | string | 备注，最多200字 |
| scheduleAt | 是 | int | 计划时间（时间戳） |
| id | 是 | string | 云手机id |
| links | 是 | []string | 链接，最多支持100个元素，每个元素最大100个字符 |
| comments | 否 | []string | 评论内容，最多支持100个元素，每个元素最大100个字符 |


## 请求示例


```json
{
  "name": "test",
  "remark": "test remark",
  "scheduleAt": 1741846843,
  "id": "557536075321468390",
  "links": ["https://www.instagram.com/p/xxx1/", "https://www.instagram.com/p/xxx2/"],
  "comments": ["nice post", "great"]
}
```


## 响应示例


```json
{
    "traceId": "A4D8BCF69B878A71AC589F5CB1D80EAB",
    "code": 0,
    "msg": "success",
    "data": {
        "taskId": "558017255909123564"
    }
}
```

## 鉴权

所有请求均为 `POST`，请求头需设置 `Content-Type: application/json`。

必需请求头：

- `traceId`：Version 4 UUID（建议大写）
- **Token 模式：** `Authorization: Bearer YOUR_API_TOKEN`
- **Key 模式：** `appId`、`traceId`、`ts`、`nonce`、`sign`（见 [接口调用说明](../../../使用指南/云手机/接口调用说明.md)）

## 相关接口

- [查询任务](../任务管理/查询任务.md)
- [查询任务详情](../任务管理/查询任务详情.md)
- [取消任务](../任务管理/取消任务.md)

## 错误码

请参阅 [云手机错误码](../../../错误码/云手机错误码.md)；接口特定错误码亦可能出现在响应的 `code` / `msg` 字段中。
