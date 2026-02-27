You can cross reference the IPC-HERMES-9852 features prefixed with a number with [the **1.6** specification document.](https://www.the-hermes-standard.info/wp-content/uploads/IPC-HERMES-9852-Version-1.6-HERMES-SITE.pdf)

### 2.3 Machine-to-Machine Communication (Horizontal Channel)

| Feature                  | Supported | Comment                   |
| -----------------------  | --------- | ------------------------- |
| 3.3 CheckAlive           | Yes       | And `CheckAliveResponse` [can be Enabled](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/21#issuecomment-1203975622)  |
| 3.4 ServiceDescription   | Yes       | See 3.3, 3.16, 3.17, 3.18 and 3.18 |
| 3.5 Notification         | Yes       | Sent on Error, Shutdown, Reconnection. All Notifications received are saved to the Log. [Users can view Notification via the User Interface](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/59#issuecomment-1497574086) |
| 3.6 BoardAvailable       | Yes       | And SubBoards added in 1.4 (20/09/21). [User will be prompted to adjust the equipment manually or a Event will be triggered to conduct a automatic change if attached to a serial port.](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/28#issuecomment-1289859138) also see [#125](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/125) |
| 3.7 RevokeBoardAvailable | Yes       | Synchronised with SMEMA state. [User will be prompted to update the Digital Twin if the board has been manually removed](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/49#issuecomment-1311202133)                         |
| 3.8 MachineReady         | Yes       | Synchronised with SMEMA state. Will contain a Forecast ID after a `RevokeMachineReady` if `BoardForecast` has been received|
| 3.9 RevokeMachineReady   | Yes       | Synchronised with SMEMA state. Also used when a New `BoardForecast` has been received 
| 3.10 StartTransport      | Yes       |                            |
| 3.11 StopTransport       | Yes       | Synchronised with SMEMA state|
| 3.12 TransportFinished   | Yes       | Synchronised with SMEMA state|
| 3.16 BoardForecast       | Yes       | [User will be prompted to adjust the equipment manually or a Event will be triggered to conduct a automatic change if attached to a serial port.](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/28#issuecomment-1289859138)
| 3.17 QueryBoardInfo      | Yes       | [#77](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/77) |
| 3.18 SendBoardInfo       | Yes       | The number of saved boards is settable and the default is 50. Read: [#34](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/34#issuecomment-1254619924) Also see: [#74](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/74)                          |
| 3.28 Command             | Yes       | [#22](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/22)|

\* See Comment

### 2.4 Remote Configuration

| Feature                            | Supported   | Comment                   |
| --------------------------------   | ----------- | ------------------------- |
| 3.19 SetConfiguration              | No*         | Use of the MultiPlug (web) Browser allows you to remotely setup the connections|
| 3.20 GetConfiguration              | No          | N/A. No use for the Extension to Send this message
| 3.21 CurrentConfiguration          | Yes*        | [Use a separate MultiPlug Extension](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/5#issuecomment-1240682324) `MultiPlug.Ext.Hermes.Config`
| 3.22 SupervisoryServiceDescription | Yes*        | [Use a separate MultiPlug Extension](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/5#issuecomment-1240682324) `MultiPlug.Ext.Hermes.Config`. See 3.19, 3.20, 3.3|

### 2.5 Communication With Supervisory System (Vertical Channel)

| Feature                            | Supported   | Comment                   |
| --------------------------------   | ----------- | ------------------------- |
| General Setup                      | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/5) and [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/55)|
| User Interface                     | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/60#issuecomment-1509982289)|
| 3.19 SetConfiguration              | No          | Use of the MultiPlug (web) Browser allows you to remotely setup the connections|
| 3.20 GetConfiguration              | No          | N/A. No use for the Extension to Send this message|
| 3.21 CurrentConfiguration          | Yes*        | Use 2.4 Remote Configuration functionality|
| 3.22 SupervisoryServiceDescription | Yes         | See 3.3, 3.23, 3.24, 3.25, 3.26 and 3.27|
| 3.23 BoardArrived                  | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/5#issuecomment-1241165370)|
| 3.24 BoardDeparted                 | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/5#issuecomment-1241165370)|
| 3.25 QueryWorkOrderInfo            | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/55)                    |
| 3.26 SendWorkOrderInfo             | No          | N/A. No use for the Extension to Send this message|
| 3.27 ReplyWorkOrderInfo            | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/65)                    |

\* See Comment