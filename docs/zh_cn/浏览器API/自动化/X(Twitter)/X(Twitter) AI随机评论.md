## 接口说明


X(Twitter) AI随机评论


## 请求URL


- `http://localhost:40185/api/v1/browser/task/xAiComment`



## 请求方法
- POST



## 鉴权

所有请求均为 `POST`，请求头需设置 `Content-Type: application/json`。

必需请求头：

- `traceId`：Version 4 UUID（建议大写）
- **Token 模式：** `Authorization: Bearer YOUR_API_TOKEN`
- **Key 模式：** `appId`、`traceId`、`ts`、`nonce`、`sign`（见 [接口调用说明](../../../使用指南/浏览器/接口调用说明.md)）

## 请求参数


| 参数名 | 必选 | 类型 | 说明 |
| --- | --- | --- | --- |
| name | 否 |string| 任务名称，最多128字 |
| remark | 否 |string| 备注，最多200字 |
| scheduleAt | 是 |integer| 计划时间（时间戳）|
| eid | 是 |string|环境id |
| useAI | 是 |integer|是否使用ai；1 ai(仅pro用户可用); 2 不是ai，自己传评论 |
| comment | 是 |string|评论内容，最多300字，useAI 2 时必传 |
| links | 否 | array[string] | 指定链接，最多100条，每条最多100字符 |
| commentProbability | 否 |integer|评论概率，0-100，默认为30|
| searchKeywords | 否 | array[string] | 搜索关键词，最多100个，每个最多100字符 |
| likeVideo | 否 | bool | 是否点赞，默认否 |
|imagePath|否|string|评论图片，需要填电脑本地文件路径，最多500字，useAI为2生效|


## 请求示例
```json
{
 "name":"test",
 "remark":"test remark",
 "scheduleAt": 1741846843,
 "eid":"557536075321468390",
 "useAI":2,
 "comment": "test"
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

## 相关接口

- [查询任务](../任务管理/查询任务.md)
- [查询任务详情](../任务管理/查询任务详情.md)
- [取消任务](../任务管理/取消任务.md)

## 错误码

请参阅 [云手机错误码](../../../错误码/浏览器错误码.md)；接口特定错误码亦可能出现在响应的 `code` / `msg` 字段中。
