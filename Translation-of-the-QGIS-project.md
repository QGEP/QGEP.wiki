1.	Download the `.ts` file from transifex: [https://www.transifex.com/qgep/qgep-project/qgep_ents/](https://www.transifex.com/qgep/qgep-project/qgep_ents/)
2.	Download `qt linguist` : [https://github.com/thurask/Qt-Linguist/releases](https://github.com/thurask/Qt-Linguist/releases)
3.	Open `.ts` file with `qt linguist`
4.	File > Release as > save `.qm`
5.	The `.qm` file must have the save name as the project + underscore + the lang abbreviation. For instance: `qgep.qgs` > `qgep_fr.qm`
6. Open the `.qgs` file with qgis
7. To change the qgep value list in your langage, you have to edit the `.qgs` file and replace all the `value="value_en"` with your langage abbreviation (for instance `value="value_fr"`)

Source: [https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/](https://new.opengis.ch/2018/09/11/qgis-speaks-a-lot-of-languages/)