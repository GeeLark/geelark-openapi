## 接口说明


- 查询云手机 GPS 信息，包含经纬度、方向角、速度、海拔、定位精度、卫星数以及随机GPS设置
- 经纬度及扩展参数（bearing / speed / altitude / accuracy / satellites）为云手机当前实际生效的值：
  - 开启随机GPS时，返回的经纬度为随机后的实际位置，而非设置时传入的原点
  - 机型不支持或未设置的扩展参数一般返回 0，机型支持情况见[设置云手机GPS](https://open.geelark.cn/api/phone-gps-set)
- randomGps 为平台保存的随机GPS设置，未设置过时不返回


## 请求 URL


- `https://openapi.geelark.cn/open/v1/phone/gps/get`


## 请求方法


- POST



## 鉴权

所有请求均为 `POST`，请求头需设置 `Content-Type: application/json`。

必需请求头：

- `traceId`：Version 4 UUID（建议大写）
- **Token 模式：** `Authorization: Bearer YOUR_API_TOKEN`
- **Key 模式：** `appId`、`traceId`、`ts`、`nonce`、`sign`（见 [接口调用说明](../../使用指南/云手机/接口调用说明.md)）

## 请求参数


| 参数名 | 必选 | 类型   | 说明      | 示例         |
| ------ | ---- | ------ | --------- | ------------ |
| ids    | 是   | array[string] | 云手机 id列表 | 参考请求示例 |


## 请求示例


```json
{
    "ids": [
        "528086321789535232",
        "530011895768286208"
    ]
}
```


## 响应示例


```json
{
    "traceId": "81CA3BD0B7BBB924A1C6B836B298ADA7",
    "code": 0,
    "msg": "success",
    "data": {
        "totalAmount": 2,
        "successAmount": 2,
        "failAmount": 0,
        "list": [
            {
                "id": "528086321789535232",
                "latitude": 1.3024300336837769,
                "longitude": 103.87545776367188,
                "bearing": 0,
                "speed": 0,
                "altitude": 0,
                "accuracy": 0,
                "satellites": 0
            },
            {
                "id": "530011895768286208",
                "latitude": 11.303112983703613,
                "longitude": 104.87812042236328,
                "bearing": 90,
                "speed": 1.5,
                "altitude": 15,
                "accuracy": 10,
                "satellites": 0,
                "randomGps": {
                    "status": true,
                    "radius": 500,
                    "unit": "m"
                }
            }
        ]
    }
}
```

部分失败：

```json
{
    "traceId": "81CA3BD0B7BBB924A1C6B836B298ADA7",
    "code": 0,
    "msg": "success",
    "data": {
        "totalAmount": 2,
        "successAmount": 1,
        "failAmount": 1,
        "list": [
            {
                "id": "528086321789535232",
                "latitude": 1.3024300336837769,
                "longitude": 103.87545776367188,
                "bearing": 0,
                "speed": 0,
                "altitude": 0,
                "accuracy": 0,
                "satellites": 0
            }
        ],
        "failDetail": [
            {
                "id": "530011895768286208",
                "code": 42001,
                "msg": "env not found"
            }
        ]
    }
}
```


## 响应体数据说明

| 参数名       |     类型   |     说明     |
| ------------ | ---------- | ------------ |
| totalAmount | integer | 请求id总数 |
| successAmount | integer | 成功总数 |
| failAmount | integer | 失败总数 |
| list | array[GPS] | gps信息 |
| failDetail | array[FailDetail] | 失败详情，全部成功时不返回 |

### list gps信息 <GPS>
| 参数名       |     类型   |     说明     |
| ------------ | ---------- | ------------ |
| id | string | 云手机id |
| latitude     | float      | 纬度         |
| longitude    | float      | 经度         |
| bearing | float | 方向角（度） |
| speed | float | 速度（米/秒） |
| altitude | float | 海拔（米） |
| accuracy | float | 定位精度（米） |
| satellites | integer | 卫星数 |
| randomGps | RandomGps | 随机GPS设置，未设置过时不返回 |

### randomGps 随机GPS设置 <RandomGps>
| 参数名       |     类型   |     说明     |
| ------------ | ---------- | ------------ |
| status | boolean | 是否开启随机GPS |
| radius | integer | 随机半径 |
| unit | string | 半径单位：`km` 或 `m` |

### failDetail 失败详情 <FailDetail>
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