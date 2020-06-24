<h1>Geoserver for OHDM</h1>
GeoServer is an open source server for sharing geospatial data. This Wiki is a guide on how to set up your database, configure Geoserver and OpenLayers for use with time sensitive rendering and cacheing for OHDM.

## Requirements
*  PostGis Database with hstore extension

## Setting up the DB
These steps are needed to create a database out of osm files with which we can work with.
We recommend to put all files in the same directory
1. Create the schemas "intermediate", "ohdm" and "geoserverrendering" [you can name them however you want but for demonstration purposes we use those]
2. Download the latest Version of the OHDMConverterTool [here](https://github.com/OpenHistoricalDataMap/OSMImportUpdate)
3. Download any OSM File which you want to convert
3. Create the files "intermediate_parameter.txt", "ohdm_parameter.txt" and "geoserverrendering_parameter.txt"
