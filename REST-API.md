## Known Issues
* [See MultiPlug issue #66](https://github.com/British-Systems/MultiPlug/issues/66)
* [These are work in progress](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17)

## Index
* [Lanes](#lanes)
* [Add Board to Scan Station](#add-board-to-scan-station)
* [Add Board to This Station](#add-board-to-this-station)
* [Delete a Board](#delete-a-board)

## Lanes
### Description
Returns the Lanes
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

## Add Board to Scan Station
### Description
Adds a Board to Scan Station Queue
### URL
`POST` `/api/multiplug.ext.hermes/scan/boards/new/`
### Data
* `String` `guid` - The [Guid](#lanes) of the lane
* `String` `boardid`
* `String` `boardidcreatedby`
* `Bool` `failedboard`
* `String` `producttypeid`
* `Bool` `flippedboard`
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
* `String` `guid` - The [Guid](#lanes) of the lane
* `String` `boardid`
* `String` `boardidcreatedby`
* `Bool` `failedboard`
* `String` `producttypeid`
* `Bool` `flippedboard`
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
Deletes a Board
### URL
`POST` `/api/multiplug.ext.hermes/boards/delete/`
### Data
* `String` `guid` - The [Guid](#lanes) of the lane
* `String` `id` - The Board ID
* `String` `q` - Options are `q-this` , `q-scan`

### HTTP Response Codes
* `200` `OK`
* `404` `Lane Not Found, Board ID Not Found`