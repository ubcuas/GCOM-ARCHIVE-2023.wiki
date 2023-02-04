# Waypoints
| Type | URL | Description |
| ------ | ------ | ------ |
| [GET] | /waypoints | Returns a list of all waypoints |
| [POST] | /waypoints | Stores a list of waypoints |

## Examples 
**[GET] {{url}}/waypoints**
```json
[
  {
    "id": 1,
    "name": "Alpha",
    "longitude": 1.234,
    "latitude": 1.234,
    "altitude": 123
  }
]
```

**[POST] {{url}}/waypoints**
```json
[
  {
    "id": 2,
    "name": "Beta",
    "longitude": 1.234,
    "latitude": 1.234,
    "altitude": 123
  }
]