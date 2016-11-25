# Procedure for loading a layer with Inasafe Keywords

* Source datasets from various sources. Download them to your local machine

* Install QGIS and Inasafe.

* Activate Inasafe in QGIS

* Generate keywords using Inasafe for each dataset you have. The keywords are saved in a file named 
 ` "name_of_layer".xml`

* Generate a style for each layer you intent publishing. Save it in the same folder as the file. Ensure you save 
  the format sld

* Upload the layer using your preferred method. Geonode UI or Geonode API. If you intent to use the geonode API 
  ask for permission to gain access to the server.

* Open the metadata.xml generated above for your individual layer.

* Search for supplementary information and copy the section that starts with.
```
<inasafe_keywords/>
```

and ends with:
```
</inasafe>
```
* Navigate to geonode UI and open the layer detail. 

* Navigate to the section edit layer and choose edit metadata.

* Scroll down and find the section supplementary information.

* Paste the contents of the keywords you copied above.

* Navigate to the bottom section of the update layer page and choose a category for your layer.

* Click update to save your changes.


