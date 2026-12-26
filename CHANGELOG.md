# Changelog

All notable changes to StruckSynth. Versions follow the git tags; the format is
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Changed

- The editor's knobs are flat: a solid cap with a pointer, and a ring in the panel's colour that
  shows the value. On Pitch, Stretch, Bell Amt, Brightness and the Expression knobs the ring fills
  from the value that does nothing, which has a small mark.
- Modes and Stretch turn in whole steps, and a click of the wheel is one step. Stretch has a tick at each.

## [0.9.5] - 2026-12-24

### Fixed

- Linux: the VST3 could crash its host when its editor was opened a second time (in REAPER,
  clicking the plugin's name in the FX window does this). The CLAP and the macOS builds were not
  affected.

## [0.9.4] - 2026-12-24

### Added

- The editor's header shows the version; a build off a release's tag adds its commit.

## [0.9.3] - 2026-12-19

### Fixed

- macOS: after the editor was dragged to a display with a different scale (a Retina and a
  non-Retina screen), it kept its old look until clicked. It now redraws once the move settles.
- macOS: on a Retina display the editor could open at a quarter of its area, undoing the size
  the host gave it.

## [0.9.2] - 2026-12-08

### Added

- Sixteen factory presets, for 21 in all: Vibraphone, Xylophone, Glockenspiel, Chimes, Kalimba,
  Steel Pan, Harp Pluck, Hammered Piano, Tom Drum, Whale Song, Singing Bowl, Golden Shimmer,
  Breathy Pipe, Wooden Crate, Mono Bass Pluck and Octave Organ Bell. Hammered Piano, Singing Bowl,
  Golden Shimmer and Breathy Pipe respond to pressure or timbre (CC74).

### Changed

- Bell Amt changes the band's level as well as its decay, 3 dB per octave of decay (+2 is 6 dB
  louder at the band's centre), so the band stands out.
- Tine EP no longer has a dissonant ring in every note. The tine's second mode, about a minor
  sixth plus two octaves up and out of tune, now dies within a tenth of a second.

## [0.9.1] - 2026-11-26

### Added

- VST® 3 and, on the Mac, AUv2 in the download, beside the CLAP.

### Changed

- Help opens the help page in a window of the plugin's own, not in the web browser. Nothing is
  written to the temp folder, and on Linux no web server runs in the host any more.

## [0.9.0] - 2026-11-14

First public preview.

### Added

- Modal-synthesis instrument: each note fires a shaped strike into up to 64 tuned resonant modes.
- Mallet or noise strikes and material presets for bells, bars, tines and blocks.
- MIDI 2.0 notes taken directly, so a Pitch 7.9 note plays its exact pitch; MPE and CLAP note
  expressions too.
- CLAP plugin for Linux (x86-64) and macOS 26 or later (Apple Silicon).

VST is a registered trademark of Steinberg Media Technologies GmbH.
