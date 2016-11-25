# Introduction

Data that is to be ingested into geonode can be downloaded from  [World Pop](http://www.worldpop.org.uk/). Other sources are also available and will be described separately on this page.

## Downloading data

The data from the world pop site can be downloaded using a script/manually and the data comes in raster format. Once the data has been downloaded it needs to be ingested in geonode. The geonode uses geoserver and postgres as backend and the data can be ingested using geoserver rest api.

## Geonode docker container

Run `docker exec -it gfdrr-oondra-geonode bash` to log into the docker container. Once inside the docker container you can load data using the geoserver rest API or geonode management commands. All layers that have been loaded into geonode need to be registered in geonode using the geonode commands.


## Geoserver API
Reference material on how to use geoserver Rest API can be accessed at [REST API](http://docs.geoserver.org/stable/en/user/rest/api/)

# Vector Layers

* Publishing a layer

  `curl -v -u username:password -X POST -H "Content-type: text/xml" -d "<featureType><name>airtransportarea</name> 
  </featureType>" http://localhost:8080/geoserver/rest/workspaces/geonode/datastores/geo/featuretypes`

* Creating a style using rest API

  `curl -v -u username:password -X POST -H "Content-type: text/xml"  -d "<style><name>islandarea</name>
  <filename>area.sld</filename></style>"  http://localhost:8080/geoserver/rest/styles`

* Populate an empty style

  `curl -v -u username:password -X PUT -H "Content-type: application/vnd.ogc.sld+xml" -d @/tmp/area.sld 
  http://localhost:8080/geoserver/rest/styles/islandarea`

* Associate a style with a layer, remove the enabled and associate the layer with a style so that it goes to default
  enabled and advertised.

  `curl -v -u username:password -X PUT -H "Content-type: text/xml"  -d "<layer><defaultStyle><name>islandarea</name>
  </defaultStyle><enabled>true</enabled></layer>" http://localhost:8080/geoserver/rest/layers/geonode:islandarea`

# Raster Layers

* Create a geoserver workspace which can be used to store all the world population data. Geoserver starts with a default workspace called geonode.

  `curl -v -u username:password  -XPOST -H "Content-type: text/xml" -d "<workspace><name>geonode</name></workspace>"
  http://localhost:8080/geoserver/rest/workspaces`
 

* Create a geotiff coverage store
  All coverage store should be representative for the country in which we ingesting data for. The coverage can either 
  be the country name or the iso code.

  `curl -u username:password -v -XPOST -H 'Content-Type: application/xml' -d '<coverageStore><name>name_of_coverage</name><workspace>geonode</workspace> <enabled>true</enabled><type>GeoTIFF</type></coverageStore>' http://127.0.0.1:8080/geoserver/rest/workspaces/geonode/coveragestores`

* Upload the downloaded world population file into geoserver.
  `upload the file into coverage store

    `curl -u username:password -v -XPUT -H 'Content-type: text/plain' -d 'file:/geonode/geoserver/data/data/geonode/eritrea/ERI10v3.tif' http://127.0.0.1:8080/geoserver/rest/workspaces/geonode/coveragestores/name_of_coverage/external.geotiff?configure=first\&coverageName=name_of_layer_to_be_shown`

## Geoserver UI
[Loading layers](http://docs.geoserver.org/stable/en/user/gettingstarted/shapefile-quickstart/) provides a explanation on how layers can be published in geoserver.

Using these methods automatically registers the  layers into a geoserver. In order to register the layer with geonode you need to use the geonode management commands.

## Geonode API/Management commands

Data layers can also be loaded within django management  commands.   

* Then execute the command: `python manage.py importlayers data_directory`

* Alternatively if the docker container has been setup with rancher then just log into rancher and execute a shell for that container and execute the command for loading layers.

* Data that has been loaded in geoserver directly needs to be updated in geonode using:

    `python manage.py updatelayers`


## Downloading Population data using API

An API was developed by Samweli to download world pop data through inasafe. The API documentation and source code can be viewed at [World Pop Api](https://github.com/codeforresilience/worldpop-api)

The API utilized can also be used to download population data in QGIS under inasafe.

If you are using a clone of inasafe then you can add a remote of  [Inasafe world pop intergration](https://github.com/Samweli/inasafe/tree/worldpop_integration)  and checkout the worldpop_integration branch .

*  Clone the inasafe git repo in qgis plugins directory by doing: `git clone git@github.com:Samweli/inasafe.git` and then `git checkout worldpop_integration`

* Open Qgis and activate the inasafe plugin

![Population Downloader Icon](https://s32.postimg.org/x6ny5wynp/pop.png)

* A new icon appears on inasafe which allows downloading population data. 

 ![Population downloader](https://s31.postimg.org/kgjlsmrp7/pop_d.png)

* The API only downloads vector outputs and these can be utilized within inasafe. There is need to extend the API to download raster population so that all impact functions can be utilized.

* The tool works by choosing a rectangular area and then download population on that area so there is need to extend the tool to work with irregular shapes example political boundaries.

## Image thumbnails
Once images have been uploaded they have a problem with generating thumbnails url correctly. A trigger has been added to the database to cater for this.    

     CREATE OR REPLACE FUNCTION host_ip() RETURNS trigger AS $host_ip$
     BEGIN
     IF NEW."thumbnail_url" ilike '%localhost:8000%' THEN
         update  base_resourcebase set thumbnail_url =
         replace ("thumbnail_url",'localhost:8000','staging.oondra.kartoza.com') ;
         RETURN NULL;
    ELSE
        RETURN NULL;
    END IF;
    RETURN NEW;
    END;
    $host_ip$ LANGUAGE plpgsql;


`CREATE TRIGGER host_ip AFTER INSERT OR UPDATE OR DELETE  ON base_resourcebase
    FOR EACH ROW EXECUTE PROCEDURE host_ip();`

### Metadata structure

Metadata that is generated by csw is not directly compatible with inasafe because of special characters. So in order to leverage this there are triggers that are fired in the database to correct this behavior so that we get properly formatted metadata.

```
CREATE OR REPLACE FUNCTION host_ap() RETURNS trigger AS $host_ap$
 BEGIN
 IF NEW."metadata_xml" ilike '%&lt;%' THEN
     update  base_resourcebase set metadata_xml =
     replace ("metadata_xml",'&lt;','<') ;
     RETURN NULL;
ELSE
    RETURN NULL;
END IF;
RETURN NEW;
END;
$host_ap$ LANGUAGE plpgsql;

CREATE TRIGGER host_ap AFTER INSERT OR UPDATE  ON base_resourcebase FOR EACH ROW EXECUTE PROCEDURE host_ap();



CREATE OR REPLACE FUNCTION host_bp() RETURNS trigger AS $host_bp$
 BEGIN
 IF NEW."metadata_xml" ilike '%/&gt;%' THEN
     update  base_resourcebase set metadata_xml =
     replace ("metadata_xml",'/&gt;','/>') ;
     RETURN NULL;
ELSE
    RETURN NULL;
END IF;
RETURN NEW;
END;
$host_bp$ LANGUAGE plpgsql;

CREATE TRIGGER host_bp AFTER INSERT OR UPDATE  ON base_resourcebase FOR EACH ROW EXECUTE PROCEDURE host_bp();


CREATE OR REPLACE FUNCTION host_cp() RETURNS trigger AS $host_cp$
 BEGIN
 IF NEW."metadata_xml" ilike '%&gt;%' THEN
     update  base_resourcebase set metadata_xml =
     replace ("metadata_xml",'&gt;','>') ;
     RETURN NULL;
ELSE
    RETURN NULL;
END IF;
RETURN NEW;
END;
$host_cp$ LANGUAGE plpgsql;

CREATE TRIGGER host_cp AFTER INSERT OR UPDATE  ON base_resourcebase FOR EACH ROW EXECUTE PROCEDURE host_cp();
```

These triggers ensures that we get metadata that is structured the same way as insafe.

### World population data naming conventions

Raster data that is downloaded from world pop:http://www.worldpop.org.uk has a naming convention.
Example of data for Tanzania
 * TZA_popmap10adj_v2b.tif  
 * TZA_popmap10_v2b.tif     
 * TZA_popmap15_v2b.tif
 * TZA_popmap15adj_v2b.tif

The first three characters in the name are the ISO Code: https://en.wikipedia.org/wiki/ISO_3166-1 . For example Tanzania has an ISO ALPHA-3 Code TZA. The popmap indicates that it is a population map. The number after popmap indicates the year in which the population was undertaken. (Adj) adjusted to match UN national estimates. version 2b (v2b).

The raster represent alpha version 2010 and 2015 estimates of numbers of people per grid square, with national totals adjusted to match UN population division estimates


## CSW (OGC Catalog Service for the Web)

The OONDRA Staging CSW endpoint is http://staging.oondra.kartoza.com/catalogue/csw

GetCapabilities: http://staging.oondra.kartoza.com/catalogue/csw?request=GetCapabilities&service=CSW&acceptVersions=2.0.2&acceptFormats=application/xml

More information about CSW can be found at [OGC](http://www.opengeospatial.org/standards/cat) or [Geonetwork](http://geonetwork-opensource.org/manuals/2.10.4/eng/developer/xml_services/csw_services.html)

## Working with Metadata in QGIS

In QGIS there is a core plugin called meta search which allows us to search our csw catalogue to see what layers we have and then be able to use them.

The Meta search allows us to do a get capabilities of our csw instance and see what services are available.

Configuring the meta search entails setting  the csw endpoint in the plugin.

![Configure MetaSearch](https://s32.postimg.org/7oly2g3wl/meta1.png)

After configuring the plugin you can search the catalog as noted below:

![Searching catalog](https://s31.postimg.org/wu6kha0zf/geo_search.png)

Searching the catalog is done by using key words assigned to the layer in geonode.

When the search results return a layer you can use it either as a [wms](http://docs.geoserver.org/latest/en/user/services/wms/reference.html) or [wcs](http://docs.geoserver.org/latest/en/user/services/wcs/reference.html)

![WMS](https://s32.postimg.org/b3nutre85/wms.png)

A layer can then be added as a wcs 

![WCS](https://s32.postimg.org/baiz8qu7p/wcs.png)

## Working with metadata in geonode

A layer can be uploaded in geonode and be associated with it's metadata during upload. If a layer has no metadata it can also be edited and metadata can then be entered for that record.

![Geonode metadata](https://s32.postimg.org/segwpvhc5/meta.png)

Metadata can be downloaded in various formats as seen above.

An example of a request to get iso metadata.

Iso Metadata: http://staging.oondra.kartoza.com/catalogue/csw?outputschema=http%3A%2F%2Fwww.isotc211.org%2F2005%2Fgmd&service=CSW&request=GetRecordById&version=2.0.2&elementsetname=full&id=None

## Deploying gfdrr_oondra

Navigate to `/home/web/gfdrr_oondra/deployment` and use the makefile for starting the docker container. 
The folder `/home/web/gfdrr_oondra/deployment/geoserver_data` is the data store for geoserver which is mounted in the container on runtime.

The `/home/web/gfdrr_oondra/deployment/pg` is an external data store for postgres.


* make build to recreate all the containers.

* make run to run all the containers.

Alternatively the containers can be started by using docker-compose.
* docker-compose up -d



 

  


