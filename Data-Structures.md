# AircraftStatus
| Name  | Type | Comments
| ------------- | ------------- | ------------- |
| Velocity  | `int`  | |
| Longitude  | `string`  | |
| Latitude | `float` | |
| Altitude | `float` | |
| Heading | `float` | |
| BatteryVoltage | `float` | |
# Waypoint
| Name  | Type | Comments
| ------------- | ------------- | ------------- |
| ID  | `int`  | Auto-generated
| Name  | `string`  | |
| Longitude | `float` | |
| Latitude | `float` | |
| Altitude | `null.Float` | Can be `null` |

## JSON Representation
```json
{
    "id": 1,
    "name": "Alpha",
    "longitude": 1.234,
    "latitude": 1.234,
    "altitude": null
}
```
## Related Endpoints
* [GET]  /waypoints
* [POST] /waypoints
# AEACRoute
| Name  | Type | Comments
| ------------- | ------------- | ------------- |
| ID  | `int`  | Auto-generated
| Number  | `int`  | |
| StartWaypoint | `string` | Waypoint Name |
| EndWaypoint | `string` | Waypoint Name |
| Passengers | `int` | |
| MaxVehicleWeight | `float` | |
| Value | `float` | |
| Remarks | `string` | |
| Order | `int` | |
