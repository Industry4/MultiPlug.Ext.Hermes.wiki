## Runtime Digital Twin Animation
![MultiPlug.Ext.Hermes Animation](https://user-images.githubusercontent.com/14904422/195608767-e408a82f-8f73-4e69-9c45-453246a12d6b.gif)

# FAQs
## What is MultiPlug.Ext.Hermes?
**MultiPlug.Ext.Hermes.dll** is a .NET MultiPlug Extension facilitating the Conversion of **IPC-SMEMA-9851** signals to **[IPC-Hermes-9852](https://www.the-hermes-standard.info/)** messages and back again. The hardware I/O interface connections to SMEMA and network connections for the XML are abstracted from this extension using the Publish / Subscribe architecture of the [MultiPlug Edge Computing Platform](https://www.multiplug.app/). 

Hardware connections for SMEMA are provided by other extensions, for example [MultiPlug.Ext.RasPi.GPIO](https://github.com/Industry4/MultiPlug.Ext.RasPi.GPIO) or [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes). Network connections for the XML are also provided by other extensions, for example by the use of [MultiPlug.Ext.Network.Sockets](https://github.com/multiplug-hub/MultiPlug.Ext.Network.Sockets). 

The abstracted architecture means that new extensions can be created to interface directly with [OEM manufacturing equipment](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17) or by the use of the in-built REST API. This reduces the time and cost of developing a IPC-Hermes-9852 interface for SMT OEM machine builders.

## Can I use the .dll in my own bespoke software?
No. The .dll is an Extension of MultiPlug Edge Computing Platform and not a software development library. 

You can run Multiplug and MultiPlug.Ext.Hermes along side you existing software solution as a Windows Service or Linux Daemon and communicate with it via a REST API or another bespoke MultiPlug Extension.

## What is the MultiPlug Edge Computing Platform?
Multiplug is a extendible .net platform to allow the creation of (web) Browser User Interfaces but intended to be run on the Edge (aka Intranet) and directly on the target device. Natively it provides REST APIs for data connections and web sockets for live user interface updates. The interaction between MultiPlug Extension occurs via Publish / Subscribe architecture of data events. On **Microsoft Windows** it runs as a **service** using .NET Framework, on **Debian Linux** it runs as a **daemon** using the [Mono .NET framework](https://www.mono-project.com/).

## Who Maintains this Extension?
[4IR.UK British Systems](https://www.4ir.uk/) has created this extension for their own use but predicts it will be beneficial for the SMTA community. 

## What does it cost?
It currently runs with a 60 minute evaluation and a Licence [can be purchased](https://www.smartfactorydirect.com/multiplugexthermes-software-license). The maintainer of the software, 4IR.UK British Systems, is ready to have any conversations regarding volume deployments so contact them directly.

The cost of the licence maybe bundled with associated hardware. For example the [SMEMA Hermes Adaptor](https://www.the-hermes-standard-smema-adaptor.info/).

## What is supported?

You can cross reference the IPC-HERMES-9852 features prefixed with a number with [the specification document.](https://www.the-hermes-standard.info/wp-content/uploads/The_Hermes_Standard_Version_1_5.pdf)

### 2.3 Machine-to-Machine Communication (Horizontal Channel)

| Feature                  | Supported | Comment                   |
| -----------------------  | --------- | ------------------------- |
| 3.3 CheckAlive           | Yes       | And `CheckAliveResponse` [can be Enabled](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/21#issuecomment-1203975622)  |
| 3.4 ServiceDescription   | Yes       | See 3.3, 3.16, 3.17, 3.18 and 3.18 |
| 3.5 Notification         | Yes       | Sent on Error, Shutdown, Reconnection. All Notifications received are saved to the Log. [Users can view Notification via the User Interface](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/59#issuecomment-1497574086) |
| 3.6 BoardAvailable       | Yes       | And SubBoards added in 1.4 (20/09/21). [User will be prompted to adjust the equipment manually or a Event will be triggered to conduct a automatic change if attached to a serial port.](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/28#issuecomment-1289859138) |
| 3.7 RevokeBoardAvailable | Yes       | Synchronised with SMEMA state. [User will be prompted to update the Digital Twin if the board has been manually removed](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/49#issuecomment-1311202133)                         |
| 3.8 MachineReady         | Yes       | Synchronised with SMEMA state. Will contain a Forecast ID after a `RevokeMachineReady` if `BoardForecast` has been received|
| 3.9 RevokeMachineReady   | Yes       | Synchronised with SMEMA state. Also used when a New `BoardForecast` has been received 
| 3.10 StartTransport      | Yes       |                            |
| 3.11 StopTransport       | Yes       | Synchronised with SMEMA state|
| 3.12 TransportFinished   | Yes       | Synchronised with SMEMA state|
| 3.16 BoardForecast       | Yes       | [User will be prompted to adjust the equipment manually or a Event will be triggered to conduct a automatic change if attached to a serial port.](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/28#issuecomment-1289859138)
| 3.17 QueryBoardInfo      | No*       | Planned to add User Interface enhancements so User can trigger a lookup|
| 3.18 SendBoardInfo       | Yes       | The number of saved boards is settable and the default is 50. Read: [#34](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/34#issuecomment-1254619924) Also see: [#74](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/74)                          |
| 3.28 Command             | No*       | [Planned.](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/22) Currently passes messages Downstream and Upstream but does not act upon them|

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
| 3.26 SendWorkOrderInfo             | No         | N/A. No use for the Extension to Send this message|
| 3.27 ReplyWorkOrderInfo            | No*         | [Planned](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/65)                    |

\* See Comment

## Other Features

| Feature                            | Supported   | Comment                   |
| --------------------------------   | ----------- | ------------------------- |
| Control Multiple Lanes             | Yes         | Each lane will need it's own Network Socket connections|
| (web) Browser User Interface       | Yes         | Over http port 80, https 443 Planned. [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/47#issuecomment-1277614453)|
| Scan Station                       | Yes         | [#33](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/33) [#44](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/44)|
| Hermes Data via External Source    | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/29)|
| Auto generate Hermes Data          | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/4)|
| Inspection Station                 | No*         | [Planned](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/10)|
| IPC CFX Integration                | No*         | Planned                   |
| REST API for SMEMA control         | No*         | [Planned for OEM Manufacturing Integration](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17)|
| International Language Support     | No          | Future|
 

