[<<- **Back** to REST API Home](REST-API)
## Index
* [Restart](#restart)
* [Shutdown](#shutdown)

## Restart
### Description
Power Restart the Hermes hardware device
### URL
`POST` `/api/multiplug.ext.hermes/power/restart/`

### HTTP Response Codes
* `200` `OK`
* `403` `Forbidden` - API Not Enabled

## Shutdown
### Description
Power Shutdown the Hermes hardware device
### URL
`POST` `/api/multiplug.ext.hermes/power/shutdown/`

### HTTP Response Codes
* `200` `OK`
* `403` `Forbidden` - API Not Enabled