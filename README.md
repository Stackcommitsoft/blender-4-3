<h1 align="center">Blender 4 3 - 3D modeling and animation suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0891b2?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Blender 4 3 - 3D modeling, animation, rendering, sculpting, video editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Blender 4 3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Install on Windows 10/11</h2>

<p align="center">
  <a href="https://stackcommitsoft.github.io/blender-4-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added Grease Pencil v3 with new stroke modifiers, a dedicated modifiers panel, and support for layers as an object type in the Outliner.
* Improved Metal and Vulkan viewport performance, cutting shader compilation time during animated scene playback on Windows.
* Fixed EEVEE Next light leaks on thin geometry when probe resolution was raised above 64, and corrected shadow artifacts on multi-layer material stacks.
* Changed the default for auto-pack on save in the File menu so external textures loaded from relative paths are embedded into .blend files on first save.
* Updated bundled OpenColorIO to 2.4 and Cycles to the 4.3 kernel set, which lowers memory use for subdivision renders at high sample counts.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.3.2 | 2025-11-18 | Grease Pencil v3 fixes, EEVEE Next shadow patch, Vulkan viewport speedup |
| 4.3.1 | 2025-10-29 | Cycles memory reduction, auto-pack default, OpenColorIO 2.4 |
| 4.3.0 | 2025-10-15 | Grease Pencil v3 launch, EEVEE Next default, Compositor node updates |
| 4.2.4 | 2025-09-09 | Geometry Nodes fixes, FBX export regression, overlay flicker |
| 4.2.3 | 2025-08-21 | USD export stability, rigify bone collection fix, crash on save |

## Core features

* Model with polygon, NURBS, and curve tools, plus a full subdivision and bevel modifier stack.
* Sculpt with multiresolution levels, dyntopo, and brush assets stored per project.
* Animate with keyframes, drivers, and a non-linear editor that shares actions across objects.
* Render with EEVEE Next, Cycles on GPU, and Workbench for fast previews.
* Composite and color grade in the Compositor using Render Layers and Cryptomatte nodes.
* Track and solve camera motion in the Movie Clip Editor, then export the solved scene.
* Run simulation for cloth, fluids, rigid bodies, and hair inside the same scene file.
* Extend the pipeline with Python scripting and a bundled add-on repository in the Preferences window.
​
## Migration from previous versions

Scenes saved in 4.0 through 4.2 open in 4.3 with a file-version bump, and the first save writes a .blend1 backup. EEVEE Next replaced the legacy EEVEE engine, so materials using legacy shadow and bloom settings are read but those toggles are ignored until you rebuild the light setup. The Texture Node and several Cycles shader inputs were removed from the Add menu, and the old Grease Pencil object type is retired in favor of the new stroke object.

Before upgrading, open Blender 4.2 once and run File > Save As on every project you care about, or copy the whole folder to a backup drive. Then export your preferences from Edit > Preferences > Save Preferences, keep the exported file outside the Program Files install directory, and use Blender's own Preferences panel after the 4.3 install to reapply keymaps and add-ons. Add-ons that ship with 4.2 but not 4.3 must be reinstalled from the extension repository.

## FAQ
​
### Does Blender 4.3 still open scenes from 2.9x?
Yes. You can open 2.9x and 3.x .blend files directly. The file is converted to the 4.3 format in memory and the original is left untouched until you save.

### Can I have Blender 4.2 and 4.3 on the same Windows machine?
Yes. Install 4.3 into a separate folder, and point each version at its own user config path by launching with the --config flag. Shared add-on folders should be avoided.

### Are my Geometry Nodes setups from 4.2 still valid?
Most node groups load unchanged. Groups that used the removed Named Attribute node socket will now show a red link until you reconnect the attribute input to the new Attribute node.

### What GPU backend should I pick on Windows for EEVEE Next?
Vulkan is the recommended backend for most machines. If you hit driver crashes or missing shadows, switch back to OpenGL in Preferences > System > GPU Backend and restart Blender.

## Notes

Blender is a trademark of the Blender Foundation. This page describes the official release, and version numbers, filenames, and dates listed above reflect the published release history. Download the Windows build only from the official distribution page.

<!-- m:ed85b5bba2 -->
