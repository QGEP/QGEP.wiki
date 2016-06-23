# Meeting 15.6.2016 

Time: 13:45 to 15:00
Place:  Bern, University
Participants: Koni Fischer, Denis Rouzaud, Valentine Arrieta, Max Loriol, Roger Maurer, Maxime Trolliet, Matthias Kuhn

# Agenda
## Status update

 * Migration at Geoconseils advanced well, almost everything migrated, first tests started, beginning of July: dual use of the existing solution next to QGEP

## Important features

 * Linking existing reaches to existing wastewater networkelement
 * A new form to select maintenance events to visualize on the map canvas
   * D.R., K.F., M.K. internal discussion
 * [Pictures for wastewater structures #199] (https://github.com/QGEP/QGEP/issues/199)
   * Datamodel side, do we need a new table linked to wastewater structure or do we attach it to a maintenance event? If it's the second one, how do we choose the "favorite" picture(s) which are shown on the wastewater structure's form?
   * Implementation with relations and external resource widget

## Organizational:
* Protocol updated from [last meeting] (https://github.com/QGEP/QGEP/wiki/Meeting-2016-04-13)
* Welcome of two new members: Geoconseil SA and Ville de Lausanne - Le service de l’eau 
* Presentations and support: 
  * Presentation at geoconseils sa (April 26th by SB), support for installing demo project (April 27th by MK)
  * Presentation to delegation from Austria visiting city of Uster (May 20th by SB)
  * Poster session at geosummit (Wednesday and Thursday 8./9.2016 SB - got a bunch of new candidates and interested people that wanted the poster.
  * Contact to GEPView customers and waste water associations
* Hand in invoices for QGEP coordination Jan - June and developments

## Upcoming events:
* [2nd Developer conference for QGIS] (https://www.qgis.ch/de/termine/2nd-international-qgis-user-and-developer-conference-2016) 25./26.5.2016 and additional days in Girona, Spain
* Freie Geodaten, Fernerkundung, Katastrophenmanagement und Landinformation – das sind die Schwerpunkte der [FOSS4G-Konferenz 2016] (http://2016.foss4g.org/home.html). Diese weltweit größte internationale Konferenz für Open Source Geoinformationssystme (GIS) lädt vom 24. bis 26. August 2016 zum ersten Mal nach Bonn ein. [Call for workshops] (https://proposals.2016.foss4g.org/account/login/) till 21. March, [call for Posters and Papers] (http://2016.foss4g.opencts.org/ocs/index.php/at2016foss4g/FOSS4G2016AT/schedConf/cfp), till May 26th 2016.
* [Aqua Urbanica 2016 -  26./27. September 2016, Dübendorf] (http://www.aqua-urbanica.org/) - decided not to hand in paper, not sure whether could participate (SB)
* Roger Maurer organised a QGIS-CH booth at the upcoming ASIT-VD meeting in Lausanne, on Tuesday, October 4. The plan is to present QGIS-CH, qWat and QGEP. See https://www.asitvd.ch/agenda-asitvd/item/216-journee-asit-vd-2016.html They expect 300 attendees at the meeting. TO DO: Check who could help present QGEP

## Technical updates on:
* Main focus for development of the last 2 months were: 
  * Moving of manholes [#132] (https://github.com/QGEP/QGEP/issues/132) - see video in issue to see what was approved
  * Deleting of objects manhole/special structure and reach [#143] (https://github.com/QGEP/QGEP/issues/143)
  * German and French project version - main hindering point that other engineering companies start to use QGEP - which files to we have to edit / keep updated for this? [#106] (https://github.com/QGEP/QGEP/issues/106) - wait for project generator
* [User documentation] (https://github.com/QGEP/docs) could need some inputs from members. SB started to improve English version - who could do French and German? Please contact SB if you need help to document.
* Demo project: Needs latest release of QGIS (Developer version to run without warnings)
* INTERLIS import / export - successful import and export of pilot data. Using of ili2pg. Found solution to generate tid for ili2pg schema on the fly. SQL statements to translate from/to qgep schema and translation English/German and differences in attribute names or values (older versions). Contact SB / KF if you want to use import/export scripts for your own projects. TO DO: Make available on github

Next meeting
============

* [30.8. or 6.9., 9.15, Thun if possible ] (https://github.com/QGEP/QGEP/wiki/Meeting-2016-08-30)
* SB can only 30.8 - others please comment
