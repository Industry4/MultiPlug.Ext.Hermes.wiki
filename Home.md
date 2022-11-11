# FAQs
## What is MultiPlug.Ext.Hermes?
**MultiPlug.Ext.Hermes.dll** is a .NET MultiPlug Extension facilitating the Conversion of **IPC-SMEMA-9851** signals to **[IPC-Hermes-9852](https://www.the-hermes-standard.info/)** messages and back again. The hardware I/O interface connections to SMEMA and network connections for the XML are abstracted from this extension using the architecture of the Publish / Subscribe architecture of the [MultiPlug Edge Computing Platform](https://www.multiplug.app/). 

Hardware connections for SMEMA are provided by other extensions, for example [MultiPlug.Ext.RasPi.GPIO](https://github.com/Industry4/MultiPlug.Ext.RasPi.GPIO) or [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes). Network connections for the XML are also provided by other extensions, for example by the use of [MultiPlug.Ext.Network.Sockets](https://github.com/multiplug-hub/MultiPlug.Ext.Network.Sockets). 

The abstracted architecture means that new extensions can be created to interface directly with [OEM manufacturing equipment](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17) or by the use of the in-built REST API. This reduces the time and cost of developing a IPC-Hermes-9852 interface for SMT OEM machine builders.

## What is the MultiPlug Edge Computing Platform?
Multiplug is a extendible .net platform to allow the creation of (web) Browser User Interfaces but intended to be run on the Edge (aka Intranet) and directly on the target device. Natively it provides REST APIs for data connections and web sockets for live user interface updates. The interaction between MultiPlug Extension occurs via Publish / Subscribe architecture of data events. On **Microsoft Windows** it runs as a **service** using .NET Framework, on **Linux** it runs as a **daemon** using the [Mono .NET framework](https://www.mono-project.com/).

