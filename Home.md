Welcome to the Tirocinio wiki!

geolib.js is a Google Earth Engine Javascript library that contains functions for calculating and generating maps on geospatial indices such as NDVI, NDBI etc

## How to use it
1. First thing first, the functions are designed to work on Google Earth Engine platform, so, in order to use them, you must have a Google Earth Engine account:
   - If you don't have a Google Earth Engine account yet, please follow this [tutorial](https://developers.google.com/earth-engine/guides/access#a-role-in-a-cloud-project).
2. Once you are registered on the platform and have created your repository, you are ready to import the library.js file:
   - Go to geolib.js file, which is placed in GEE_scripts folder;
   - Copy the raw content and paste it to a file you created in your Google Earth Engine repository.
3. Now, all is set to use the functions that the library offers:
   - In the file you are working with, import the module you created just before;
   -  Then, call the functions in the following way: <br><br>
     ```javascript
     //import of the library module
     var geolib = require("users/your_user_name/repository_name:your_module_name");
     
     //define your region of interest...

     //how to call a function
     geolib.generateLandsatNDVI(roi, '2022-01-01', '2022-04-01', 10);
     geolib.generateSentinelNDVI(roi, '2022-01-01', '2022-04-01', 10);
     ```
****
## Let's have a look to the functions

By taking for example `generateSentinelNDVI(roi, startDate, endDate, cloudCover)`, the user will be able to generate ndvi map for its region of interest.

``` javascript
exports.generateSentinelNDVI = function(roi, startDate, endDate, cloudCover){
//filtering section
var S2 = ee.ImageCollection("COPERNICUS/S2")
  .filterBounds(roi)  //filtro l'ImageCollection per regione di interesse
  .filterDate(startDate, endDate) //per data
  .filter(ee.Filter.lte('CLOUDY_PIXEL_PERCENTAGE', cloudCover))
  .median()
  .clip(roi);
//end filtering section

//bands selection section
var nir = S2.select('B8');  //B8 è la banda del vicino infrarosso in Sentinel-2
var red = S2.select('B4');  //B4 è la banda del rosso in Sentinel-2
//end bands selection section

//ndvi calculation section
var ndvi = nir.subtract(red).divide(nir.add(red)).rename('NDVI');
//print(ndvi);
//end ndvi calculation section

//visualization parameters section
var ndviParams = {
  min: -1,
  max: 1, 
  palette: ['blue', 'white', 'green']
};
//end defining visualization parameters

//layer visualization section
Map.centerObject(roi);
Map.addLayer(ndvi, ndviParams, "S2-NDVI");
//end layer visualization

return ndvi;  //at the end the function returns the previously calculated band, in case the user wishes to use it
};
```
1. In the `filtering section`, the function will filter the ImageCollection `"COPERNICUS/S2"` by the params the user will give in input (roi, startDate, endDate, cloudCover):
    * `COPERNICUS/S2` is a collection of satellite images provided by the Sentinel-2 program, which is part of the European Copernicus program. This 
       program offers free and open-access data from a series of satellites dedicated to Earth observation.

       Sentinel-2 consists of two satellites (Sentinel-2A and Sentinel-2B) that provide high spatial resolution optical data. These satellites capture 
       multispectral images in various bands of the electromagnetic spectrum, allowing for the monitoring of various aspects of the Earth's surface, such 
       as vegetation, land use, water, and other environmental phenomena.

      The Sentinel-2 image collection `COPERNICUS/S2` in Google Earth Engine contains data from these satellites. It is an important source of data for 
      environmental monitoring, agriculture, natural resource management, and more.

      When working with the `COPERNICUS/S2` ImageCollection, it is possible to apply temporal, spatial, and quality filters to obtain specific datasets 
      for the area and time period of interest. These data can be used to conduct a wide range of analyses and studies on the Earth's surface.

      If you're looking more information about it, check [the official documentation page](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2#description)

2. In the `bands selection section`, bands _'B8'_ and _'B4'_ are selected from S2image, and are assigned to `nir` and `red` variables;
3. Afterwards, in the `ndvi calculation section`, the ndvi band is calculated with the following formula:
    * **_(NIR - RED) / (NIR + RED)_**
4. Then, in the `visualization parameters section`, a dictionary object is created. It cointains informations about the range of pixel values and the palette;
5. In the end, the `layer visualization section` adds the layer to the map:
    * The first parameter is an eeObject (Collection or Feature or Image or RawMapId);
    * The second parameter specifies the display parameters defined above;
    * The last parameter is the name given to the layer;
    > `Map.addLayer()` specificies more parameters, please check [documentation](https://developers.google.com/earth-engine/apidocs/map-addlayer) for more

**This is how all the functions in geolib.js work**

> [!WARNING]  
> The functions will not always work correctly, the choice of parameters affects operation. Among the possible errors, the most common are: "invalid time range" or "bands not available for the time range selected".

## Customize the outputs
Thanks to the return of the band in every function, it is possible to create a new layer, based on the user's needs. Here there is an example:

```javascript
var s2ndvi = geolib.generateSentinelNDVI(roi, '2022-01-01', '2022-04-01', 10);
var s2ndviParams = {
  min: -1,
  max: 1,
  palette: ['#A2D9A6', '#57A639', '#0A542A']  //new palette
};

Map.addLayer(s2ndvi, s2ndviParams, "New Layer");
```

## Get your layers
Google Earth Engine provides a very simple way to save your outputs and store them, in your Google Drive.

Here is an example:
```javascript
Export.image.toDrive({
  image: s2ndvi,
  description: "raster_ndvi_layer_of_my_region",
  scale: 30,
  folder: "GEE/ndvi",  //this is the folder, where your image will be stored in. If it does not exist, it will be created automatically
  region: roi,
  fileFormat: "GeoTIFF"
```