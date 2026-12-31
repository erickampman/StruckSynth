# Changelog

All notable changes to StruckSynth. Versions follow the git tags; the format is
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Changed

- The editor's knobs are flat: a solid cap with a pointer, and a ring in the panel's colour that
  shows the value. On Pitch, Stretch, Bell Amt, Brightness and the Expression knobs the ring fills
  from the value that does nothing, which has a small mark.
- Modes and Stretch turn in whole steps, and a click of the wheel is one step. Stretch has a tick at each.
- **Hardness turns up for a harder mallet**: 1 is now the hardest, brightest strike and 0 the
  softest, the other way up from before. Saved patches and host projects from before load sounding
  as they did; host automation of Hardness recorded before this plays inverted.
- **StruckSynth opens on a fuller sound.** Init, the default patch, is now a struck string, bright and
  wide, with a 6-second decay. It was a metal bar that thinned to a single tone within half a second.
  The defaults of Level, Spread, Hardness (0.92), Material, Decay, Damp, Strike Pos and Brightness
  follow it. Projects and saved patches keep the values they were saved with.
- **Harder mallets in 16 more factory presets**: their strikes were so soft that the upper partials
  hardly sounded, least of all when played gently.
- **Eleven quiet factory presets are louder**, by 2 to 7 dB: Wooden Crate, Tom Drum, Whale Song,
  Xylophone, Marimba, Hammered Piano, Steel Pan, Octave Organ Bell, Singing Bowl, Kalimba and
  Vibraphone. A firm note on some of them now reaches the output's soft knee.
- The output is 7.0 dB louder, so the synths play at about the same level. It was set with the old
  Init; the new one is a few dB louder. Presets and saved projects come out 7.0 dB louder too. A soft
  knee on the output rounds off a loud chord's strikes, so it never passes 0 dBFS; a single note of
  Init at velocity 100 stays below it, untouched.

### Fixed

- A ringing note keeps its level when its pitch moves (a bend, a glide or the Pitch knob). It could
  get up to 4 times louder two octaves down.
- A mode dropped by the Modes knob is cleared. It used to come back, frozen, when the count went up
  again.
- Very low, long-ringing modes could run away and break the sound. They are now stable at every
  pitch and decay.
- A numerical fault (a NaN) in the modes or the output stage now gives silence for a moment, and the
  sound starts again. It used to silence the synth until it was reloaded.
- A note that takes over a sounding voice now starts on time, whatever the buffer size, after a 5 ms
  fade of the old note, and nothing of the old note carries into it. A release that arrives during
  that fade is no longer lost. When every voice is already being taken over, the newest note wins.
- All Sound Off and a host reset fade the sound out instead of clicking, and leave nothing of the
  old note in the next one.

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
