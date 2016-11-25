# Oondra Layers

All layers that have been populated in oondra have inasafe keywords assigned to them. This allows them to be used as hazard/exposure and aggregation layers. There are two main methods in which a user can run analysis. The two techniques is by running layers directly in geosafe or running analysis using QGIS.

## OOndra Interface
Ooondra acts as a central data repository for inasafe. Layers and metadata can be downloaded in various formats and used in analysis.

[Welcome Interface](https://s4.postimg.org/pofl7ii4d/oon1.png)

Users can browse layers without logging in and download metadata associated with that layer. The downloaded layer and metadata should be in the same folder.

Example:
* flood.shp
* flood.shx
* flood.prj
* flood.qpj
* flood.xml - This should be name of the metadata document you have downloaded from oondra.

## Metadata structure

Currently Inasafe allows metadata to work with their own header specifications. In order to allow the metadata xml to be used with inasafe in QGIS,users have to open the `metadata.xml` file in an text editor and replace the following items.

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- pycsw 2.0.0-alpha1 -->
<csw:GetRecordByIdResponse xmlns:csw="http://www.opengis.net/cat/csw/2.0.2" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:dct="http://purl.org/dc/terms/" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:gml="http://www.opengis.net/gml" xmlns:ows="http://www.opengis.net/ows" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/cat/csw/2.0.2 http://schemas.opengis.net/csw/2.0.2/CSW-discovery.xsd"><gmd:MD_Metadata xsi:schemaLocation="http://www.isotc211.org/2005/gmd http://www.isotc211.org/2005/gmd/gmd.xsd">
```

Should be replaced with:

```
<?xml version="1.0" encoding="UTF-8"?>
<gmd:MD_Metadata xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.isotc211.org/2005/gmd http://www.isotc211.org/2005/gmd/gmd.xsd">
```

The footer section of the metadata also needs to be replaced.
```
</gmd:MD_Metadata></csw:GetRecordByIdResponse>
```
Will be replaced with:
```
</gmd:MD_Metadata>
```
This failure by inasafe to recognize metadata based on differences in headers and footers has been noted as an issue: [Inasafe Issue](https://github.com/inasafe/inasafe/issues/3478)

## QGIS

Once the layer and its metadata  have been downloaded and modifications of the metadata has been carried out then inasafe analysis can begin.
[Inasafe documetation](http://docs.inasafe.org/en/training/socialisation/index.html) contains a detailed explanation of how to run analysis in QGIS using Inasafe.

### Plugins
There a couple of plugins that deal with metadata in QGIS. For our use case no plugin completely satisfies our needs.
[Metasearch](https://docs.qgis.org/2.6/en/docs/user_manual/plugins/plugins_metasearch.html) is a plugin that allows searching for layers registered in OOndra using the catalog url endpoint.

The plugin allows remote layers to be loaded in QGIS and then a user can run analysis using them without download the layer. Although the plugin allows fetching remote layers Inasafe has no mechanism that allows a remote metadata to be used in conjunction with a remote layer. There is a upstream ticket in Inasafe to allow this scenario. [Remote layers](https://github.com/inasafe/inasafe/issues/3475) Would enable remote layers to be fetched with their metadata and be directly usable in inasafe QGIS.

## Geosafe
Geosafe is a web service that connects to a csw endpoint and checks to see if layers have keywords assigned and then allow the user to run analysis using layers that are coming from a remote location. Geosafe is currently available at [Geosafe OOndra](http://geonode.kartoza.com/)




