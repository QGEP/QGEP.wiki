### Preparation:
[Installation of ogr2ogr with osgeo4W](https://github.com/qgep/QGEP/wiki/Installation-of-ogr2ogr-package-with-osgeo4w)

## Dokumentation:
[INTERLIS 2 in QGIS, Pirmin Kalberer] (http://geo-ing.ch/cmsfiles/geoing_interlis2_04-06-2015_4_kalberer_sourcpole.pdf): Weiterbildungseminar GEO+ING 4.6.2015

[Kreisbögen in QGIS und OGR, QGIS Interlis Plugin, Primin Kalberer] (http://www.qgis.ch/de/ressourcen/anwendertreffen/2015/curved-geometries-interlis-with-ogr-and-qgis) QGIS Anwendertreffen 2015

[Eigene GIS-Fachapplikationen mit QGIS 2 erstellen] (http://giswiki.hsr.ch/Eigene_GIS-Fachapplikationen_mit_QGIS_2_erstellen) HSR Wiki

[QGIS Python Plugins Repository - INTERLIS] (https://plugins.qgis.org/plugins/interlis/)

### Installation of the INTERLIS Extension in qgis:
This installs the INTERLIS Extension to qgis that is based on the [INTERLIS Driver](http://www.gdal.org/drv_ili.html) for ogr2ogr but provides also a GUI to it.

* Menu Erweiterungen/Erweiterungen verwalten und installieren ...

![Extension "interlis" is now installed](http://www.dabase.ch/imgs/qgep/qgis_erweiterung_interlis_024_18082014_111208.jpg)
(Right click images and open in new tab to enlarge them)

* Erweiterung **interlis **suchen bzw. wählen und dann auf installieren klicken.

![INTERLIS extension is installed and has own menu point and icon](http://www.dabase.ch/imgs/qgep/qgis_erweiterung_interlis_025_18082014_111259.jpg)
* Nach erfolgreicher Installation erscheint die Erweiterung im Menu als eigener Punkt.
![INTERLIS extension is installed and has own menu point and icon](http://www.dabase.ch/imgs/qgep/qgis_erweiterung_interlis_025_18082014_111259.jpg)

* Bei der Wahl öffnet sich das GUI für den Import von INTERLIS Daten.
![INTERLIS extension GUI](http://www.dabase.ch/imgs/qgep/qgis_erweiterung_interlis_027_18082014_112551.jpg)

1. Wahl der Transferdatei / Selection of transfer file (INTERLIS 1 or 2).
2. Modelllookup (_wie funktioniert dieser?_)
3. IlisMetaModell (kann mit dem Compiler erzeugt werden - Output Tab wählen, dort IlisMeta angeben (Endung *.imd)
4. Speicherort wählen (_what is correct for import of demo data?_)
5. Allenfalls zusätzliche ogr Configuration laden (optional) - _TO DO Example?_
6. Auf den Button "Import" klicken

![Selection of coordinate system](http://www.dabase.ch/imgs/qgep/qgis_erweiterung_interlis_028_18082014_113053.jpg)
Die einzelnen Tabellen in der Transferdatei werden aufgelistet und können einzeln oder alle ausgewählt werden. Es erscheint jeweils eine Maske für zusätzliche Infos (Koordinatensystem etc.).

Nach erfolgreichem Import erscheinen die neuen Daten im Layermenu.