<h1 align="center">Spitfire Audio Albion Neo - Cinematic Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-e11d48?style=flat" alt="Release 2026"></p>

<p align="center"><i>Spitfire Audio Albion Neo - film scoring library, orchestral strings, brass and woodwinds, sample library</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Albion Neo on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Windows Setup Button</h2>
​
<p align="center">
  <a href="https://jagdish-solutions975.github.io/spitfire-audio-albion-neo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a dedicated Articulation Switcher panel that recalls legato, spiccato and con sordino layers without reloading the patch.
* Fixed a memory leak in the Kontakt instrument host that caused dropouts after roughly 40 minutes of playback on 16 GB systems.
* Improved load times for the Albion Neo Strings folder by rebuilding the sample map index, cutting cold loads by about 30 percent.
* Updated the bundled Spitfire Audio App to version 3.4.7, which repairs resumable downloads over unstable connections.
* Removed the legacy 32-bit VST2 wrapper so the library loads only as VST3 or AAX on 64-bit hosts.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Articulation Switcher panel, faster string loads, host memory leak fixed |
| 2026.1 | 2026-01-09 | Brass legato rework, installer download resume, VST2 wrapper retired |
| 2025.4 | 2025-10-22 | New woodwind flautando layer, 24-bit sample refresh, patch browser sorting |
| 2025.3 | 2025-07-15 | Con sordino strings added, reverb impulse preset update, GPU frame pacing |
| 2025.2 | 2025-04-03 | Mic mix presets, Kontakt host update, fixed missing close mic samples |

## Core features

* Layers cinematic strings, brass and woodwinds into a single combined template.
* Ships with close, tree, ambient and outrigger mic positions for each section.
* Includes legato, spiccato, con sordino and flautando articulations across the ensemble.
* Runs inside Kontakt and supports VST3 and AAX plugin formats on 64-bit hosts.
* Streams samples from disk so large patches load without full memory residency.
* Provides mic mix presets for quick balancing between orchestral sections.
* Supports MIDI CC mapping for dynamics, expression and articulation switching.
* Installs through the Spitfire Audio App with resumable library downloads.

## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 wrapper and moves patch metadata into a new library database under `C:\ProgramData\Spitfire Audio\Albion Neo\`. Existing projects that reference the VST2 plugin will reopen with the VST3 build instead, and any custom mic mix saved in the old `.spmix` format is read only after conversion. If you rely on saved articulation maps, export them before upgrading because the old maps are not carried over automatically.

To upgrade, open the Spitfire Audio App, switch to the Albion Neo entry and choose Update, letting it rebuild the sample map index after download. Before you start, copy your `Documents\Spitfire Audio\Albion Neo` presets folder to a backup location, then reimport the mixes and articulation maps from it once the new version launches. Keep the previous installer until your first session loads cleanly.

## FAQ

### Can I keep the previous version installed alongside 2026.2?

Yes, but the Spitfire Audio App manages one active library path per drive, so install the older build to a separate folder if you need both while you migrate sessions.
​
### Where does the Articulation Switcher store its key assignments?

Assignments live in `Documents\Spitfire Audio\Albion Neo\switcher.xml` and load per project, so copying that file carries your mappings to another machine.

### Does the new sample map index need to be rebuilt after every update?

Only after a major release such as 2026.2. Minor updates reuse the existing index, and a rebuild can be triggered manually from the library settings panel.

### Will my saved mic mixes still open in the new brass patches?

Mixes saved from 2025.4 onward load directly. Older mixes are converted on first open, and the original file stays untouched in the presets folder.

## Notes

Spitfire Audio, Albion Neo and Kontakt are trademarks of their respective owners. This page documents release history for the Windows build and is not affiliated with or endorsed by Spitfire Audio. Version numbers and dates reflect published updates.

<!-- m:591e0e5c8e -->

