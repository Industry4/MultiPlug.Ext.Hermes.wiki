[<<- **Back** to Home](https://github.com/Industry4/MultiPlug.Ext.Hermes/wiki/)

## Known Issues
* [See MultiPlug issue #66](https://github.com/British-Systems/MultiPlug/issues/66)
* [These are work in progress](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17)

## Index
* [Lanes](#lanes) List
* [Up](#upstream)stream
* [This](#this-station) Station
* [Down](#downstream)stream
* [Scan](#scan-station) Station
* [Power](#power) Off or Cycle the hardware device

## REST URLs
### [Lanes](REST-API-Lanes)
* `GET` `/lanes/`

### [Up](REST-API-Up)stream
| SMEMA                     | Boards                       | Hermes                                 |
| ------------------------- | ---------------------------- | -------------------------------------- |
| `GET` `POST` `/up/smema/` | `GET` `/up/boards/all/`      | `GET` `/up/hermes/servicedescription/` |
|                           | `GET` `/up/boards/forecast/` | `POST` `/up/hermes/connection/restart` |
|                           |                              |                                        |


#### SMEMA
* `GET` `POST` `/up/smema/`
#### Boards
* `GET` `/up/boards/all/`
* `GET` `/up/boards/forecast/`
#### Hermes
* `GET` `/up/hermes/servicedescription/`
* `POST` `/up/hermes/connection/restart`

### [This](REST-API-This) Station
#### SMEMA
* `GET` `/this/smema/`
* `GET` `/this/smema/up/`
* `GET` `/this/smema/down/`
#### Boards
* `POST` `/this/boards/new/`
* `POST` `/this/boards/delete/`
* `GET` `/this/boards/all/`
* `GET` `/this/boards/first/`
* `GET` `/this/boards/last/`
* `GET` `/this/boards/query/`
#### Hermes
* `GET` `/this/hermes/servicedescription/`

### [Down](REST-API-Down)stream
#### SMEMA
* `GET` `/down/smema/`
* `POST` `/down/smema/good/`
* `POST` `/down/smema/bad/`
#### Boards
* `POST` `/down/boards/delete/`
* `GET` `/down/boards/all/`
* `GET` `/down/boards/first/`
* `GET` `/down/boards/last/`
* `GET` `/down/boards/query/`
#### Hermes
* `GET` `/down/hermes/servicedescription/`
* `POST` `/down/hermes/connection/restart`

### [Scan](REST-API-Scan) Station
#### Boards
* `POST` `/scan/boards/new/`
* `POST` `/scan/boards/delete/`
* `GET` `/scan/boards/all/`
* `GET` `/scan/boards/first/`
* `GET` `/scan/boards/last/`
* `GET` `/scan/boards/query/`

### [Power](REST-API-Power)
* `POST` `/power/restart/`
* `POST` `/power/shutdown/`
