Following [codesprint discussion](https://github.com/QGEP/QGEP/wiki/Meeting-2019-08-21) about Wincan import/export.

For technical terms see the glossary hereby provided.

## About wincan data and QGEP compatibility

Wincan Data are the product of inspection companies, providing, videos, images and expertise reports of the inside of wastewater structures and reaches.

1. Communities provides maps and object identifiers of their wastewater data to the inspection companies
2. Companies perform the inspection and provide wincan data
3. Communities links the received data to their wastewater network

![Data Exchange](https://i.imgur.com/8DSZMJm.png)

Wincan data comes in wincan format which is currently evolving from V8 to VX which requires some adaptation for the people who actually receive these data.

QGEP Data model with additionnal VSA-KEK extension (provided by default with QGEP) is **fully supporting inspections** and maintenance data like provided from inspection companies :

![SIA 405 and VSA KEK on QGEP](https://i.imgur.com/0I0amFG.png)

## Existing solutions to integrate wincan data to QGEP

[Wincan 2 QGEP](https://github.com/QGEP/qgis_wincan2qgep) is a QGIS 2.X Plugin which enables users to enter inspection data from wincan V8 xml files directly to QGEP model. A [technical documentation](https://share.oslandia.net/public/5a4aca) exists actually in french only.

## Currently in developpement

* Wincan 2 QGEP Support on QGIS 3.X

Actual wincan 2 QGEP QGIS plugin is being updated from QGIS 2.X to QGIS 3.X in the next months.

* Wincan QGIS VX Integration

A QGIS Wincan VX import plugin has [been developped recently](https://github.com/WinCan/QGISPlugin)

## Future developments

**VSA KEK Import**

Providing  wastewater cadastral data (SIA 405 Interlis) inspection companies should enable these to **provide an extended VSA KEK** as return product to the communities for easier Wincan integration.

A number of aspects should be handled or taken care of :

* Provide a prefix to the inspection company to avoid non unique OID generations.
* Handle conflict resolution avalaible to the user when importing these data to their main database.

Some requirements for developping purposes:
* Actual data set in VSA KEK provided by an inspection company
* Actual QGEP data set as target for the previous element integration



