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
4. Create the files "intermediate_parameter.txt", "ohdm_parameter.txt" and "geoserverrendering_parameter.txt" <br>
5. Configurate the parameter files as shown: <br> <br>
servername: _yourServername_ <br>
portnumber: _yourPGportnumber_ <br>
username: _yourPGusername_ <br>
pwd: _yourPGpassword_ <br>
dbname: _yourDBname_ <br>
schema: _yourSchemaname_ <br> <br>
****Example for ohdm_parameter.txt:****<br> <br>
servername: 127.0.0.1 <br>
portnumber: 5432 <br>
username: postgres <br>
pwd: 1234 <br>
dbname: berlin <br>
schema: ohdm <br>

6. Run the following commands: 
*  java -classpath _yourJDBCdriver.jar_ -jar OHDMConverterTool.jar -o _yourOSMfile.osm_ -i intermediate_parameter.txt
* java -classpath _yourJDBCdriver.jar_ -jar OHDMConverterTool.jar -i intermediate_parameter.txt -d ohdm_parameter.txt
* java -classpath _yourJDBCdriver.jar_ -jar OHDMConverterTool.jar -d ohdm_parameter.txt -g geoserverrendering_parameter.txt

The geoserverrendering schema should now be filled with 12 Tables.

