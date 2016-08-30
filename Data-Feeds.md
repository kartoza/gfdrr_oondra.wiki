# Introduction

The onus is for the project to identify feeds in which data sources can be used live and hence no maintenance overload and also for some datasets which are not available as live feeds to be available in our catalogue so that users can search and download the data and metadata so that impact functions can be used on the datasets.  

## Live Feeds

Live feeds are datasets that do not need to be downloaded in our geonode instance. These datasets are usually remote and can be accessed by direct interaction of the API. For datasets which are live feeds users will need to generate the keywords for their layers (or we automate it) so that they can be used as exposure/hazard layers in inasafe

## Non Live Feeds

Data sets are downloaded and keywords are generated and then ingested into geonode so that users can search the catalogue instance of our geonode and utilise the datasets in geonode. For data that is not live feeds it will be downloaded from our geonode instance bundled with generated metadata document for any user to instantly use in geosafe.

## Data sources Available

The [data sources](https://docs.google.com/spreadsheets/d/1ZkL4QzzbUSb7AD5ElLwVfVXtra3XHvzJqeRpO4v_ZUw/edit#gid=0)
is a list of URL that we will search and try to identify which data sources can be used as live feeds and which ones need to be processed. Although the list is quite comprehensive, any other source of data that we find should also be appended to this.

* Flood affected areas (UNOSAT, FAO)
  Although the site deals and explains flooding that occurs across the globe, it is not a portal or data 
  repository. The site is a hub of information describing floods that occurred in various countries.

* Monsoon flood prone areas (OCHA)
  It provides details about the state of flooding in Pakistan as well as other information relating to flooding.
  The main flooding that is mentioned is monsoon floods. 
  Data: https://www.humanitarianresponse.info/en/operations/pakistan/hdx-datasets#table/1 provides various 
  datasets but none which relates to flood data as polygons/raster or population

* ITHACA Extreme rainfall detection system
  Provides real time monitoring system for various weather phenomenon. The monitoring is specific to certain
  countries and data is also limited to raster downloads for various data sets like Cumulated Forecast,
  Cumulated Near-Real-Time. There are no flood layers or any significant hazard/exposure layers that can be utilized.

* [Global Flood Awareness System ](http://www.globalfloods.eu/)
  Provides live monitoring feeds for meteorological system. Various wms are available and data can be downloaded
  by accessing the metadata.

* Official country statistics

 Data is available in csv format for the population of the country per district. Download of the corresponding
 administrative boundary and join the layer. The data is based on the census of 2012

* Facebook better maps ()
  The site describes the collaboration by Facebook, digital globe and NASA in it's effort to produce better 
  population maps. There is mention of the data being available in summer of 2016 but no links have been provided
  yet.

* Land use data for Tanzania (International Livestock research Institute)
  Land use data available listing the various classes. The url for the data is (http://192.156.137.110/gis/postdownload.asp?dfile=zipfiles/Tanzania/Landuse.zip)

* Earthquake data
  Shake maps data can be downloaded from (http://earthquake.usgs.gov). Once they are downloaded we will need 
  to be processed in inasafe by converting the grid to an shake-map.

* Flood Tags
  Provides an api in which data can be queried so that flood layers can be accessed based on the tweets
  that has been sent by people. The api can be accessed at https://api.floodtags.com/v1/tags
  
  



  


