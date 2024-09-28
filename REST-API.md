## Known Issues
* [See MultiPlug issue #66](https://github.com/British-Systems/MultiPlug/issues/66)
* [These are work in progress](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17)

## Index
* [Add Board to Scan Station](#add-board-to-scan-station)
* [Add Board to This Station](#add-board-to-this-station)
* [Delete a Board](#delete-a-board)
* [Board Query](#board-query)
* [Restart Hermes Connections](#restart-hermes-connections)
* [Power Restart the Hermes hardware device](#power-restart)
* [Power Shutdown the Hermes hardware device](#power-shutdown)
* [API Home Prefix](#api-home)
* [Lanes](#lanes) List
* [SMEMA](#smema) I/O States
* [Up](#up)stream
* [This](#this) Station
* [Down](#down)stream
* [Scan](#scan) Station

## REST URLs
### API Home
To access the API all calls should be prefixed with:

* `/api/MultiPlug.Ext.Hermes` For example `http://192.168.1.1/api/MultiPlug.Ext.Hermes`


### [Lanes](REST-API-Lanes)
* `GET` `/lanes/`

### [SMEMA](REST-API-SMEMA)
* `GET` `/smema/`
* `GET` `/smema/up/`
* `GET` `/smema/down/`

### [Up](REST-API-Up)
* `GET` `POST` `/up/smema/`
* `GET` `/up/boards/all/`
* `GET` `/up/boards/forecast/`

### [This](REST-API-This)
* `POST` `/this/boards/new/`
* `POST` `/this/boards/delete/`
* `GET` `/this/boards/all/`
* `GET` `/this/boards/first/`
* `GET` `/this/boards/last/`

### [Down](REST-API-Down)
* `GET` `POST` `/down/smema/`
* `POST` `/down/boards/new/`
* `POST` `/down/boards/delete/`
* `GET` `/down/boards/all/`
* `GET` `/down/boards/first/`
* `GET` `/down/boards/last/`

### [Scan](REST-API-Scan)
* `POST` `/scan/boards/new/`
* `POST` `/scan/boards/delete/`
* `GET` `/scan/boards/all/`
* `GET` `/scan/boards/first/`
* `GET` `/scan/boards/last/`


## Add Board to Scan Station
### Description
Adds a Board to Scan Station Queue
### URL
`POST` `/api/multiplug.ext.hermes/scan/boards/new/`
### Data
* `String` `lane` - The [Guid](#lanes) of the lane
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
* `404` `Lane Not Found`
* `422` `Unprocessed`

## Add Board to This Station
### Description
Adds a Board to This Station Queue
### URL
`POST` `/api/multiplug.ext.hermes/this/boards/new/`
### Data
* `String` `lane` - The [Guid](#lanes) of the lane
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
* `404` `Lane Not Found`
* `422` `Unprocessed`

## Delete a Board
### Description
Deletes a Board - **TODO** This is currently useless as you need the Board Guid which is currently not public. You could use TopBarcode or BottomBarcode [Board Query](#board-query) to get the Board Guid however.
### URL
`POST` `/api/multiplug.ext.hermes/boards/delete/`
### Data
* `String` `guid` - The [Guid](#lanes) of the lane
* `String` `id` - The Board Guid
* `String` `q` - Options are `q-this` , `q-scan`

### HTTP Response Codes
* `200` `OK`
* `404` `Lane Not Found, Board ID Not Found`

## Board Query
### Description
Returns a Board record
### URL
`GET` `/api/multiplug.ext.hermes/boards/query/`
### Data
* `String` `lane` - The [Guid](#lanes) of the lane
* `String` `q` - Options are `scan` , `this`, `down`
* `String` `topbarcode` - Optional
* `String` `bottombarcode` - Optional

### JSON Response Example
```
{
  "boardId": "fred",
  "boardIdCreatedBy": "Conveyor",
  "failedBoard": 0,
  "productTypeId": "typr",
  "flippedBoard": 0,
  "topBarcode": "1234",
  "bottomBarcode": "",
  "length": 77.0,
  "width": 123.0,
  "thickness": 0.0,
  "conveyorSpeed": 0.0,
  "topClearanceHeight": 0.0,
  "bottomClearanceHeight": 0.0,
  "weight": 0.0,
  "workOrderId": "workorder",
  "batchId": "batchid",
  "route": 0,
  "action": 3,
  "guid": "08e4ba30-e0ac-47da-aaae-3533202e52a3",
  "subBoards": []
}
```
### HTTP Response Codes
* `200` `OK` - Will return a blank record if not found
* `404` `Lane Not Found`

## Restart Hermes Connections
### Description
Restart Hermes Connections of both Upstream and Downstream
### URL
`POST` `/api/multiplug.ext.hermes/lane/restart/*` Replace * for the [Guid](#lanes) of the lane

### HTTP Response Codes
* `200` `OK`
* `404` `Lane Not Found`

## Power Restart
### Description
Power Restart the Hermes hardware device
### URL
`POST` `/api/multiplug.ext.hermes/power/restart/`

### HTTP Response Codes
* `200` `OK`

## Power Shutdown
### Description
Power Shutdown the Hermes hardware device
### URL
`POST` `/api/multiplug.ext.hermes/power/shutdown/`

### HTTP Response Codes
* `200` `OK`