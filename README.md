<h1 align="center">Phase One Capture One Pro 25 - RAW Editing and Tethered Capture for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Phase One Capture One Pro 25 - RAW photo editor, tethered shooting, session workflow, color grading layers</i></p>

<p align="center"><img src="./assets/cover.png" alt="Phase One Capture One Pro 25 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://danielapatel57.github.io/phase-one-capture-one-pro-25/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added hardware-accelerated preview rendering for 100 megapixel RAW files, cutting full-resolution regeneration time on supported GPUs.
* Fixed a crash in the Import dialog when a memory card contained both .CR3 and .ARW files in the same folder tree.
* Improved color grading with expanded per-layer color balance controls and independent saturation ranges in the Color Editor.
* Added Camera Style profiles for twelve recent mirrorless bodies, matching tethered capture behavior to in-camera picture styles.
* Removed the legacy status bar histogram toggle, which is now consolidated into the Viewer toolbar dropdown.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 16.5.2 | 2026-02-18 | GPU preview acceleration, Color Editor layer ranges, camera profiles |
| 16.5.1 | 2026-01-27 | Import dialog fix, XMP sidecar sync, build performance |
| 16.5.0 | 2026-01-08 | Per-layer color balance, tether stability, lens correction updates |
| 16.4.3 | 2025-12-11 | Session catalog indexing, batch renaming fix, ICC profile handling |
| 16.4.2 | 2025-11-19 | Masks panel refresh, keyboard shortcut remap, RAW decoder update |

## Core features

* Edits RAW and TIFF files non-destructively with per-layer adjustments stored in the session or catalog.
* Captures tethered from supported cameras, with live view, focus control, and auto-naming into the current session.
* Organizes shoots as sessions or catalogs, with albums, smart albums, and keyword libraries.
* Grades color with the Color Editor, Color Balance, and separate saturation, hue, and lightness ranges per layer.
* Corrects lens distortion, chromatic aberration, and perspective using camera and lens profiles.
* Manages masks with brush, linear gradient, radial gradient, and AI-based subject and skin selection tools.
* Exports to JPEG, TIFF, PNG, PSD, and DNG with resizing, sharpening, and watermark recipes.
* Applies looks, styles, and session-level presets across a batch of selected images.

## Migration from previous versions

Capture One Pro 25 changes the settings storage location: per-user preferences and keyboard shortcuts now live under `%LOCALAPPDATA%\CaptureOne\Presets25` instead of the version 24 folder, and the session catalog schema has been updated so version 24 catalogs open in read-only mode until upgraded. Custom recipes and styles are carried over, but workspace layouts and saved brush sets must be re-imported from the old folders. The legacy JPEG 2000 export option has been dropped.

Before upgrading, back up your session and catalog folders to a separate drive, then install version 25 alongside version 24 if you need a fallback. On first launch, open Edit > Preferences > Updates and use the "Import Legacy Settings" button to pull presets, styles, and shortcuts from the version 24 folder. Catalog conversion is one-way, so keep the original catalog copy until you have verified your edits.

## FAQ
​
### Does Capture One Pro 25 still read version 24 session catalogs?

It reads them, but opens them read-only until you run the catalog upgrade prompt. Keep an untouchable backup of the original catalog before confirming the upgrade, since the conversion writes a new schema and cannot be undone.
​
### Which cameras can be tethered in version 25?

Tether support covers the current Phase One IQ line plus the supported Canon, Nikon, Sony, Fujifilm, and Leica bodies listed in the camera support page. Newer bodies are added through the Camera Style profile updates shipped in point releases.

### Can I move between sessions and a catalog without losing edits?

Yes. Edits are stored in `.cos` session files and in the catalog database with the same adjustment data model, so a session can be imported into a catalog and exported back without re-rendering. Relative paths must still resolve on the same drive letters.

### Are styles and presets from earlier versions compatible?

Styles and presets designed for version 24 load in version 25 with the same adjustment layers. If a style references the removed JPEG 2000 export settings or old workspace layouts, those entries are ignored and flagged in the Import Legacy Settings summary.

## Notes

Phase One and Capture One are trademarks of Phase One A/S. Camera and file format names such as CR3, ARW, and DNG belong to their respective owners. Version numbers and release dates listed here reflect the public release history of the Windows build.

<!-- m:f7f660e4c6 -->

