## Interface Description

- Query the GPS information of cloud phones, including latitude, longitude, bearing, speed, altitude, accuracy, satellites and random GPS settings.
- Latitude/longitude and the extended parameters (bearing / speed / altitude / accuracy / satellites) are the values currently in effect on the cloud phone:
  - When random GPS is enabled, the returned latitude/longitude is the randomized actual position, not the origin provided when setting
  - Extended parameters not supported by the model or never set are usually returned as 0. For model support, see [Set GPS](https://open.geelark.com/api/phone-gps-set)
- randomGps is the random GPS setting saved by the platform; it is not returned if it has never been set

## Request URL

- `https://openapi.geelark.com/open/v1/phone/gps/get`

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
| -------------- | -------- | ------------- | ------------------------- | ----------------- |
| ids | Yes | array[string] | List of cloud phone IDs | Refer to Request Example |

## Request Example

```json
{
    "ids": [
        "528086321789535232",
        "530011895768286208"
    ]
}
```

## Response Example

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

Partially failed:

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

## Response Data Description

| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| totalAmount | integer | Total number of requested IDs |
| successAmount | integer | Total number of successful requests |
| failAmount | integer | Total number of failed requests |
| list | array[GPS] | GPS information |
| failDetail | array[FailDetail] | Failure details, not returned when all succeed |

### list GPS Information <GPS>
| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| id | string | Cloud phone ID |
| latitude | float | Latitude |
| longitude | float | Longitude |
| bearing | float | Bearing (degrees) |
| speed | float | Speed (m/s) |
| altitude | float | Altitude (meters) |
| accuracy | float | Accuracy (meters) |
| satellites | integer | Number of satellites |
| randomGps | RandomGps | Random GPS settings, not returned if never set |

### randomGps Random GPS Settings <RandomGps>
| Parameter Name | Type | Description |
| -------------- | ------- | -------------------- |
| status | boolean | Whether random GPS is enabled |
| radius | integer | Random radius |
| unit | string | Radius unit: `km` or `m` |

### failDetail Failure Details <FailDetail>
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