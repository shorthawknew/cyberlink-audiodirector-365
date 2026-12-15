<h1 align="center">Cyberlink Audiodirector 365 - Disc Authoring and ISO Mastering for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Cyberlink Audiodirector 365 - disc authoring suite, Blu-ray menu design, ISO mastering, multi-drive burning</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberlink Audiodirector 365 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup and Launch</h2>

<p align="center">
  <a href="https://shorthawknew.github.io/cyberlink-audiodirector-365/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added hardware-accelerated HEVC encoding to the Video Encode panel, with automatic fallback to software when no supported encoder is detected.
* Fixed a bug where chapter markers imported from a CSV file were shifted by one frame on 23.976 fps projects.
* Improved ISO mastering throughput by roughly 18 percent on multi-drive setups through parallel track writing.
* Reworked the Menu Design canvas zoom controls, so pan and zoom now persist per project instead of resetting on tab switch.
* Removed the legacy DVD-RAM authoring profile from the project wizard.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-11 | HEVC hardware encode, chapter CSV fix, faster ISO mastering |
| 2026.2 | 2026-01-27 | Menu Design zoom persistence, new project wizard layout |
| 2026.1.3 | 2025-12-09 | Blu-ray 4K profile, disc image verify pass, burn queue fixes |
| 2025.3 | 2025-10-21 | Multi-drive burn scheduler, subtitle burn-in options, UTF-8 titles |
| 2025.2.2 | 2025-08-14 | VOB preview cache, audio track ordering, installer rollback fix |

## Core features

* Author DVD, Blu-ray and AVCHD discs with custom multi-page menus and chapter navigation.
* Encode video to H.264 and HEVC with bitrate presets, two-pass mode and hardware acceleration.
* Import footage from BDMV folders, ISO files, MP4, MKV and MOV containers.
* Build and verify disc image files before writing to physical media.
* Schedule burn jobs across several connected drives with per-job priority.
* Edit title metadata, fonts and subtitle tracks directly in the Menu Design canvas.
* Save reusable project templates and menu style presets for repeat archival batches.

## Migration from previous versions

Projects saved in 2025.x continue to open, but the legacy DVD-RAM authoring profile and its preset folder are gone in 2026.x. Existing DVD-RAM jobs are imported as read-only reference projects and cannot be re-encoded. Menu style presets now live under the user profile rather than the shared application data folder, so presets shared between Windows accounts need to be re-added manually.

Before upgrading, open File > Export Settings Backup in your current build and save the archive to a local folder. After installing 2026.x, use File > Import Settings Backup to pull in burn device profiles, encoder presets and menu templates. Shared style presets must be copied into the new per-user presets directory afterward.

## FAQ

### Can I burn a project to more than one drive at the same time?

Yes. The burn queue supports several concurrent jobs, each assigned to a specific drive, with independent verify passes.

### Does the menu designer support 4K Blu-ray menus?

The 2026.1 update added a 4K Blu-ray profile that includes 3840x2160 menu backgrounds and matching button assets.

### Where are my exported ISO images stored by default?

Images are written to the output folder set in Project Settings. If it is unset, the last used folder is used instead.

### Can I re-verify an ISO after it has already been written?

Yes. Select the image in the project list and choose Verify Image to run a checksum comparison without rewriting the disc.
​
## Notes

Cyberlink Audiodirector 365 is a product name of its respective vendor. Blu-ray Disc, DVD and AVCHD are trademarks of their respective owners. Feature availability and version numbering described here refer to the releases listed above.

<!-- m:642285ca38 -->

