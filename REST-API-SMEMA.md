[<<- Back to REST API Home](REST-API)
## Index
* [All SMEMA I/O States](#Lanes)
* [Upstream SMEMA I/O States](#Lanes)
* [Downstream SMEMA I/O States](#Lanes)

## All SMEMA I/O States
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