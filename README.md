<h1 align="center">Nemetschek Allplan 2026 - BIM Design Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Nemetschek Allplan 2026 - BIM software, building modeling, construction drawings, Windows CAD</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nemetschek Allplan 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://aminaferreira.github.io/nemetschek-allplan-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added the Attribute Manager filters for model element groups, letting you narrow properties to structural, MEP, or finish categories before editing.
* Fixed an issue where IFC 4.3 exports dropped the classification reference on walls created from smart components.
* Improved redraw performance in plan views with more than 2,000 layers by caching visibility states per viewport.
* Removed the legacy DWG export profile "AutoCAD 2007" from the Export dialog; migrate to the 2018 profile before upgrading.
* Updated the bundled Python API runtime to 3.12, which changes the signature of `allplan.geometry.BoundingBox.intersects` for custom scripts.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.2 | 2025-11-18 | Attribute Manager filters, IFC 4.3 fix, faster plan redraw |
| 2026.3.1 | 2025-10-07 | Layer cache fix, Python 3.12 runtime, DWG profile cleanup |
| 2026.3.0 | 2025-09-02 | New stair modeling tools, updated component libraries, MEP sync |
| 2026.2.4 | 2025-07-15 | Drawing derivation stability, project backup fix, license check |
| 2026.2.0 | 2025-05-27 | Attribute set revisions, 3D view export, new template set |

## Core features
​
* Model buildings in 2D and 3D with linked plan views and sections that update from one model.
* Produce coordinated construction drawings with automatic dimensioning, labeling, and layout sheets.
* Exchange models through IFC 2x3 and IFC 4.3, plus DWG and DXF for downstream drafting.
* Assign and edit element attributes through the Attribute Manager across structural, MEP, and finish categories.
* Derive quantity takeoffs and room schedules directly from the model for tendering and costing.
* Run custom workflows with the bundled Python API and the Allplan script framework.
* Manage projects with team workgroups, versioned backups, and per-viewport visibility states.
* Work across multiple monitors with docked palettes for layers, tools, and object properties.

## Migration from previous versions

Allplan 2026 changes the project file format: projects saved in 2026.0 and later use the updated NDW container and cannot be opened by Allplan 2024 or older. The legacy "AutoCAD 2007" DWG export profile was removed, so review any export presets before running batch exports. Attribute sets are now stored in the project database rather than in the user settings folder, and custom Python scripts that call `BoundingBox.intersects` need the updated arguments.

Before upgrading, back up your project folders and export a full attribute set report from the previous version. Extract the 2026 installer, run the setup on Windows 10 or 11, then use File, Import, Configuration to bring over toolbars, shortcuts, and print layouts from the previous installation. Existing projects are converted on first open; open them one at a time and confirm the conversion log before continuing.

## FAQ

### Can I open a 2026 project in Allplan 2024?

No. The 2026 project container is not backward compatible, so you need to export IFC or DWG from 2026 and import that into 2024 instead.

### Where did my saved export presets go?

Presets tied to the removed "AutoCAD 2007" DWG profile were dropped. Recreate them on the 2018 profile and save them again from the Export dialog.

### Do my Python scripts need changes?
​
Scripts calling `allplan.geometry.BoundingBox.intersects` need the updated signature, and any script reading attributes from the user settings folder must read them from the project database.

### How do I move my toolbars and print layouts to the new version?

Use File, Import, Configuration in 2026 and point it at the exported configuration file from your previous installation.

## Notes

Allplan is a registered trademark of Nemetschek SE. This page describes the Windows release of Nemetschek Allplan 2026 and is provided for reference by the vendor's release documentation. Version numbers and dates reflect published release notes.

<!-- m:11c0a6d8bf -->

