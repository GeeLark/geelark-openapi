## Interface Description
- Set/update the GPS information of cloud phones, including longitude, latitude, bearing, speed, altitude, accuracy, satellites and random GPS
- Longitude range: `[-180.0, 180.0]`
- Latitude range: `[-90.0, 90.0]`
- All parameters other than longitude and latitude are optional; if not provided, the cloud phone's existing settings are kept
- Whether the extended parameters (bearing / speed / altitude / accuracy / satellites) can be set depends on the cloud phone model, see [Model Support](#model-support). If a parameter not supported by the model is passed, setting fails for that cloud phone
- When random GPS is enabled, each time the location is applied, the actual position is randomly generated within a circle of the given radius centered on the provided longitude/latitude. The provided coordinates are saved as the origin, so the offset does not accumulate

## Request URL
- `https://openapi.geelark.com/open/v1/phone/gps/set`

## Request Method
- POST


## Authentication

All requests are `POST` with `Content-Type: application/json`.

Required headers:

- `traceId`: Version 4 UUID (uppercase recommended)
- **Token mode:** `Authorization: Bearer YOUR_API_TOKEN`
- **Key mode:** `appId`, `traceId`, `ts`, `nonce`, `sign` (see [Request Instructions](../../User%20Guide/Cloud%20Phone/Request_Instructions.md))

## Request Parameters
| Parameter Name | Required | Type | Description | Example |
| -------------- | -------- | ---------- | --------------------- | ----------------- |
| list | Yes | array[GPS] | Cloud phone GPS info | Refer to Request Example |

### list Cloud Phone GPS Info <GPS>
| Parameter Name | Required | Type | Description | Example |
| -------------- | -------- | ------ | ----------- | ----------------- |
| id | Yes | string | Cloud phone ID | 528086321789535232 |
| longitude | Yes | float | Longitude, `[-180, 180]` | 103.87546 |
| latitude | Yes | float | Latitude, `[-90, 90]` | 1.30243 |
| bearing | No | float | Bearing (degrees), `(0, 360]` | 90 |
| speed | No | float | Speed (m/s), `(0, 343]` | 1.5 |
| altitude | No | float | Altitude (meters), `[-50000, 100000]` | 15 |
| accuracy | No | float | Accuracy (meters), `(0, 100]` | 10 |
| satellites | No | integer | Number of satellites, `[0, 36]` | 8 |
| randomGps | No | RandomGps | Random GPS settings | Refer to Request Example |

### randomGps Random GPS Settings <RandomGps>
| Parameter Name | Required | Type | Description | Example |
| -------------- | -------- | ------ | ----------- | ----------------- |
| status | Yes | boolean | Whether to enable random GPS; false to disable | true |
| radius | Required when enabled | integer | Random radius: `[1, 100]` when unit is km, `[1, 100000]` when unit is m | 500 |
| unit | Required when enabled | string | Radius unit: `km` or `m` | m |

## Model Support
Extended parameter support by cloud phone Android version (✅ supported, ❌ not supported). Models not listed do not support any extended parameters:

| Android Version | bearing | speed | altitude | accuracy | satellites |
| --------------- | :-: | :-: | :-: | :-: | :-: |
| Android 9 | ✅ | ✅ | ✅ | ❌ | ❌ |
| Android 10 | ✅ | ❌ | ✅ | ✅ | ❌ |
| Android 11 | ❌ | ❌ | ✅ | ✅ | ❌ |
| Android 12 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 13 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 14 | ❌ | ❌ | ✅ | ❌ | ❌ |
| Android 15 | ✅ | ✅ | ✅ | ✅ | ✅ |
| Android 16 | ❌ | ❌ | ✅ | ❌ | ❌ |

> Longitude/latitude and random GPS are supported by all models.

## Request Example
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

## Response Example

All succeeded:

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

Partially failed:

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
                "code": 43047,
                "msg": "bearing,speed is not supported by this phone model"
            }
        ]
    }
}
```

Parameter out of range (the whole request fails):

```json
{
    "traceId": "870AE3259C965B45A0D09C92A4EA8F81",
    "code": 40004,
    "msg": "list[1] id 530011895768286208: speed 400 is out of range, must be between 0 and 343"
}
```

### Response Data Description
| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| totalAmount | integer | Total number of requested IDs |
| successAmount | integer | Total number of successful requests |
| failAmount | integer | Total number of failed requests |
| failDetails | array[FailDetail] | Failure details, not returned when all succeed |

### failDetails Failure Details <FailDetail>
| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| id | string | Cloud phone ID |
| code | integer | Error code, see Error Codes below |
| msg | string | Error message |

## Error Codes
Below are the specific error codes for this interface. For other error codes, please refer to the [Cloud Phone Error Codes](../../Error%20Codes/Cloud_Phone_Error_Codes.md).

| Error Code | Description |
| ---------- | ---------------------------------- |
| 42001 | Cloud phone does not exist |
| 43012 | Latitude/longitude range error |
| 43039 | Cloud phone is under authorized maintenance and temporarily unavailable |
| 43047 | The phone model does not support the provided extended parameters |