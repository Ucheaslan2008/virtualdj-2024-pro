<h1 align="center">Virtualdj 2024 Pro - DJ Mixing and Performance Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Virtualdj 2024 Pro - four deck mixing, stem separation, MIDI controller mapping, real-time effects</i></p>

<p align="center"><img src="./assets/cover.png" alt="Virtualdj 2024 Pro on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">⬇️ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://ucheaslan2008.github.io/virtualdj-2024-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-deck stem mixer with independent vocal, drum, bass and melody level faders saved inside each database entry.
* Improved audio buffer handling in the ASIO driver path, cutting loopback latency on 96 kHz interfaces by about 18 ms.
* Fixed a crash when loading MP4 files with HEVC video streams on systems without hardware decode support.
* Reworked the Effects panel so chain order can be dragged directly, with the active preset written to `effects.xml` on exit.
* Removed the legacy 32-bit controller driver install prompt from the first-run wizard.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2024.4.2 | 2025-01-22 | Stem mixer, ASIO latency fix, Effects panel drag reorder |
| 2024.4.1 | 2024-12-11 | HEVC MP4 crash fix, MIDI learn dialog, library scan speed |
| 2024.4.0 | 2024-11-05 | Four deck stem separation, new beatgrid engine, cue recall |
| 2024.3.3 | 2024-09-19 | FLAC tag import, waveform zoom, playlist export to M3U8 |
| 2024.3.2 | 2024-08-07 | Timecode drift correction, FX tail fade, VST wrapper fixes |

## Core features
​
* Mix up to four decks simultaneously with independent tempo, key lock and sync modes.
* Separate any loaded track into vocal, drum, bass and melody stems in real time.
* Apply and chain built-in effects per deck or per master output, with preset recall.
* Map MIDI controllers with the MIDI learn dialog and assign custom action scripts.
* Build and edit playlists in the Music Library panel, with M3U8 and M3U export.
* Read and write ID3, RIFF and FLAC tags, and populate beatgrid data automatically on scan.
* Drive video output for external displays alongside audio playback.
* Record sets to WAV, MP3 or FLAC with adjustable bitrate and cue markers.

## Migration from previous versions

Version 2024 moves stem data out of the shared cache folder into per-track records inside the library database, so stem gains and mute states set in 2023 builds are not carried over and must be rebuilt on first load. The settings folder also moved from `Documents\VirtualDJ\` to `%APPDATA%\VirtualDJ\`, and the old 32-bit controller driver installer is no longer included.

Back up your existing database and `settings.xml` from `Documents\VirtualDJ\` before upgrading, then run the 2024.4.2 installer. On first launch, use the prompt to import the previous database; your playlists, cue points and beatgrids transfer automatically, and controller mappings can be re-imported from the archived `mappers` folder if they are not picked up.

## FAQ

### Do I need to re-analyze my whole library after upgrading to 2024?

No. The importer reuses existing beatgrid and BPM records. Stem files are generated on demand the first time a track is loaded onto a deck with the stem mixer enabled.

### Can I run a controller mapped in a 2023 build under the new MIDI learn dialog?

Yes. Mappings are imported from the archived `mappers` folder, and the MIDI learn dialog can open and edit legacy XML definitions without conversion.

### What happens to video output settings when I switch to the new effects chain?

Video settings are stored separately from the audio effects chain, so external display assignment and resolution choices are preserved. Only effect chain order resets to the default sequence.

### Does the 2024 build still support ASIO and WASAPI exclusive mode?

Both are supported. New installs default to WASAPI shared mode, and ASIO can be selected in Audio Settings with the buffer size controls now exposed per device.

## Notes

VirtualDJ is a product and trademark of Atomix Productions. This page describes the 2024 Pro release line for Windows. Current version numbers, feature availability and licensing terms are set by Atomix Productions and should be confirmed against the vendor's own release announcements.

<!-- m:2369d58281 -->

