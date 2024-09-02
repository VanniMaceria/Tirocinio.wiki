Welcome to the Tirocinio wiki!

bphindex.js is a Google Earth Engine Javascript library that contains functions for calculating and generating maps on geophysical indices such as NDVI, NDBI, etc...

## How to use it
1. First thing first, the functions are designed to work on Google Earth Engine platform, so, in order to use them, you must have a Google Earth Engine account:
   - If you don't have a Google Earth Engine account yet, please follow this [tutorial](https://developers.google.com/earth-engine/guides/access#a-role-in-a-cloud-project).
2. Once you are registered on the platform and have created your repository, you are ready to import the library.js file:
   - Go to bphindex.js file, which is placed in GEE_scripts folder;
   - Copy the raw content and paste it to a file you created in your Google Earth Engine repository.
3. Now, all is set to use the functions that the library offers:
   - In the file you are working with, import the module you created just before;
   -  Then, call the functions in the following way: <br><br>
     ```javascript
     //import of the library module
     var bphindex= require("users/your_user_name/repository_name:your_module_name");
     
     //define your region of interest...

     //how to call a function
     bphindex.generateSentinelNDVI_mean(roi, '2022-01-01', '2022-04-01', 10, true);
     ```
****

 ## Let's have a look at parameters
   
   - ```roi``` defines your area of interest, it can be a shapefile, a **Polygon** object or any other **FeatureCollection** of geometries;
   - ```startDate``` and ```endDate``` represent the **temporal bounds** within images will be selected;
   - ```cloudCover``` indicates the **maximum cloudy percentage** of the images that will be selected;
   - ```legendVisibility``` is a boolean value that specifies whether the **legend** will be **displayed** or not.

****

## Let's have a look at the functions

By taking for example `generateSentinelNDVI_mean(roi, startDate, endDate, cloudCover, legendVisibility)`, the user will be able to generate ndvi map for its region of interest.

``` javascript
exports.generateSentinelNDVI_mean = function (roi, startDate, endDate, cloudCover, legendVisibility) {
  //filtering section
  var sentinelImages = filterFromSentinel2(roi, startDate, endDate, cloudCover);
  //

  //index calculation section
  var ndviCollection = calculateNDVI(sentinelImages);
  //

  var ndviMean = ndviCollection.mean().rename('NDVI_mean');
  var ndviClipped = ndviMean.clip(roi);
  
  //class creation section
  var ndviClass = ee.Image(0)
                  .where(ndviMean.gte(-1).and(ndviMean.lte(0.1)), 1)
                  .where(ndviMean.gt(0.1).and(ndviMean.lte(0.2)), 2)
                  .where(ndviMean.gt(0.2).and(ndviMean.lte(0.3)), 3)
                  .where(ndviMean.gt(0.3).and(ndviMean.lte(0.4)), 4)
                  .where(ndviMean.gt(0.4).and(ndviMean.lte(0.5)), 5)
                  .where(ndviMean.gt(0.5).and(ndviMean.lte(0.6)), 6)
                  .where(ndviMean.gt(0.6).and(ndviMean.lte(0.7)), 7)
                  .where(ndviMean.gt(0.7).and(ndviMean.lte(0.8)), 8)
                  .where(ndviMean.gt(0.8).and(ndviMean.lte(0.9)), 9)
                  .where(ndviMean.gt(0.9).and(ndviMean.lte(1)), 10);
  //
                  
  ndviClass = ndviClass.clip(roi);
                  
  var classes = ['-1 - 0.1', '0.1 - 0.2', '0.2 - 0.3', '0.3 - 0.4', '0.4 - 0.5', '0.5 - 0.6', '0.6 - 0.7', '0.7 - 0.8', '0.8 - 0.9', '0.9 - 1'];
  var colors = ['white', '#CEE8C0', '#B9DFA5', '#AED996', '#96CE78', '#7FC45A', '#69B441', '#589636', '#2C4B1B', '#233C16'];
  
  //visualization parameters section
  var ndviMeanParams = {
    min: 1,
    max: 10,
    palette: colors 
  };
  //

  //layer visualization section
  Map.centerObject(roi);
  Map.addLayer(ndviClipped, {min: -1, max: 1, palette: ['blue', 'white', 'green']}, "S2-NDVI Mean");
  Map.addLayer(ndviClass, ndviMeanParams, "S2-NDVI Mean Classified");

  if(legendVisibility == true){
    addLegend(classes, colors);
  }
  //

  return {
    ndviClassified: ndviClass, //ndvi classificato
    ndviUnclassified: ndviClipped //ndvi non classificato
  };
};
```
1. In the `filtering section`, the function will filter the ImageCollection `"COPERNICUS/S2"` by the params the user will give in input (roi, startDate, endDate, cloudCover):
    * If you want to see the code of this function, go to `bphindex.js`;
    * `COPERNICUS/S2` is a collection of satellite images provided by the Sentinel-2 program, which is part of the European Copernicus program. This 
       program offers free and open-access data from a series of satellites dedicated to Earth observation.

       Sentinel-2 consists of two satellites (Sentinel-2A and Sentinel-2B) that provide high spatial resolution optical data. These satellites capture 
       multispectral images in various bands of the electromagnetic spectrum, allowing for the monitoring of various aspects of the Earth's surface, such 
       as vegetation, land use, water, and other environmental phenomena.

      The Sentinel-2 image collection `COPERNICUS/S2` in Google Earth Engine contains data from these satellites. It is an important source of data for 
      environmental monitoring, agriculture, natural resource management, and more.

      When working with the `COPERNICUS/S2` ImageCollection, it is possible to apply temporal, spatial, and quality filters to obtain specific datasets 
      for the area and time period of interest. These data can be used to conduct a wide range of analyses and studies on the Earth's surface.

      If you're looking more information about it, check [the official documentation page](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2#description);

2. In the `index calculation section`, the funtion `calculateNDVI(sentinelImages)` is called, and the output will be an `ImageCollection` of images where ndvi index is calculated: 
   <p align="center"><b><i>(NIR - RED) / (NIR + RED)</i></b></p>
3. Afterwards, in the `class creation section`, 10 classes are created so that values ​​falling within one class are assigned to that one;
4. Then, in the `visualization parameters section`, a dictionary object is created. It cointains informations about the first and last classes and the palette, which is a list of colors, where every element of the list represents a class;
5. In the `layer visualization section` adds the layer and the legend to the map:
    * The first parameter is an eeObject (Collection or Feature or Image or RawMapId);
    * The second parameter specifies the display parameters defined above;
    * The last parameter is the name given to the layer;
    > `Map.addLayer()` specificies more parameters, please check [documentation](https://developers.google.com/earth-engine/apidocs/map-addlayer) for more.

6. In the end, the function returns two images, the classified one and the unclassified. This is done in case the user wants to download the images or create a custom classification

**This is how all the indexes functions in bphindex.js work**

> [!WARNING]  
> The functions will not always work correctly, the choice of parameters affects operation. Among the possible errors, the most common are: "invalid time range" or "bands not available for the time range selected".

## Customize the outputs
Thanks to the return of every function, it is possible to create a new layer, based on the user's needs. Here there is an example:

```javascript
var result = bphindex.generateSentinelNDVI_mean(roi, "2022-01-01", "2022-12-31", 10);
var ndvi = result.ndviUnclassified;

var visParams = {
  min: -1,
  max: 1,
  palette: ['white', 'grey', 'black']
};

Map.addLayer(ndvi, visParams, "My layer");

```

## Get your layers
Google Earth Engine provides a very simple way to save your outputs and store them, in your Google Drive.

Here is an example:
```javascript
Export.image.toDrive({
  image: ndvi,
  description: "raster_ndvi_layer_of_my_region",
  scale: 30,
  folder: "GEE/ndvi",  //this is the folder, where your image will be stored in. If it does not exist, it will be created automatically
  region: roi,
  fileFormat: "GeoTIFF"
});
```