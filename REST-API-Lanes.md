[<<- **Back** to REST API Home](REST-API)
## Index
* [Lanes](#Lanes)

## Lanes
### Description
Returns the Lanes. Contains the Guid which is used to select the Lane for all API calls.
### URL
`GET` `/api/multiplug.ext.hermes/lanes/`
### JSON Response Example
```
[
  {
    "guid": "lan1",
    "laneId": 1,
    "machineId": "Conveyor"
  }
]
```
### HTTP Response Codes
* `200` `OK`
* `403` `Forbidden` - API Not Enabled