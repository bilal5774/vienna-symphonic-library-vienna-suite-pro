<h1 align="center">Vienna Symphonic Library Vienna Suite Pro - Audio Processing Plugin Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Vienna Symphonic Library Vienna Suite Pro - mixing plugins, mastering processors, convolution reverb, equalizer modules</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vienna Symphonic Library Vienna Suite Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows 10/11 Download</h2>

<p align="center">
  <a href="https://bilal5774.github.io/vienna-symphonic-library-vienna-suite-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a 32-band graphic mastering equalizer module with spectrum-match snapshots in the Vienna Suite Pro host window.
* Fixed a latency reporting bug that caused offline bounce misalignment when three or more convolution instances were chained on one bus.
* Improved convolution engine CPU usage by roughly 18 percent on large impulse responses above 96 kHz.
* Removed the legacy 32-bit VST2 wrapper; all plugins now install as VST3 and AAX.
* Updated the hybrid reverb impulse library index so newly installed .vsir files appear without restarting the host.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Graphic EQ module, latency fix, faster convolution |
| 2026.1 | 2026-01-14 | VST3 sidechain routing, preset browser search |
| 2025.6 | 2025-11-19 | AAX stability fixes, impulse library index rebuild |
| 2025.5 | 2025-10-07 | Metering scale options, reduced GUI redraw cost |
| 2025.4 | 2025-08-26 | Multiband compressor threshold linking, license repair |

## Core features

* Ships ten mixing and mastering processors in a single installer, including compressor, limiter, multiband compressor, and analyzer modules.
* Provides a convolution reverb engine that loads .vsir impulse responses at sample rates up to 192 kHz.
* Includes several equalizer modules covering clean surgical EQ, analog-style curves, and dynamic band behavior.
* Hosts all processors in a shared control window for channel-strip style operation across a mix.
* Supports VST3 and AAX plugin formats with sidechain input routing on Windows DAWs.
* Stores per-instance presets in a browsable library with search, tagging, and factory folders.
* Offers input and output metering with selectable scales and numerical peak and loudness readouts.
* Registers licenses through the Vienna Symphonic Library license manager and supports offline activation files.

## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 wrapper entirely and moves preset storage to a new per-user location under Documents. Projects saved with earlier versions that reference VST2 instances will need those instances swapped for the VST3 equivalents before they reload correctly.

Before upgrading, open the license manager and export any offline activation files you still rely on, then copy the old preset folder to a backup drive. Install 2026.2 over the existing installation, run the preset import from the plugin's Options menu, and point it at the backed-up folder. Rescan plugins in your DAW after the first launch.
​
## FAQ

### Do the convolution reverb modules share one impulse library?

Yes. All reverb instances read from the same impulse library index, so adding a .vsir file makes it available to every open plugin instance after a short rescan.

### Can I run the equalizer and compressor on the same insert chain?

Yes. The processors are separate plugins, so you can order them freely on a channel and automate each one independently in your DAW.

### How do I move my presets to a new Windows machine?

Export the preset library from the browser's Options menu, then use the import command on the new machine after activating your license there.

### Does the suite support sidechain input from a bus in VST3 hosts?

Sidechain routing is exposed on the compressor and multiband modules and works with any host that supports VST3 sidechain buses.

## Notes

Vienna Symphonic Library and Vienna Suite Pro are trademarks of Vienna Symphonic Library GmbH. Plugin formats VST3 and AAX are property of their respective owners. This page is an informational release summary and is not affiliated with or endorsed by the vendor.

<!-- m:2af1e8f994 -->

