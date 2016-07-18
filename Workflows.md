# AutoCAD Workflows

## Convert Polygons to Polylines

Prerequisites: AutoCAD or AutoCAD Map 3D or AutoCAD Civil 3D

1. Open DWG or DXF drawing containing polygonal AreaCAD-GIS entities.
2. Load `..\ext\autocad\lsp\acgpol2lin.lsp` VLisp file.
3. Run `ACGPOL2LIN` command to convert AreaCAD-GIS MPolygons to LWPolylines.
4. Run `SAVEAS` command to save changes to either DWG or DXF file.

## Export DWG/DXF to SHP

Prerequisites: AutoCAD Map 3D or AutoCAD Civil 3D

1. Open DWG or DXF drawing containing AreaCAD-GIS entities.
2. Load `..\ext\autocad\lsp\acgexportodt.lsp` VLisp file.
3. Run `ACGEXPORTODT` command to convert AreaCAD-GIS data to object data.
4. Run `MAPEXPORT` command to export object data to SHP file.
5. Close opened drawing file without saving it.

# Unity 3D Workflows