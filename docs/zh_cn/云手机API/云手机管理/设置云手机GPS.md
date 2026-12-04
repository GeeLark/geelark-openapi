## 接口说明
 - 设置/更新云手机GPS信息，包括经纬度、方向角、速度、海拔、定位精度、卫星数以及随机GPS
 - 经度取值范围：`[-180.0, 180.0]`
 - 纬度取值范围: `[-90.0, 90.0]`
 - 除经纬度外的参数均为可选，不传则保留云手机原有配置
 - 扩展参数（bearing / speed / altitude / accuracy / satellites）是否可设置取决于云手机机型，见[机型支持说明](#机型支持说明)；传入机型不支持的参数，该云手机设置失败
 - 开启随机GPS后，每次下发定位时都会以传入的经纬度为原点，在设定半径的圆内随机生成实际位置；保存的仍是传入的原点，随机范围不会累积偏移


## 请求URL


- `https://openapi.geelark.cn/open/v1/phone/gps/set`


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
| list | 是 | array[GPS] | 云手机GPS信息 | 参考请求示例 |

### list 云手机GPS信息 <GPS>
| 参数名 | 必选 | 类型 | 说明 | 示例 |
| --- | --- | --- | --- | --- |
| id | 是 | string | 云手机id | 528086321789535232 |
| longitude | 是 | float | 经度，`[-180, 180]` | 103.87546 |
| latitude | 是 | float | 纬度，`[-90, 90]` | 1.30243 |
| bearing | 否 | float | 方向角（度），`(0, 360]` | 90 |
| speed | 否 | float | 速度（米/秒），`(0, 343]` | 1.5 |
| altitude | 否 | float | 海拔（米），`[-50000, 100000]` | 15 |
| accuracy | 否 | float | 定位精度（米），`(0, 100]` | 10 |
| satellites | 否 | integer | 卫星数，`[0, 36]` | 8 |
| randomGps | 否 | RandomGps | 随机GPS设置 | 参考请求示例 |

### randomGps 随机GPS设置 <RandomGps>
| 参数名 | 必选 | 类型 | 说明 | 示例 |
| --- | --- | --- | --- | --- |
| status | 是 | boolean | 是否开启随机GPS；false 为关闭 | true |
| radius | 开启时必选 | integer | 随机半径，单位为 km 时 `[1, 100]`，单位为 m 时 `[1, 100000]` | 500 |
| unit | 开启时必选 | string | 半径单位：`km` 或 `m` | m |


## 机型支持说明

扩展参数按云手机安卓版本支持如下（✅ 支持，❌ 不支持），未列出的机型不支持任何扩展参数：

| 安卓版本 | bearing | speed | altitude | accuracy | satellites |
| --- | :-: | :-: | :-: | :-: | :-: |
| Android 9 | ✅ | ✅ | ✅ | ❌ | ❌ |
| Android 10 | ✅ | ❌ | ✅ | ✅ | ❌ |
| Android 11 | ❌ | ❌ | ✅ | ✅ | ❌ |
| Android 12 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 13 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 14 | ❌ | ❌ | ✅ | ❌ | ❌ |
| Android 15 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 16 | ❌ | ❌ | ✅ | ❌ | ❌ |

> 经纬度和随机GPS所有机型均支持。


## 请求示例
```json
{
    "list": [
        {
            "id": "528086321789535232",
            "latitude": 1.30243,
            "longitude": 103.87546
        },
        {
            "id": "530011895768286208",
            "latitude": 11.30243,
            "longitude": 104.87546,
            "bearing": 90,
            "speed": 1.5,
            "altitude": 15,
            "accuracy": 10,
            "randomGps": {
                "status": true,
                "radius": 500,
                "unit": "m"
            }
        }
    ]
}
```



## 响应示例

全部成功：

```json
{
    "traceId": "870AE3259C965B45A0D09C92A4EA8F81",
    "code": 0,
    "msg": "success",
    "data": {
        "totalAmount": 2,
        "successAmount": 2,
        "failAmount": 0
    }
}
```

部分失败：

```json
{
    "traceId": "870AE3259C965B45A0D09C92A4EA8F81",
    "code": 0,
    "msg": "success",
    "data": {
        "totalAmount": 2,
        "successAmount": 1,
        "failAmount": 1,
        "failDetails": [
            {
                "id": "530011895768286208",
                "code": 43045,
                "msg": "bearing,speed is not supported by this phone model"
            }
        ]
    }
}
```

参数超出范围（整个请求失败）：

```json
{
    "traceId": "870AE3259C965B45A0D09C92A4EA8F81",
    "code": 40004,
    "msg": "list[1] id 530011895768286208: speed 400 is out of range, must be between 0 and 343"
}
```

### 响应体数据说明

| 参数名       |     类型   |     说明     |
| ------------ | ---------- | ------------ |
| totalAmount | integer | 请求id总数 |
| successAmount | integer | 成功总数 |
| failAmount | integer | 失败总数 |
| failDetails | array[FailDetail] | 失败详情，全部成功时不返回 |

### failDetails 失败详情 <FailDetail>

| 参数名       |     类型   |     说明     |
| ------------ | ---------- | ------------ |
| id | string | 云手机id |
| code | integer | 错误码，见下方错误码 |
| msg | string | 错误信息 |

## 错误码


以下为接口特定错误码，其他错误码请参考[云手机错误码](../../错误码/云手机错误码.md)


| 错误码 | 说明 |
| --- | --- |
| 42001 | 云手机不存在 |
| 43012 | 经纬度范围错误 |
| 43039 | 云手机授权运维中，暂不可操作 |
| 43047 | 机型不支持传入的扩展参数 |