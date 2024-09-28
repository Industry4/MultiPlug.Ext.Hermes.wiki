[<<- Back to REST API Home](REST-API)
## Index
* [All](#all) SMEMA I/O States
* [Upstream](#up) SMEMA I/O States
* [Downstream](#down) SMEMA I/O States

## All
### Description
Returns All the SMEMA I/O States
### URL
`GET` `/api/multiplug.ext.hermes/smema/`
### JSON Response Example
```
{
    "upStream": {
        "ready": false,
        "good": false,
        "bad": false
    },
    "downStream": {
        "ready": false,
        "good": false,
        "bad": false
    }
}
```
### HTTP Response Codes
* `200` `OK`

## Up
### Description
Returns the Upstream SMEMA I/O States
### URL
`GET` `/api/multiplug.ext.hermes/smema/up/`
### JSON Response Example
```
{
    "ready": false,
    "good": false,
    "bad": false
}
```
### HTTP Response Codes
* `200` `OK`

## Down
### Description
Returns the Downstream SMEMA I/O States
### URL
`GET` `/api/multiplug.ext.hermes/smema/down/`
### JSON Response Example
```
{
    "ready": false,
    "good": false,
    "bad": false
}
```
### HTTP Response Codes
* `200` `OK`