<h1 align="center">Gaea 2 - Procedural Terrain Generation Software for Windows 10/11</h1>

<p align="center"><i>Gaea 2 is a node-based terrain creation tool that builds landscapes from scratch and simulates the natural forces that shape them. It is made for 3D environment artists, VFX studios, and game developers who need believable mountains, canyons, and coastlines without sculpting every ridge by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2b8a3e?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Gaea 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sergeypeterson.github.io/gaea-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Gaea 2

Gaea 2 is a procedural terrain generation application from QuadSpinner, the studio behind the original Gaea. Unlike sculpting tools where you push and pull a fixed mesh, it treats terrain as a graph of connected operations, so a mountain range is described by rules rather than carved vertex by vertex. Compared with general-purpose 3D suites, it is focused entirely on heightfields, which means erosion, masks, and material blending sit at the center of the interface instead of being add-ons.

The program was built for people who need to author large or repeated landscapes on a desktop Windows machine and then hand them off to other software. It reads and writes common terrain and image formats such as heightmaps, normal maps, and splat maps, so a finished terrain can move into Blender, Houdini, Maya, Unreal Engine, or Unity for shading and scattering. It typically sits between concept research and final environment assembly, and it works alongside texture painting and compositing tools rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or faster |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 capable, 4 GB VRAM | DirectX 12 capable, 8 GB VRAM |
| Storage | 20 GB free space | SSD with 50 GB free space |
| Terrain resolution | 2K heightfields | 8K heightfields on 32 GB RAM |

## What It Does

* Generates base terrain from procedural noise, gradients, and shape nodes arranged in a graph.
* Simulates hydraulic and thermal erosion to carve gullies, river channels, and sediment fans.
* Produces masks that isolate slopes, heights, flow accumulation, and curvature for selective edits.
* Blends rock, snow, sand, and vegetation materials across a terrain using layered rules.
* Renders color maps, normal maps, displacement, and splat maps for use in external engines.
* Exports heightfields and texture sets to formats consumed by game engines and DCC tools.
* Previews changes in a 3D viewport so a graph edit is visible before a full build.

## Why It's Useful

Hand-sculpting a believable mountain range takes hours, and redoing it after a layout change takes hours again. With a procedural graph, moving a single node reshapes the whole range, and the erosion pass reruns on top so the new shape still has natural drainage. That makes iteration on environment layouts far cheaper than starting from a fixed mesh.

Large terrains are awkward to handle in general 3D software because the heightfield and its masks have to stay in sync. Gaea 2 keeps them together through the build, so a slope mask you use to place snow lines will still match the geometry after you adjust erosion strength. Getting that consistency out of a manual pipeline is the part that usually eats a day.

The exported maps also save work downstream. Instead of painting normal and splat maps by hand in a separate package, the same graph that made the terrain produces the supporting textures, and the terrain, normal, and mask outputs line up pixel for pixel when they reach the engine.

## Getting Started

1. Download the Gaea 2 installer from the releases page and run it, accepting the default install path.
2. Launch Gaea 2 and choose File > New Graph to open a blank terrain graph.
3. Set the build resolution in the toolbar to 2K so early iterations stay quick, then raise it later.
4. Drag a Mountain node onto the canvas and connect it to the Build output to see your first terrain.
5. Add an Erosion node after the Mountain node and let the graph rebuild to watch valleys form.
6. Open File > Build and set the export folder, then press Build to write the heightmap and maps to disk.

## Common Tasks

**Create a mountain range with erosion.** Add a Mountain node, connect it to Build, then insert an Erosion node between them. Adjust the erosion duration and rock hardness sliders until the ridgelines look weathered, and let the graph rebuild.

**Export a heightfield for Unreal Engine.** Open the Build tab, set the output format to a 16-bit heightmap, choose the resolution, and press Build. The file lands in your export folder ready to import as a landscape heightmap.

**Mask snow onto high peaks.** Add a Height Select node set to the upper elevation band, feed it into a Snow material node, and blend that into the terrain color. The snow then follows the terrain automatically when you change the mountain shape.

**Preview a terrain in 3D before exporting.** Switch the viewport to 3D mode and orbit around the terrain. Adjust lighting direction in the viewport settings to check how the normals and material layers read under different sun angles.

## FAQ

### Can Gaea 2 open terrain files from other applications?
Yes. It imports common heightmap formats such as 16-bit TIFF, PNG, and RAW, so a terrain scanned or built elsewhere can be loaded as a starting node and then processed through the graph.

### Does Gaea 2 support tiled terrain output?
It supports splitting a large terrain into tiles at export time, which is the usual approach when a landscape is too big for a single heightmap in a game engine.

### Can I reuse a graph across multiple terrains?
A saved graph file is portable and can be reopened or duplicated, so a base mountain setup can be reused as a starting point for other scenes.

### Does Gaea 2 need an internet connection to run?
No. Terrain generation and export run locally, and an internet connection is only needed for downloading the installer and updates.

## Notes

Gaea is a product of QuadSpinner. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned here are trademarks of their respective owners.