# XPS Tools

> An XNALara / XPS model and pose import/export add-on for Blender 5.0+

![Blender](https://img.shields.io/badge/Blender-5.0%2B-orange)
![Version](https://img.shields.io/badge/version-2.3.4-blue)
![License](https://img.shields.io/badge/license-GPL--3.0--or--later-green)

> 中文文档：[readmeCN.md](docs/readmeCN.md)

---

## Overview

XPS Tools is a maintained fork of [johnzero7's XNALaraMesh](https://github.com/johnzero7/XNALaraMesh). The original project had not been updated for years and could no longer run on recent Blender releases. This fork keeps it working on Blender 4.4 / 5.0 and later, and fixes issues in weights, registration, and internationalization.

The add-on exchanges models, armatures, materials, textures, and pose data between Blender and XNALara / XPS.

## Features

| Category | Supported |
| --- | --- |
| Model import | `.ascii`, `.mesh`, `.xps` |
| Model export | `.ascii` (default), `.mesh`, `.xps` |
| Poses | Import / export `.pose`; convert poses to and from keyframes |
| NGFF | XPS NGFF `.obj` import / export |
| Armatures | Bone dictionary generate / rename / restore; bone connection, AutoIK, hide bones by name or weight |
| Meshes | Material and texture restoration, custom normals, UV displacement, weld duplicates, seam splitting, vertex colors |
| Other | Set a new rest pose; Simplified and Traditional Chinese UI translations |

## Compatibility

| Blender | Add-on |
| --- | --- |
| 5.0 and later | v2.2.0 or later (currently v2.3.4) |
| 4.4 | v2.1.0 |

The current add-on has passed full import/export regression tests on Blender 5.3.1.

## Installation

### From the Blender extensions platform

Open `Edit > Preferences > Get Extensions`, search for **XPS Import/Export**, install it, and enable the extension.

### Manual installation

1. Download and extract this repository.

2. Copy the `io_xnalara` folder into your Blender user extensions directory, for example on Windows:

   ```text
   %APPDATA%\Blender Foundation\Blender\5.0\extensions\user_default\io_xnalara
   ```

3. Enable **Import-Export: XPS Import/Export** in `Edit > Preferences > Add-ons`.

> The folder must be named `io_xnalara`, otherwise the add-on's relative imports will fail.

## Usage

### Where to find it

- **File menu**: `File > Import` / `File > Export`, under the `XNALara / XPS` submenu.
- **Sidebar**: press `N` in the 3D viewport and switch to the `XPS` tab. It contains the `XPS Tools`, `XPS Bones`, and `XPS Anim` panels (Object Mode only).
- **Drag and drop**: drop a `.xps` or `.ascii` file directly onto the 3D viewport or the Outliner to import it.

### Importing models

Choose a `.ascii`, `.mesh`, or `.xps` file. Common options include:

| Option | Description |
| --- | --- |
| Default Pose | Also import the default pose stored in the file |
| Mark Seams | Re-mark edges merged by the add-on as seams |
| Merge Doubles by Normal | Merge vertices sharing both position and normal |
| Join MeshParts | Join mesh parts whose names contain `nPart!` |
| Connect Bones / AutoIK | Connect bones and set up AutoIK |
| Import Normals / Vertex Colors | Import custom normals / vertex colors |
| X / Y | UV displacement |

### Exporting models

Select the meshes to export, then choose a format in the **Format** selector:

| Format | Description | Best for |
| --- | --- | --- |
| `.ascii` | Plain text, the default | Best compatibility; easy to inspect manually |
| `.mesh` | Binary without a file header | XNALara-compatible binary models |
| `.xps` | Full binary with a file header and default pose | When `.xps` header data is required |

Common export options: `Only Selected`, `Default Pose`, `Preserve Seams`, `Custom Normals`, `Vertex Colors`, `UV Displace`; a version can also be specified for `.xps`.

> The add-on keeps the **file extension consistent with the selected format**. For example, a script that passes an `.ascii` filename while selecting the `.xps` format will produce an `.xps` file, avoiding a mismatch between content and extension.

### Poses and animation

- Import / export individual `.pose` files.
- Import a set of poses as keyframes, or export the current frame range as multiple pose files.
- Use the `XPS Anim` panel together with the armature tools to adjust animation data.

## About binary `.xps` export

Early versions disabled `.xps` export because it crashed. The cause was commit `364a35b`, which removed the test-data helpers along with `mock_xps_data.buildHeader()` while the real exporter still called it, producing:

```text
AttributeError: module 'io_xnalara.mock_xps_data' has no attribute 'buildHeader'
```

The function has been restored from this repository's own git history, and `.xps` export works again.

### Technical details

- **Unverified risk**: the first uint32 of the settings block (labelled `Hash` in the code) takes different values in real files (`6`, `142`, `180`, and `233` were observed). The restored builder writes `180`, matching most samples. This importer ignores the field, but whether the original XPS application validates it is still unknown. If XPS refuses to open a generated file, please provide that file for further analysis.

## Notes and known issues

- If textures are not found near the model when importing, the add-on will report missing textures and you will need to locate them manually.
- `.xps` and `.mesh` are binary formats, so opening them in a text editor shows garbled text — this is expected.
- Compatibility of generated `.xps` files with the original XPS application has not yet been verified on real hardware; see the previous section.

## Project structure

```text
io_xnalara/
├── __init__.py                 # Add-on entry point, module registration
├── blender_manifest.toml       # Blender extension manifest
├── xps_tools.py                # Import / export operators and file menus
├── xps_panels.py               # Sidebar panels
├── xps_toolshelf.py            # Armature and pose tools
├── import_xnalara_model.py     # Model import pipeline
├── export_xnalara_model.py     # Model export pipeline
├── read_bin_xps.py             # Binary reading
├── write_bin_xps.py            # Binary writing
├── read_ascii_xps.py           # ASCII reading
├── write_ascii_xps.py          # ASCII writing
├── mock_xps_data.py            # Binary header construction (buildHeader used by the exporter)
├── xps_types.py / xps_const.py # Data structures and constants
└── translations.py             # Chinese translation dictionaries
```

## Credits

- Original author johnzero7 and the XNALaraMesh community
- Clothoid and the original XPS Tools contributors
- Current maintainer maylog (Blender 5.0+ adaptation and extension submission)
- uitcis (weight fixes)
- Licensed under GPL-3.0-or-later
