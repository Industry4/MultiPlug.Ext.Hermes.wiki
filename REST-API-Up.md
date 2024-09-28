[<<- Back to REST API Home](REST-API)
## Index
* [SMEMA Machine Ready I/O State](#smema-machine-ready)
* [Set SMEMA Machine Ready I/O State](#set-smema-machine-ready)
* [All Boards](#up)
* [Any Board forecast](#down)

## SMEMA Machine Ready
### Description
Returns the SMEMA Machine Ready I/O State
### URL
`GET` `/api/multiplug.ext.hermes/up/smema/`
### Data
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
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
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
* `Bool` `ready` Options: `true` `false`
### JSON Response Example
```
{
    "ready": true
}
```
### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest` - Lane Not Found. If `lane` guid not specified, no lanes are setup.