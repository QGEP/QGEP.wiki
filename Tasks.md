# Tasks
# Translation English
* DONE - SIA 405 Abwasser
* DONE 4.4.2012 - VSA-DSS - Einzugsgebiete (Catchement areas) - directly on Metadabase (SB, AN)
* DONE 16.4.2012 - Organisation - Subclasses (SB)
* 20.5.2012 - Ueberlauf etc. (SB and others)
* Rest of VSA-DSSS 
* VSA-KEK
* other extensions
 
# SQL Create Statement:
* DONE 13.4.2012 - Foreign Keys (SB)
* DONE 13.4.2012 - Geometry Tables (SB) - Input from (DR) - exact code
* DONE 13.4.2012 - Temporary OBJ_ID (STANDARD OID VARCHAR*16)
* DONE 13.4.2012 - Values Code als INSERT Statement ergänzen (ID von Metadatenbank) (SB)
* IN PROGRES 16.4.2012 - Run SQL Create Statement (AN, DR) - Create Doku for all
* DONE 16.4.2012 - Create Diagramm
* Improvments of Diagramm (DR)
* New Indexes (AN)
* Text-Classes (SB)
* Historie tracking (DR)
* Shortcut list for tablenames (SB)

# Implementation Incremental mechanism on Postgres
* 20.5.2012 - STANDARD OID (AN)
* 31.5.2012 - Communication between PostGIS and QGIS

# Importing existing data
* Import Transferdatensatz SIA 405 Abwasser to DABASE -> Import in Postgres (KF)
* Import project Fischer Ing DABASE -> Import in Postgres (KF)

# Visualize existing data
* from mid May on - Data from Fischer Ing. (KF)

# User Interface
* Translation of workflow paper (DR with Roger Maurer (RM))
* One to many relations - is not solved yet - Problem of QGIS (AN with Jürgen Fischer)
* 4.4.2012 - Introduction from (DR) for UK and KF
* First draft based on Workflow paper (UK) with support of DR
* August - Language Files for GUI - do at the end, when GUI is working
* Include Construction Tools - e.g. "Intersect it" https://github.com/3nids/intersectit/wiki
* Forms, Requierments (AN, DR) Quotation (MH)

# Export Interface from QGEP to SWMM
* EPA SWMM Downloads - http://www.chiwater.com/Software/SWMM/swmmdownload.asp

# Tracking of changes (Mutationen)
* Option a) VSA-DSS MUTATION Table - with Triggers from Postgis
* Option b) Roll back system with a new row entry for each modification of a feature