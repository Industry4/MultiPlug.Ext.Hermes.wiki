<p align="center">
<img width="382" height="69" alt="The Hermes Standard" src="https://github.com/user-attachments/assets/fc5aee8e-dffb-442b-9550-6df7baf5bd69" />
</p>

#### Chapters
* [What is MultiPlug.Ext.Hermes?](#what-is-multiplugexthermes)
* [User Manual](#User-Manual)
* [Runtime Digital Twin Animation](#Runtime-Digital-Twin-Animation)
* [FAQs](#faqs)
* [Software Developers](#Software-Developers)

## What is MultiPlug.Ext.Hermes?
**MultiPlug.Ext.Hermes.dll** is a .NET [MultiPlug](https://www.multiplug.app/) Extension facilitating the Conversion of **[IPC-SMEMA-9851](https://en.wikipedia.org/wiki/SMEMA)** signals to **[IPC-HERMES-9852](https://www.the-hermes-standard.info/)** messages and back again.

The hardware I/O connection interfaces to SMEMA and network connections for the XML are abstracted from this Extension using the Publish / Subscribe architecture of the MultiPlug Edge Computing Platform. 

Hardware connections for SMEMA are provided by other Extensions, for example [MultiPlug.Ext.RasPi.GPIO](https://github.com/Industry4/MultiPlug.Ext.RasPi.GPIO) or [MultiPlug.Ext.Brainboxes](https://github.com/Industry4/MultiPlug.Ext.Brainboxes). Network connections for the XML are also provided by other Extensions, for example by the use of [MultiPlug.Ext.Network.Sockets](https://github.com/multiplug-hub/MultiPlug.Ext.Network.Sockets). 

The abstracted architecture means that new extensions can be created to interface directly with [OEM manufacturing equipment](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17) or by the use of the in-built REST API. This reduces the time and cost of developing a IPC-Hermes-9852 interface for SMT OEM machine builders.

## User Manual
* [User Manual Index](User-Manual)

## Runtime Digital Twin Animation

<img width="1001" height="693" alt="ipc-hermes-9852-Runtime" src="https://github.com/user-attachments/assets/3fd573a3-7ec1-4347-9da4-c90118f15104" />

### See More
* [Create New PCB Record](Create-New-PCB-Record-Runtime-Animation)
* [Product Recipe Changeover](Product-Recipe-Changeover-Runtime-Animation)
* [Scan Station](Scan-Station-Runtime-Animation)
* [Inspection Station](Inspection-Station-Runtime-Animation)

# FAQs
## Can I use the .dll in my own bespoke software?
Unfortunately not. The .dll is an Extension of MultiPlug Edge Computing Platform and not a software development library. 

You can run Multiplug and MultiPlug.Ext.Hermes along side you existing software solution as a Windows Service or Linux Daemon and communicate with it via a REST API or another bespoke MultiPlug Extension. [Learn More](https://www.youtube.com/watch?v=M-qtlJRsTUU)

## What are my SMT OEM Integration Options?
* YouTube: [The Hermes Standard OEM Integration Options](https://www.youtube.com/watch?v=M-qtlJRsTUU)

## What is the MultiPlug Edge Computing Platform?
Multiplug is a extendible .net platform to allow the creation of (web) Browser User Interfaces but intended to be run on the Edge (aka Intranet) and directly on the target device. Natively it provides REST APIs for data connections and web sockets for live user interface updates. The interaction between MultiPlug Extension occurs via Publish / Subscribe architecture of data events. On **Microsoft Windows** it runs as a **service** using [.NET Framework](https://en.wikipedia.org/wiki/.NET_Framework), on **Debian Linux** it runs as a **daemon** using the [Mono .NET framework](https://www.mono-project.com/).
* [Install MultiPlug](https://www.multiplug.app/)

## Who Maintains this Extension?
[4IR.UK British Systems](https://www.4ir.uk/contact-us) has created this extension and expects it will be beneficial for the SMTA community. 

## What does it cost?
MultiPlug.Ext.Hermes currently runs with a 60 minute evaluation and a Licence [can be purchased](https://www.smartfactorydirect.com/multiplugexthermes-software-license). The maintainer of the software, 4IR.UK British Systems, is ready to have any conversations regarding volume deployments so contact them directly.

The cost of the licence maybe bundled with associated hardware. For example the [SMEMA Hermes Adaptor](https://www.the-hermes-standard-smema-adaptor.info/).

## What Hermes Standard features are supported?

* **The Hermes Standard 1.6**. The latest Hermes Standard is published at [the-hermes-standard.info](https://www.the-hermes-standard.info/download/)
* [View a list](What-MultiPlug.Ext.Hermes-Supports) of what Hermes Standard features MultiPlug.Ext.Hermes supports

## Where can I Download it?
* Download the `.nupkg` file from [GitHub](https://github.com/Industry4/MultiPlug.Ext.Hermes/releases) or [Nuget](https://www.nuget.org/packages/MultiPlug.Ext.Hermes) and then sideload it into your [MultiPlug](https://www.multiplug.app/) instance.

## Other Features

| Feature                            | Supported   | Comment                   |
| --------------------------------   | ----------- | ------------------------- |
| Control Multiple Lanes             | Yes         | Each lane will need it's own Network Socket connections|
| (web) Browser User Interface       | Yes         | Over http port 80, https 443 Planned. [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/47#issuecomment-1277614453)|
| Scan Station                       | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/33) [and Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/44)|
| Hermes Data via External Source    | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/29)|
| Auto generate Hermes Data          | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/4)|
| Inspection Station                 | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/10)|
| IPC CFX Integration                | No*         | Planned |
| REST API for SMEMA control         | Yes         | [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/17)|
| International Language Support     | No          | Planned [Read Me](https://github.com/Industry4/MultiPlug.Ext.Hermes/issues/149) |

## Software Developers
* [SMEMA Simulation and Debugging](User-Manual-About#SMEMA-Simulation-and-Debugging)
* [REST API](REST-API)
* [OEM Integration Options](https://www.youtube.com/watch?v=M-qtlJRsTUU)