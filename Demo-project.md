This page is about a demo project that is able to show the main functionality of QGEP.

## Target audience
The demo is intended as a mean for an assisted demonstration to an interested party.
It is not intended as a one-click download-and-run look-at-it-yourself demo.
People that install the demo are expected to be able to setup QGIS, install an additional plugin repository, install a plugin and do some trivial postgres connection configuration.

## Contents
* PostgreSQL/PostGIS database populated with demo data (Arbon)
  * Available as docker instance (qgep/demo01) for easy setup
  * Available as sql dump for environments with existing database
* Project file
  * Based on current `abwasser_werkplan.qgs` with symbology
  * Forms will be designed (.ui files) based on gepview forms
    * Reach
    * Manhole
    * Cover
    * Wastewater Structure
  * Relations based on beforementioned tables will be defined
* Installation instructions
* Video tutorials

## Further duties
* Check QGEP plugin compatibility with QGIS 2.4