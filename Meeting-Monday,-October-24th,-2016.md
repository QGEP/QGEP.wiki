# Meeting Tuesday, August 30th, 2016

Time: 10:00 to 12:45
Place:  Thun ([Holinger](https://www.google.ch/maps/dir/Bahnhof+Thun,+Seestrasse+2,+3600+Thun/Spring+Ingenieur+AG,+L%C3%A4nggasse+9,+3600+Thun/@46.7545907,7.6254745,494m/data=!3m2!1e3!4b1!4m14!4m13!1m5!1m1!1s0x478fb2e89a6dd537:0x51ce0207a5aa364!2m2!1d7.629691!2d46.754913!1m5!1m1!1s0x478fb2c280aec327:0xfd6d18aec42a944!2m2!1d7.6250143!2d46.7533835!3e2?hl=de))

Present: DR, KF, MK, SB, UK, Max Loriol, Valentine Arrieta (Geoconseils sa), Stéphane Perret (Lausanne), MT (Prilly), 
Excused: AN, Andreas Vonlaufen (Uster), OS

# Agenda

Please add your topics and progress

## Main focus
* Follow up on defined priorities till end of year

## Organizational:
* Protocol updated from [last meeting] (https://github.com/QGEP/QGEP/wiki/Meeting-2016-08-30)
* Module Assainissement / QGEP / Esquisse du potential de collaboration - Meeting in Pully with members of SIGE, 13.9.2016 afternoon - feedback and results
* Contact to GEPView customers and waste water associations (SB)

## Upcoming events:
* to be defined

## Technical updates on:
* Main focus for development of the last 2 months were: 
  * Improvements in forms (Sponsored by Zug)
  * Introduction of curves
* [User documentation] (https://github.com/QGEP/docs) SB improved English version. Please check and comment. Who will do French and German? 
* Demo project: Needs latest release of QGIS (Developer version to run without warnings)
* INTERLIS import / export - successful import and export of pilot data. Using of ili2pg. Found solution to generate tid for ili2pg schema on the fly. SQL statements to translate from/to qgep schema and translation English/German and differences in attribute names or values (older versions). Contact SB / KF if you want to use import/export scripts for your own projects. Available in [github datamodel/interlis] (https://github.com/QGEP/datamodel/pull/22)
* Project generator for QGEP and qwat (MK) - planned for Q1/Q2 2016 - update on development (MK)
  * [Specifications from OpenGIS (WIP)](https://github.com/opengisch/metaproject/tree/master/rfc)
  * TO DO: MK give an update on status, call for support, check for synergies with different modules (qwat, QGEP, other projects)
* Proposal QGEP: Labeling special structures outside of polygon (AN) - offer from Nyall - Participation by MT (Prilly)
* New expression functions in QGIS master that can help to label inlets/outlet numbers (AN) - e.g. (E1, E2, A1, A2, etc. - in german). See https://github.com/qgis/QGIS/commit/e110ba7d54b0ac7d3f63e8ed7eaebb2845f9f38c and https://github.com/qgis/QGIS/commit/da78ddeb7cb79eabccb48d9707ea15d9e9b16d50 
* QGIS: what is important for QGEP
  * (**2.18**) [Client side default values](https://github.com/qgis/QGIS/pull/3418)
* Pilot project to develop qheat - module for distant heating (KF) - update from KF

## Next meeting: 
to be defined