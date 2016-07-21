# Object Classes

Following structures represent major classes of objects used throughout AreaCAD-GIS, pertaining to urban spatially-related structures:

* **Building** - a permanent residental, commercial or utility structure.
* **Parcel** - cadastral parcel, a basic building block of national land registry.

Related documentation:

* [AreaCAD-GIS Object Model (v2.0.1)](http://www.slideshare.net/MaksimSestic/areacadgis-object-model)

## Building Class

Building class represents a permanent residental, commercial or utility structure. It's based on `AcgBuilding` type found in `ACG.Core.Objects` namespace. There are two basic object properties pertaining to Unity 3D visualization: `Geometry` (containing polygon geometry of building base) and `Height` (returning computed building height in meters).

![Creating a Building Object](https://github.com/geo-inova/acg/blob/master/doc/images/building-01.png)