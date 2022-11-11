# FAQs
## What is MultiPlug.Ext.Hermes?
**MultiPlug.Ext.Hermes.dll** is a .net MultiPlug Extension facilitating the Conversion of **SMEMA** signals to **IPC-Hermes-9852** messages and back again. The hardware I/O interface connections to SMEMA and network connections for the XML are abstracted from this extension using the architecture of the Publish / Subscribe architecture of the [MultiPlug Edge Computing Platform](https://www.multiplug.app/). 

Hardware connections for SMEMA are provided by other extensions, for example [MultiPlug.Ext.RasPi.GPIO](https://github.com/Industry4/MultiPlug.Ext.RasPi.GPIO) or [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes). Network connections for the XML are also provided by other extensions, for example by the use of [MultiPlug.Ext.Network.Sockets](https://github.com/multiplug-hub/MultiPlug.Ext.Network.Sockets). 

The abstracted architecture means that new extensions can be created to interface directly with [OEM manufacturing equipment](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17) or by the use of the in-built REST API. This reduces the time and cost of developing a IPC-Hermes-9852 interface.

