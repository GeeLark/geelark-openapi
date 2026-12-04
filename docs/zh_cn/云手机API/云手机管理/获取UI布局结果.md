## 接口说明
查询云手机UI Dump任务状态
请求UI Dump后可在30分钟内通过该接口主动获取结果，过期后将获取失败

## 请求URL

- `https://openapi.geelark.cn/open/v1/phone/uiDump/result`

## 请求方法

- POST


## 鉴权

所有请求均为 `POST`，请求头需设置 `Content-Type: application/json`。

必需请求头：

- `traceId`：Version 4 UUID（建议大写）
- **Token 模式：** `Authorization: Bearer YOUR_API_TOKEN`
- **Key 模式：** `appId`、`traceId`、`ts`、`nonce`、`sign`（见 [接口调用说明](../../使用指南/云手机/接口调用说明.md)）

## 请求参数

| 参数名 | 必选 | 类型 | 说明 | 示例 |
| --- | --- | --- | --- | --- |
| taskId | 是 | string | 任务id | 参考请求示例 |


## 请求示例
```json
{
    "taskId": "1850726441252569088"
}
```


## 响应示例

```json
{
    "traceId": "A62BBBF3A294487F9B49B9FFA0F84CA8",
    "code": 0,
    "msg": "success",
    "data": {
        "status": 2,
       "downloadLink": "https://test.com/test.xml"
    }
}
```

## 响应体数据说明

| 参数名       |     类型   |    说明    |
| ----------- | -----------|----------- |
| status | integer | 0获取失败；1执行中；2执行成功；3执行失败 |
| downloadLink | string | 布局xml文件下载链接 |


## 错误码

错误码请参考[云手机错误码](../../错误码/云手机错误码.md)