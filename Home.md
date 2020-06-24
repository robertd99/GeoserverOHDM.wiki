<h1>Geoserver for OHDM</h1>
GeoServer is an open source server for sharing geospatial data. This Wiki is a guide on how to set up your database, configure Geoserver and OpenLayers for use with time sensitive rendering and cacheing for OHDM.

## Requirements
*  PostGis Database with hstore extension
* create the schemas "intermediate", "ohdm" and "geoserverrendering" [you can name them however you want but for demonstration purposes we use those]

## Setting up the DB
These steps are needed to create a database out of osm files with which we can work with
1. Download the latest Version of the OHDMConverterTool [here](https://github.com/OpenHistoricalDataMap/OSMImportUpdate)
2. 