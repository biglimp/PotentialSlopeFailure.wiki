This QGIS plugin presents a method using shadow casting algorithms for preliminary landslide susceptibility mapping in cohesive soils. The result outcome maps out areas prone to slope failure in cohesive soils based on three classes:
* Zone I, spontaneous landslides could occur
* Zone II, no spontaneous landslide can occur but are adjacent to a Zone I area
* Zone III, no landslides can occur.

The method is explained in detail in Lindberg et al. (2011). http://www.sciencedirect.com/science/article/pii/S0266352X11000693

Two sets of input data are required:
1. A Digital Elevation model (raster)
2. A Boolean raster where 0 = no cohesive soils and 1 = cohesive soils.

> _Both raster datasets must be of same size and extent._

Two additional settings can be made:
* Number of search directions. 
* Slope failure angle.
