[<<- **Back** to User Manual Index](User-Manual)

This page covers the Options and Settings found at the following URL: `/extensions/MultiPlug.Ext.Hermes/lane/downstream/data/`

#### Chapters
* [Data Starvation](#Data-Starvation)
* [Data Validation](#Data-Validation)
* [See Also](#see-also)

## Data Starvation

## Data Validation
Data Validation allows you to create no-go failure situations by comparing, using `Equal` or `Not Equal` methods, to fixed values or variable values taken from the [Scan Station](User-Manual-Lane-Scan-Station). This happens on the Downstream so a Hermes Board Record will be checked on exit of the SMT Machine, if you want the Board to be validated on Entry instead, Data Validation is also available on the [Upstream](User-Manual-Lane-Upstream-Data#Data-Validation).

**Examples**
* NULL or Blank values.
* Replacing Hermes Property values with values taken from the Scanned Value.
* Barcodes are identical between the Hermes Property and the Scanned Value.