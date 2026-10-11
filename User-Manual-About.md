[<<- **Back** to User Manual Index](User-Manual)

This page covers the Options and Settings found at the following URL: `/extensions/MultiPlug.Ext.Hermes/about/`

#### Chapters
* [Check for Updates](#Check-for-Updates)
* [Current Version](#Current-Version)
* [Software Licensing](#Software-Licensing)
* [SMEMA Simulation and Debugging](#SMEMA-Simulation-and-Debugging)
* [See Also](#see-also)

## Check for Updates

Scan or [Click](https://updates.multiplug.app/apps/MultiPlug.Ext.Nuget/Update-Checker/?multiplug.ext.hermes) the QR Code to check for Software Updates. Scanning allows the checking of the latest version using the internet connection of the mobile device you used to scan the code in situations where the device running MultiPlug.Ext.Hermes doesn't have a internet connection.

To manually check the latest version navigate to the following URL and upload your Recipe File: [updates.multiplug.app](https://updates.multiplug.app/)

## Current Version

The latest version can be found on the [Releases](https://github.com/Industry4/MultiPlug.Ext.Hermes/releases) page of GitHub or on [Nuget](https://www.nuget.org/packages/MultiPlug.Ext.Hermes).

## Software Licensing

A software license file can be downloaded from [4IR.UK British Systems](https://www.4ir.uk/support/licensing/hermes/). The file can then be added to this page.

You will require:
* `Device ID`, which is shown on this page
* `License Key` which can purchased from a [Software Reseller](https://www.smartfactorydirect.com/multiplugexthermes-software-license) or may be the serial number of the device MultiPlug.Ext.Hermes is running on. Contact your Vendor for clarification.

## SMEMA Simulation and Debugging

Virtual SMEMA controls which are useful for software integration development are available from the URL: `/apps/multiplug.ext.hermes/smema-mimic/`. For this to work the following setup needs to be applied:

**Setup**

* [Upstream SMEMA](User-Manual-Lane-Upstream-SMEMA) `Machine Ready` should be subscribed to the Event `SMEMA-Mimic-Upstream-Machine-Ready`
* [Downstream SMEMA](User-Manual-Lane-Downstream-SMEMA) `Good Board Available` should be subscribed to the Event `SMEMA-Mimic-Downstream-Board-Available`
* [Downstream SMEMA](User-Manual-Lane-Downstream-SMEMA) `Bad Board Available` should be subscribed to the Event `SMEMA-Mimic-Downstream-Failed-Board-Available`
* Remove all other subscription to SMEMA events if present

## See also

### Related YouTube Videos
* [Software Updates](https://www.youtube.com/watch?v=rSQmxAHE0kE)
* [Checking for Software Updates](https://www.youtube.com/watch?v=3ZwGhbYU-vA)
* [For Software Engineers and Integrators of IPC-Hermes-9852](https://www.youtube.com/watch?v=G3o2Ao0ZPxM)
