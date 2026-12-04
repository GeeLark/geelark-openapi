## 接口说明

- 获取ROOT状态

## 请求URL

- `https://openapi.geelark.cn/open/v1/root/getStatus`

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
| ids | 是 |array[string] | 云手机环境id数组，最少1个，最多100个 | ["526209711930868736"] |

## 请求示例

```json
{
    "ids" : [
        "526209711930868736"
    ]
}
```


## 响应示例

```json
{
    "traceId": "A24A3089958A4BC28E8B89B3AE1A61AC",
    "code": 0,
    "msg": "success",
    "data": {
        "items": [
            {
                "code": 0,
                "msg": "success",
                "id": "543483063829554663",
                "open": true
            },
            {
                "code": 42001,
                "msg": "phone is not exist",
                "id": "543483007558772199",
                "open": false
            }
        ]
    }
}
```

## 响应体数据说明
### items
| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| code | integer | 错误码0 则是正常；其他看错误码表 |
| msg | string | 错误信息 |
| id | string | 云机id |
| open | bool | root是否开启 |

## 错误码

以下为接口特定错误码，其他错误码请参考[云手机错误码](../../错误码/云手机错误码.md)

| 错误码 | 说明 |
| --- | --- |
| 42001 | 云手机不存在 |