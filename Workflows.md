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

## Open Template Unity Project

1. Build the `ACG.sln` solution using Visual Studio.
2. Find template Unity project's assets folder at `..\ext\unity-project\Assets`.
3. Copy all files from solution's `..\bin` folder to Unity project's `..\Assets` folder, except `ACG.Core.Tests.dll`.
4. Open template Unity project found at `..\ext\unity-project` folder using Unity 3D.

## Import Unity Assets From Repository

1. Build the `ACG.sln` solution using Visual Studio.
2. Create new Unity 3D project.
3. Find project's `..\Assets` folder on disk (commonly found under MyDocuments).
4. Copy all files from solution's `..\bin` folder to Unity project's `..\Assets` folder, except `ACG.Plugins.Unity.dll` and `ACG.Core.Tests.dll`.
5. Copy all files from solution's `..\src\ACG.Plugins.Unity` folder to Unity project's `..\Assets` folder.