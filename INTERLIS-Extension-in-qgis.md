### # Preparation:
Installation of ogr2ogr with osgeo4w

### # Installation of the INTERLIS Extension in qgis:
This installs the INTERLIS Extension to qgis that is based on the [INTERLIS Driver](http://www.gdal.org/drv_ili.html) for ogr2ogr but provides also a GUI to it.

Menu Erweiterungen/Erweiterungen verwalten und installieren ...
Erweiterung **interlis **suchen bzw. wählen und dann auf installieren klicken.

Nach erfolgreicher Installation erscheint die Erweiterung im Menu als eigener Punkt.

Bei der Wahl öffnet sich das GUI für den Import von INTERLIS Daten.

1. Wahl der Transferdatei.
2. Modelllookup (wie funktioniert dieser?)
1. IlisMetaModell (kann mit dem Compiler erzeugt werden - Output Tab wählen, dort IlisMeta angeben (Endung *.imd)
3. Speicherort wählen 
4. Allenfalls zusätzliche ogr Configuration laden (optional)
5. Auf den Button "Import" klicken

Die einzelnen Tabellen in der Transferdatei werden aufgelistet und können einzeln oder alle ausgewählt werden. Es erscheint jeweils eine Maske für zusätzliche Infos (Koordinatensystem etc.).

Nach erfolgreichem Import erscheinen die neuen Daten im Layermenu.


