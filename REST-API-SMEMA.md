[<<- **Back** to REST API Home](REST-API)
## Index
* [All](#all) SMEMA I/O States
* [Upstream](#up) SMEMA I/O States
* [Downstream](#down) SMEMA I/O States

## All
### Description
Returns All the SMEMA I/O States
### URL
`GET` `/api/multiplug.ext.hermes/smema/`
### Data
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
### JSON Response Example
```
{
    "upStream": {
        "ready": [
            true,
            true
        ],
        "good": false,
        "bad": false
    },
    "downStream": {
        "ready": false,
        "good": [
            false,
            false
        ],
        "bad": [
            false,
            false
        ]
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
### Data
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
### JSON Response Example
```
{
    "ready": [
        true,
        true
    ],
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
### Data
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
### JSON Response Example
```
{
    "ready": false,
    "good": [
        false,
        false
    ],
    "bad": [
        false,
        false
    ]
}
```
### HTTP Response Codes
* `200` `OK`