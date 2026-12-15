<h1 align="center">Dragonbones Pro - 2D Skeletal Animation Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ff8c00?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Dragonbones Pro - skeletal animation, mesh deformation, inverse kinematics, timeline keyframes</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dragonbones Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://georgecoleman27.github.io/dragonbones-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release
​
* Added mesh weight painting brush with falloff profiles in the Mesh Deform panel, plus a normalize-all command for selected vertices.
* Fixed IK constraints losing their chain order after reopening projects saved in 2025.3 or earlier.
* Improved timeline scrubbing performance on rigs with more than 400 bones, roughly 3x faster playback preview.
* Removed the legacy JSON export option from the File > Export menu; use the DragonBones 6.0 export instead.
* Updated the embedded texture packer to 2.4.1, adding ETC2 compression presets and trimmed atlas output.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-02-18 | Mesh weight brush, normalized vertices, faster scrubbing |
| 2026.3 | 2026-01-09 | Bone color tags, export presets, atlas padding fix |
| 2026.2 | 2025-12-02 | Timeline onion skinning, IK easing curves, crash fix |
| 2026.1 | 2025-10-21 | New project format, layered PSD import, DPI scaling |
| 2025.4 | 2025-09-05 | Slot blend modes, keyframe copy across timelines |

## Core features

* Build 2D skeletal rigs with hierarchical bone trees, slot ordering and bone color tagging.
* Deform sprite meshes with per-vertex weight painting and multi-pass triangulation.
* Solve IK chains with configurable constraints, stiffness and easing along the timeline.
* Author animations on the timeline with keyframe copy, paste and onion skinning.
* Import layered PSD files and map layers directly to slots and bones.
* Export to DragonBones 6.0 JSON with texture atlas, plus spine-compatible and GIF previews.
* Preview animations in the editor viewport at adjustable playback speed and loop ranges.
* Work with per-monitor DPI scaling and custom layouts saved across sessions.

## Migration from previous versions

Version 2026.1 introduced the DRG project format, which replaces the older .dragon bones file as the default save target. Projects saved in 2025.4 and earlier still open, but the animation curve data is converted on first save and the older format can no longer be written. Slot blend modes added in 2025.4 and layer mappings from layered PSD imports carry over unchanged, though custom IK constraint presets stored in the old settings file must be recreated once.

Before upgrading, back up your project folder and copy the contents of `%APPDATA%\Dragonbones Pro` to a separate location. After installing 2026.4, run Tools > Import Legacy Settings to pull bone color tags, viewport layouts and export presets from the backup. Open each older project once and confirm the converted curves in the timeline before saving, then delete the backup folder once you are satisfied.

## FAQ

### Can I open projects created in Dragonbones 5.x?

Projects saved in 5.x open through a compatibility loader that converts bone hierarchy and slot data on load. Timeline curves from 5.x are mapped to the new format, but 5.x-specific constraint types are dropped and reported in the Tools > Conversion Log.

### What export formats does the DragonBones 6.0 exporter produce?

The exporter writes a JSON skeleton file, a texture atlas PNG plus atlas data file, and an optional binary variant for runtime loaders. GIF preview export is separate and available from File > Export > Preview.

### Why does my mesh look different after upgrading from 2025.4?

Version 2026.1 changed triangle winding during mesh triangulation to match runtime renderers. Rigs with hand-edited triangles may need their weights reapplied; use Mesh Deform > Normalize All and re-export.

### Can I run Dragonbones Pro without a GPU?

The editor requires a GPU with OpenGL 3.3 or later for the mesh viewport. The texture packer and export pipeline run on the CPU, so headless export jobs still work on machines without a supported GPU.

## Notes

Dragonbones Pro is a desktop authoring tool for the DragonBones runtime format. DragonBones is a trademark of its respective owner; Windows is a trademark of Microsoft Corporation. This page describes the Pro edition distributed for Windows 10 and 11.

<!-- m:9dafc84087 -->
