[<<- Back to REST API Home](REST-API)
## Index
* [Get SMEMA Machine Ready I/O State](#smema-machine-ready)
* [Set SMEMA Machine Ready I/O State](#set-smema-machine-ready)
* [Get All Boards](#up)
* [Get any Board forecast](#down)

## SMEMA Machine Ready
### Description
Returns the SMEMA Machine Ready I/O State
### URL
`GET` `/api/multiplug.ext.hermes/up/smema/`
### Data
* `String` `lane` Optional. [Guid of the lane](REST-API-Lanes). If not specified then first lane will be used.
### JSON Response Example
```
{
    "ready": false
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest` - Lane Not Found. If `lane` guid not specified, no lanes are setup.

## Set SMEMA Machine Ready
### Description
Sets the SMEMA Machine Ready I/O State
### URL
`POST` `/api/multiplug.ext.hermes/up/smema/`
### Data
* `String` `lane` Optional. [Guid of the lane](REST-API-Lanes). If not specified then first lane will be used.
### JSON Response Example
```
{
    "ready": false
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest` - Lane Not Found. If `lane` guid not specified, no lanes are setup.