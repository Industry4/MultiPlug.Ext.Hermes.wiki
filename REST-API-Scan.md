[<<- Back to REST API Home](REST-API)

## Index
* [Add Board](#add-board)

## Add Board
### Description
Adds a Board to Scan Station Queue
### URL
`POST` `/api/multiplug.ext.hermes/scan/boards/new/`
### Data
* `String` `lane` Optional. [Guid of the Lane](REST-API-Lanes). If not specified then first lane will be used.
* `String` `boardid`
* `String` `boardidcreatedby`
* `Int` `failedboard`
* `String` `producttypeid`
* `Int` `flippedboard`
* `String` `topbarcode`
* `String` `bottombarcode`
* `String` `length`
* `String` `width`
* `String` `thickness`
* `String` `conveyorspeed`
* `String` `topclearanceheight`
* `String` `bottomclearanceheight`
* `String` `weight`
* `String` `workorderid`
* `String` `batchid`
* `Int` `route`
* `Int` `action`

### HTTP Response Codes
* `200` `OK`
* `400` `BadRequest` - Lane Not Found. If `lane` guid not specified, no lanes are setup.
* `422` `Unprocessed` - Missing Compulsory Value