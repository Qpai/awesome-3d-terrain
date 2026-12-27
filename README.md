# Awesome Heightmaps & 3D Terrain [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of the best heightmap generators, 3D terrain editors, elevation/DEM datasets, file converters, game engine workflows, 3D-printable relief tools, and technical guides for game developers, 3D artists, GIS hobbyists, and makers.

> **Looking for an all-in-one browser tool?** Start with **[TerrainForge](https://www.terrainforge.net)** — a free-to-start, zero-API-key 16-bit heightmap generator and 3D terrain studio supporting real-world locations, procedural biomes, hydraulic erosion, 18 engine presets (UE5, Unity, Blender, Godot, Cities: Skylines 2), 22 local file converters, and watertight 3D-printable STL/3MF exports.

---

## Contents

- [Online Heightmap Generators & Web Studios](#online-heightmap-generators--web-studios)
- [Desktop Terrain & Procedural Software](#desktop-terrain--procedural-software)
- [Game Engine & City-Builder Workflows](#game-engine--city-builder-workflows)
- [Browser-Based File Converters & Inspectors](#browser-based-file-converters--inspectors)
- [3D Printing, CNC & Cartography Tools](#3d-printing-cnc--cartography-tools)
- [Open Elevation, LiDAR & Planetary Datasets](#open-elevation-lidar--planetary-datasets)
- [GIS, Command-Line & Open-Source Libraries](#gis-command-line--open-source-libraries)
- [Free Heightmap Packs & Starter Assets](#free-heightmap-packs--starter-assets)
- [Technical Guides & Scale Math References](#technical-guides--scale-math-references)
- [Contributing](#contributing)

---

## Online Heightmap Generators & Web Studios

- **[TerrainForge](https://www.terrainforge.net)** — Browser-based 16-bit heightmap generator and 3D terrain studio with zero API key setup. Extract real-world terrain (including Google Maps links and GPX routes), sculpt in 3D, run hydraulic erosion, generate procedural biomes or photo-to-depth reliefs, and export 16-bit PNG, RAW/R16, EXR, PBR splatmap ZIPs, or watertight STL/3MF.
  - [TerrainForge Studio](https://www.terrainforge.net/studio) — Full-screen interactive 2D/3D terrain workbench.
  - [Google Maps Heightmap Generator](https://www.terrainforge.net/google-maps-heightmap-generator) — Paste a Google Maps URL or search coordinates to pull real-world elevation.
  - [Cities: Skylines 1 & 2 Heightmap Generator](https://www.terrainforge.net/cities-skylines-heightmap-generator) — Exact 1081px (CS1) and 4096px playable + 57.3km worldmap (CS2) exports without needing a Mapbox or MapTiler token.
- [Tangram Heightmapper](https://tangrams.github.io/heightmapper/) — Lightweight open-source browser elevation viewer by Mapzen/Tangram.
- [Terrain2STL](https://jthatch.com/Terrain2STL/) — Classic web utility for generating quick STL meshes from SRTM terrain tiles.
- [TouchTerrain](https://touchterrain.geol.iastate.edu/) — Open-source web application by Iowa State University for creating 3D-printable terrain models from DEM datasets.
- [Azgaar's Fantasy Map Generator](https://azgaar.github.io/Fantasy-Map-Generator/) — Open-source procedural 2D fantasy world generator that supports heightmap import/export.

---

## Desktop Terrain & Procedural Software

- [Gaea](https://quadspinner.com/) — Node-based procedural terrain generation and erosion software widely used in VFX and game studios.
- [World Machine](https://www.world-machine.com/) — Classic procedural terrain generator with tiled world builds and erosion simulation.
- [World Creator](https://www.world-creator.com/) — Real-time GPU-powered terrain and landscape generator.
- [WorldPainter](https://www.worldpainter.net/) — Interactive map generator for Minecraft supporting custom 16-bit heightmap imports.
- [Blender](https://www.blender.org/) — Open-source 3D creation suite; pairs well with 16-bit PNG and 32-bit EXR displacement modifiers and the [BlenderGIS](https://github.com/domlysz/BlenderGIS) add-on.
- [SideFX Houdini](https://www.sidefx.com/) — Procedural 3D toolset featuring native `HeightField` SOP networks for large-scale terrain generation.
- [Wilbur](http://www.fracterra.com/wilbur.html) — Free Windows desktop utility for painting, filtering, and eroding heightfields.

---

## Game Engine & City-Builder Workflows

### Engine-Ready Presets & Scale Tools
- **[Unreal Engine 5 Heightmap Preset (TerrainForge)](https://www.terrainforge.net/presets/unreal-engine-5)** — Generates valid UE5 component resolutions (`1009`, `2017`, `4033`, `8129`) with automatic X/Y/Z-Scale calculation.
- **[Unity Terrain Preset (TerrainForge)](https://www.terrainforge.net/presets/unity-terrain)** — Exports power-of-two-plus-one (`513`–`4097`) 16-bit `.raw`/`.r16` files with explicit Little-Endian (Windows) / Big-Endian (Mac) control.
- **[Blender Displacement Preset (TerrainForge)](https://www.terrainforge.net/presets/blender-displacement)** — 16-bit PNG and OpenEXR heightmaps paired with Non-Color displacement strength math.
- **[Godot Terrain3D Preset (TerrainForge)](https://www.terrainforge.net/presets/godot-terrain3d)** — Little-endian `.r16` heightmaps formatted for the Godot Terrain3D plugin.
- **[Cities: Skylines 1 & 2 Preset (TerrainForge)](https://www.terrainforge.net/cities-skylines-heightmap-generator)** — Real-world framing locked to `14.336 km` (CS2) and `17.28 km` (CS1) with live sea-level preview.

### Engine Plugins & Official Documentation
- [Unreal Engine Landscape Technical Guide](https://dev.epicgames.com/documentation/unreal-engine/landscape-technical-guide-in-unreal-engine) — Official Epic Games reference for landscape component sizes and Z-scale calculations.
- [Unity Terrain Heightmaps Manual](https://docs.unity3d.com/Manual/terrain-Heightmaps.html) — Official Unity docs on RAW heightmap import/export and byte order.
- [TokisanGames / Terrain3D](https://github.com/TokisanGames/Terrain3D) — High-performance, editable terrain system for Godot 4.
- [Zylann / godot_heightmap_plugin](https://github.com/Zylann/godot_heightmap_plugin) — Heightmap-based terrain plugin for Godot Engine.
- [Three.js MeshStandardMaterial Displacement](https://threejs.org/docs/#api/en/materials/MeshStandardMaterial.displacementMap) — WebGL displacement map reference for browser 3D terrain.
- [Roblox Studio Terrain Documentation](https://create.roblox.com/docs/studio/terrain-editor) — Official guide for heightmap imports and stud scaling in Roblox.

---

## Browser-Based File Converters & Inspectors

All tools below run directly in the browser without uploading files to a server:

- **[TerrainForge File Tools Suite](https://www.terrainforge.net/tools)** — 22 free local browser utilities for heightmap inspection, conversion, and material map derivation:
  - **[3D Heightmap Viewer & Inspector](https://www.terrainforge.net/tools/heightmap-viewer)** — Inspect 16-bit PNG/RAW/R16 gray-level histograms and spot fake 8-bit-expanded files before importing.
  - **[PNG ↔ RAW / R16 Converter](https://www.terrainforge.net/tools/png-to-raw-r16)** — Convert between square grayscale PNG and headerless unsigned 16-bit `.raw`/`.r16` with Little/Big Endian switching and grid resizing.
  - **[GeoTIFF to 16-bit PNG Converter](https://www.terrainforge.net/tools/geotiff-to-heightmap)** — Inspect single-band DEM GeoTIFFs, handle NoData values, and export normalized 16-bit PNGs.
  - **[Heightmap to Normal Map](https://www.terrainforge.net/tools/heightmap-to-normal-map)** — Derive tangent-space normal maps with one-click OpenGL (`+Y`) vs. DirectX (`-Y`) switching.
  - **[Image / Photo to Heightmap](https://www.terrainforge.net/tools/image-to-heightmap)** — Convert photographs and artwork into 16-bit grayscale relief maps.
  - **[Terrain PBR & Splatmap Generator](https://www.terrainforge.net/tools/pbr-map-generator)** — Generate height, normal, cliff slope, flow/curvature, and ambient occlusion masks from a single heightfield.

---

## 3D Printing, CNC & Cartography Tools

- **[3D Printable Terrain STL / 3MF Generator (TerrainForge)](https://www.terrainforge.net/presets/3d-printing-stl)** — Export closed-manifold watertight `.STL`, `.OBJ`, textured `.GLB`, and multi-color AMS `.3MF` relief models with configurable plinth thickness, custom base labels, and mesh simplification.
- **[Heightmap to STL Converter (TerrainForge)](https://www.terrainforge.net/tools/heightmap-to-stl)** — Turn any local grayscale heightmap into a solid 3D-printable terrain block.
- **[Contour & Laser-Cut SVG Map Generator (TerrainForge)](https://www.terrainforge.net/contour-map-generator)** — Trace elevation isolines into editable vector `.SVG` paths, layered laser-cut ZIPs, and CAD `.DXF` contours.
- **[3D Map Poster Maker (TerrainForge)](https://www.terrainforge.net/3d-map-poster)** — Frame real-world 3D relief views into print-ready A4/A3 posters with coordinates and elevation stats.
- [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) / [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) — Open-source slicers for verifying manifold walls and multi-color height bands before printing relief models.

---

## Open Elevation, LiDAR & Planetary Datasets

- [USGS 3DEP (The National Map)](https://apps.nationalmap.gov/downloader/) — High-resolution 1m–10m public-domain LiDAR and DEM coverage across the United States.
- [OpenTopography](https://opentopography.org/) — High-resolution topography data, LiDAR point clouds, and global DEMs for research and creative use.
- [Copernicus DEM (GLO-30 / GLO-90)](https://dataspace.copernicus.eu/) — Global 30m and 90m digital surface models from the European Space Agency.
- [NASA Earthdata / SRTM](https://www.earthdata.nasa.gov/) — Global Shuttle Radar Topography Mission elevation datasets and Blue Marble imagery.
- [AWS Open Data — Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) — Global gridded elevation tiles (Terrarium & Normal formats) hosted on AWS Open Data.
- [GEBCO Bathymetry](https://www.gebco.net/) — Global ocean seafloor bathymetry and land elevation grids.
- **[World & Planetary Relief Atlas (TerrainForge)](https://www.terrainforge.net/locations/planetary)** — Ready-to-preview and downloadable 16-bit elevation grids for Earth, Moon, Mars, and Venus.

---

## GIS, Command-Line & Open-Source Libraries

- [QGIS](https://qgis.org/) — Leading free and open-source desktop GIS for reprojecting, merging, and clipping GeoTIFF/DEM rasters.
- [GDAL / OGR](https://gdal.org/) — Essential CLI and C++/Python library (`gdal_translate`, `gdalwarp`, `gdaldem`) for converting and resampling elevation rasters.
- [PDAL](https://pdal.io/) — Point Data Abstraction Library for gridding raw `.las`/`.laz` LiDAR point clouds into bare-earth DTMs.
- [geotiff.js](https://github.com/geotiffjs/geotiff.js) — Pure JavaScript parser for reading GeoTIFF elevation rasters in browser and Node.js apps.
- [Mapbox Martini](https://github.com/mapbox/martini) — Fast RTIN (Right-Triangulated Irregular Networks) mesh generation from heightmaps in JavaScript.
- [FastNoiseLite](https://github.com/Auburn/FastNoiseLite) — Portable, open-source noise generation library (Perlin, Simplex, Cellular, Fractal) across C++, C#, Rust, JS, and more.
- [TerrainErosion (Sebastian Lague)](https://github.com/SebLague/Hydraulic-Erosion) — Well-known educational implementation of particle-based hydraulic erosion in Unity/C#.

---

## Free Heightmap Packs & Starter Assets

- **[TerrainForge Free Heightmaps Gallery](https://www.terrainforge.net/free-heightmaps)** — Watermark-free 1024px grayscale heightmaps across 13 landscape archetypes (island, alpine, canyon, fjord, volcano, desert, river, and more) plus flat starter grids, downloadable with no sign-up.
- [Poly Haven](https://polyhaven.com/) — CC0 PBR ground textures and HDRIs to pair with terrain splatmaps.
- [ambientCG](https://ambientcg.com/) — Free CC0 rock, grass, snow, and sand PBR materials for terrain auto-materials.

---

## Technical Guides & Scale Math References

- **[16-Bit vs. 8-Bit Heightmaps Explained](https://www.terrainforge.net/blog/16-bit-vs-8-bit-heightmaps)** — Why 8-bit heightmaps cause terracing artifacts and how 65,536-level 16-bit encoding solves it.
- **[Unreal Engine 5 Landscape Z-Scale Math](https://www.terrainforge.net/blog/unreal-engine-5-landscape-z-scale-math)** — Exact formula and examples for avoiding spiky or flattened landscapes in UE5.
- **[Unity RAW Heightmap Import Checklist](https://www.terrainforge.net/blog/unity-raw-heightmap-checklist)** — Power-of-two-plus-one grids, byte order (Windows LE vs. Mac BE), and common pitfalls.
- **[Cities: Skylines 2 4096px Heightmap Guide](https://www.terrainforge.net/blog/cities-skylines-2-4096-heightmap-guide)** — Playable area vs. outer worldmap setup and shoreline tips.
- **[OpenGL (+Y) vs. DirectX (-Y) Normal Map Direction](https://www.terrainforge.net/blog/normal-map-direction)** — Which green-channel convention Unreal, Unity, Blender, and Godot expect.
- **[3D Printing a Terrain Relief Model](https://www.terrainforge.net/blog/printing-a-terrain-relief)** — Choosing vertical exaggeration, plinth thickness, and mesh density for clean prints.
- [Red Blob Games — Making Maps with Noise Functions](https://www.redblobgames.com/maps/terrain-from-noise/) — Classic interactive guide to FBM noise, elevation redistribution, and island masks.
- [Inigo Quilez — Domain Warping](https://iquilezles.org/articles/warp/) — Foundational article on warping procedural noise for natural ridgelines.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add useful open-source terrain libraries, public LiDAR portals, game engine plugins, or reference articles.

Please make sure every entry includes:
- A direct link to the project or documentation
- A concise, neutral one-line description of what it does
- Proper placement in the relevant category

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc0.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this list.
