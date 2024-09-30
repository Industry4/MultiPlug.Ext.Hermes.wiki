[<<- **Back** to REST API Home](REST-API)
## Index
* [Restart Hermes Connections](#restart-hermes-connections)

## Restart Hermes Connections
### Description
Restart Hermes Connections of both Upstream and Downstream
### URL
`POST` `/api/multiplug.ext.hermes/lane/restart/*` Replace * for the [Guid of the Lane](REST-API-Lanes) of the lane

### HTTP Response Codes
* `200` `OK`
* `404` `Lane Not Found`