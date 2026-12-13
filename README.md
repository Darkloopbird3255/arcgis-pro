<h1 align="center">Arcgis Pro - Desktop GIS and 3D Mapping on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Arcgis Pro - GIS software, 2D mapping, 3D scenes, spatial analysis</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arcgis Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://darkloopbird3255.github.io/arcgis-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arcgis Pro
​
ArcGIS Pro is Esri's professional desktop GIS application for Windows. It combines 2D map authoring, 3D scene visualization, and spatial analysis in a single ribbon-based interface, working with projects, geodatabases, and layer packages tied to ArcGIS Online or local data.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 2 GHz dual-core | 4+ cores, 2.5 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11, 1 GB VRAM | DirectX 12, 4 GB VRAM |
| Storage | 10 GB free space | SSD with 32 GB free space |
| Display | 1024x768 | 1920x1080 or higher |

## Recipes

### Recipe 1: Create a project from a map template

Start a new project with a ready-made map layout.
​
1. Open ArcGIS Pro and click **Map** on the start screen.
2. Name the project, choose a save location, and click **OK**.
3. In the **Catalog** pane, right-click **Folders** and choose **Add Folder Connection**.
4. Drag a shapefile or feature class onto the map to begin editing.

**Gotcha:** A project stores absolute paths by default, so moving source data breaks layers unless you use relative paths in project options.

### Recipe 2: Import a shapefile into a file geodatabase

Convert loose shapefiles into a managed geodatabase feature class.

1. In the **Catalog** pane, right-click the target file geodatabase.
2. Choose **Import** then **Feature Class(es)**.
3. Browse to the shapefile and confirm the output name.
4. Click **Run** in the Geoprocessing pane and review the messages.

**Gotcha:** Field names over 10 characters get truncated on import, and the mapping is not reversible without a manual alias step.

### Recipe 3: Build a 3D scene from a DEM

Turn elevation data into a navigable terrain scene.

1. Insert a new **Local Scene** from the **Insert** tab.
2. Drag the DEM raster into the scene as a ground layer.
3. Under **Ground**, set the elevation surface to the DEM.
4. Add a feature layer and set its **Elevation** property to **On the ground**.

**Gotcha:** A Local Scene uses a projected coordinate system, so a DEM in geographic coordinates must be reprojected first.

### Recipe 4: Run a buffer and clip analysis

Isolate features within a distance of other features.

1. Open **Analysis** then **Tools** and search for **Buffer**.
2. Set the input layer, distance, and output feature class.
3. Run the tool, then search for and run **Clip** using the buffer as the clip feature.
4. Inspect results in the **Contents** pane and open the attribute table.

**Gotcha:** Buffer distance uses the layer's coordinate system units, so a Web Mercator layer gives inaccurate distances at high latitudes.

### Recipe 5: Symbolize a layer with graduated colors

Map a numeric field across a color ramp.

1. Right-click the layer in **Contents** and choose **Symbology**.
2. Select **Graduated Colors** as the primary symbology.
3. Pick the value field and adjust the classification method and class count.
4. Click **Apply** and tune the color ramp in the **Symbology** pane.

**Gotcha:** Manual class breaks are lost if you change the field or click the reclassify button, so record breaks before switching.

### Recipe 6: Share a map as a web layer

Publish a map to ArcGIS Online for browser access.

1. Sign in to your ArcGIS organization under the **Project** tab.
2. Right-click the map in the **Catalog** pane and choose **Share As Web Layer**.
3. Set the layer name, type, and sharing level.
4. Click **Analyze**, fix any errors, then click **Publish**.

**Gotcha:** Unsupported symbology or overly dense features fail the analyze step, and the layer publishes without the problem features.

## FAQ

### How do I open a .aprx project created in an older version?

ArcGIS Pro opens projects from recent releases directly, but projects saved in a newer version than your install cannot be opened. Upgrade ArcGIS Pro or ask the author to save a copy compatible with your release.

### Can ArcGIS Pro read QGIS or GeoPackage files?

Yes, ArcGIS Pro reads GeoPackage, GeoTIFF, and many OGR-supported formats through the Catalog pane. Some QGIS-specific styling is not carried over, so resymbolize layers after import.

### Why does my 3D scene render flat terrain?

The scene needs an elevation surface assigned under the Ground layer, and the DEM must match the scene's coordinate system. Check the Ground settings before adding more layers.

### How do I export a layout to PDF at print resolution?

Open the layout, go to **Share** then **Export Layout**, choose PDF, and set resolution to 300 DPI. Confirm the page size matches the layout frame or elements get clipped.
​
## Notes

ArcGIS Pro, ArcGIS Online, and Esri are trademarks or registered trademarks of Esri in the United States and other countries. This page is an independent reference for Windows users and is not affiliated with or endorsed by Esri. Feature names and menu paths reflect recent releases.

<!-- m:46b2c8df40 -->

