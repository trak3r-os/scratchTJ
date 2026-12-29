<div align="center">

# ScratchTJ

**A DIY portable digital scratch turntable: Raspberry Pi 2, magnetic platter sensing, a real scratch fader and a 3D-printed case.**

[![License: GPL v2](https://img.shields.io/badge/license-GPL%20v2-blue.svg)](LICENSE)
[![Platform: Raspberry Pi 2](https://img.shields.io/badge/platform-Raspberry%20Pi%202-C51A4A?logo=raspberrypi&logoColor=white)](docs/HARDWARE.md#raspberry-pi-2-model-b)
[![Language: C](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)](software/)
[![Firmware: Arduino](https://img.shields.io/badge/firmware-Arduino%20Nano-00979D?logo=arduino&logoColor=white)](arduino_nano/)
[![CAD: OpenSCAD](https://img.shields.io/badge/CAD-OpenSCAD-F9D72C?logo=openscad&logoColor=black)](enclosure/scratchtj_stepped.scad)
[![3D printable](https://img.shields.io/badge/3D%20print-9%20parts%2C%20no%20supports-orange?logo=prusa3d&logoColor=white)](enclosure/README.md)
[![Engine: xwax](https://img.shields.io/badge/engine-xwax-555555)](http://www.xwax.co.uk/)
[![Based on SC1000](https://img.shields.io/badge/based%20on-SC1000-555555)](https://github.com/rasteri/SC1000)

**[Page](https://o3chords.com/scratchtj/)** · **[Scratch in your browser](https://o3chords.com/scratchtj/)** · **[Build it](#quick-start)** · **[Manual](docs/USAGE.md)**

[<img src="docs/images/video.jpg" alt="ScratchTJ on a table while somebody scratches (video on YouTube)" width="760">](https://www.youtube.com/watch?v=dSP_wy3YE4I)

</div>

ScratchTJ is a self-contained scratch instrument. Two decks (a beat and a
scratch sample) play from a Raspberry Pi. You scratch the sample with a
touch-sensitive metal platter and cut it with a hall-effect scratch fader. A
small colour screen with a rotary knob gives you the menus, so you never need
a monitor or a keyboard.

You can try the scratch before you build anything:
[o3chords.com/scratchtj](https://o3chords.com/scratchtj/) has a deck you move with
the mouse or a finger, over a beat.

Everything is in this repository: the audio software (C), the Arduino
firmware, the hardware test tools, and a parametric OpenSCAD enclosure with
ready-to-print STL files.

## Contents

- [Features](#features)
- [Videos](#videos)
- [Photos](#photos)
- [How it works](#how-it-works)
- [Components](#components)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Documentation](#documentation)
- [One note of a chord](#one-note-of-a-chord)
- [Credits and license](#credits-and-license)

## Features

- **Two decks**: deck 1 plays beats from `~/beats`, deck 2 plays scratch
  samples from `~/samples`; both go through the fader.
- **Magnetic platter sensing**: an MT6701 14-bit angle sensor reads a magnet on
  the platter shaft. It has no contacts and no drift, and it is silent at rest.
- **Touch-sensitive platter**: capacitive sensing through the bearing tells the
  software when your hand is on the platter, as on a real turntable.
- **Scratch fader**: an Innofader Mini Pro (hall effect, short throw) read by
  an Arduino Nano. It follows an adjustable crossfade curve (a sharp cut by
  default) or cuts like an SC1000 (adjustable open/close points, cut beats).
- **240×240 colour display + rotary knob**: live platter view with a 2-second
  waveform around the playhead, file browser, recording, and a screen saver.
- **SC1000 / SC500 platter feel out of the box**: the same `scsettings.txt`
  and the same platter defaults. Every setting can be changed live from the Config menu, and each
  one is explained on screen and in [docs/SETTINGS.md](docs/SETTINGS.md).
- **4 coloured buttons**: red switches between three modes for the other
  three. **CUE**: three cue points (tap to jump, hold to set). **SETTINGS**:
  hold a button and turn the platter to change pitch, platter speed or volume.
  **PLAY**: change file, and start / stop. Hold red to switch the deck
  SETTINGS and PLAY act on (Deck 2 at start-up).
- **Live recording** from the sound card input straight into a deck.
- **FTP access** to the beats and samples folders from any computer on your
  network.
- **Compact 3D-printed case**: 168 × 168 mm, a stepped top with flat decks,
  9 parts that print without supports and screw together with M2/M3 screws.

## Videos

The video above is the long one (5:39). There are six more, all with the prototype:

| | |
|---|---|
| [**Scratch demo**](https://www.youtube.com/watch?v=LH9r2fsUk-c), 2:56 | [**Randomize**](https://www.youtube.com/watch?v=6zyM5B6j0_E), 3:00 |
| [**Demo scratching**](https://www.youtube.com/watch?v=rufXcn8hjYE), 0:48 | [**A tour of the menus**](https://www.youtube.com/watch?v=jpz3jol8UZQ), 1:01 |
| [**The Config menu**](https://www.youtube.com/watch?v=uF4GSIXVzZU), 1:13 | [**Build tests**](https://www.youtube.com/watch?v=ob8X8q4Xurs), 0:46 |
## Photos

| | |
|---|---|
| ![Prototype, top view](docs/images/prototype_top.jpg) | ![Prototype, platter and display](docs/images/prototype_side.jpg) |
| *Prototype: platter, fader, display, knob and the four cue buttons* | *Hard disk platter on the bearing hub* |
| ![Wiring inside the case](docs/images/prototype_wiring.jpg) | ![Arduino Nano](docs/images/prototype_arduino.jpg) |
| *Inside: Pi + AudioInjector, DuPont wiring, platter axle* | *Arduino Nano reading the fader, touch and buttons* |

### The new 3D-printed case

![The printed case, put together](enclosure/images/assembly.png)

Renders of the stepped 9-part case (details and print settings in
[enclosure/README.md](enclosure/README.md)).

| | |
|---|---|
| ![Case, exploded view](enclosure/images/exploded.png) | ![Case, cross-section](enclosure/images/section.png) |
| *The nine printed parts* | *Section through the platter axle and the electronics tray* |
| ![Platter stack, exploded](enclosure/images/platter_exploded.png) | ![Platter stack, section](enclosure/images/platter_section.png) |
| *Platter stack: 626ZZ bearing, M6 bolt, top cap, magnet* | *Platter stack in section* |

## How it works

```
                      USB serial, 500 kbaud                 I2S
 ┌──────────────────┐  7-byte packets, ~kHz  ┌───────────────────────┐      ┌──────────────────┐
 │  ARDUINO NANO    │ ─────────────────────► │  RASPBERRY PI 2       │ ───► │  AudioInjector   │ ──► line out /
 │  fader      (A5) │                        │                       │      │  stereo (WM8731) │     headphones
 │  touch  (D10/12) │                        │  xwax audio engine    │ ◄─── │  line in         │ ◄── record source
 │  4 cue (A0–A3)   │                        │  platter + fader DSP  │      └──────────────────┘
 └──────────────────┘                        │  menus + display      │
                                             │                       │ ◄─── I2C ──── MT6701 angle sensor
                                             │                       │ ──── SPI ───► ST7789 display
                                             │                       │ ◄─── GPIO ─── EC11 knob + key
                                             └───────────────────────┘
```

- The **Arduino** samples the fader, the touch sensor and the cue buttons and
  sends them to the Pi as small binary packets over its USB cable.
- The **Pi** reads the platter angle directly from the MT6701 over I2C, turns
  platter movement into playback position (with a slipmat model when you let
  go), sets each deck's volume from the fader, and drives the display and
  menus.
- The **AudioInjector** sound card plays both decks and records from its input.

More detail: [docs/HARDWARE.md](docs/HARDWARE.md) and [docs/SOFTWARE.md](docs/SOFTWARE.md).

## Components

ScratchTJ is built and tested on a **Raspberry Pi 2 Model B**. Full list with
dimensions, the reason for each part, and the wiring:
[docs/HARDWARE.md](docs/HARDWARE.md).

| Part | What it does |
|------|--------------|
| Raspberry Pi 2 Model B + microSD + 5 V / 2 A supply | Runs the audio engine, menus and display |
| AudioInjector Stereo sound card (WM8731 HAT) | Audio out (RCA + headphones) and line in for recording |
| Arduino Nano (CH340 clone is fine) | Reads fader, touch sensor and cue buttons |
| MT6701 magnetic angle sensor board (I2C) | Measures platter angle, 14 bit |
| Small diametric disc magnet (Ø4 × 2 mm) | Glued to the tip of the platter bolt, read by the MT6701 |
| ST7789 1.54" 240×240 SPI display with EC11 knob and key | Screen and menu controls on one board |
| Innofader Mini Pro | Scratch fader |
| 4 panel push buttons (7 mm), blue / yellow / green / red | Mode button and cue / settings / play buttons |
| 95 mm metal platter (3.5" HDD platter) | The surface you scratch |
| 626ZZ ball bearing (6 × 19 × 6 mm), M6 pan-head bolt (25.5 mm under the head), M6 nut | Platter axle |
| 1.2 kΩ resistor and a thin wire | Capacitive touch circuit |
| M3 and M2 screws, DuPont jumper wires | Assembly |
| 9 printed parts | [The enclosure](enclosure/README.md) |

## Repository layout

```
.
├── software/        xwax-based audio engine, menus and drivers (C, builds on the Pi)
├── arduino_nano/    Arduino firmware: fader, capacitive touch, cue buttons
├── hw_test/         Stand-alone hardware tests (display, sensor, serial, Arduino)
├── enclosure/       Parametric OpenSCAD case, ready-to-print STLs, renders
│   ├── scratchtj_stepped.scad
│   ├── stl/
│   ├── images/
│   └── diagrams/
└── docs/            Hardware, installation, usage and software guides
```

## Quick start

1. **Print the case**: the nine files in [`enclosure/stl/`](enclosure/stl/).
   See [enclosure/README.md](enclosure/README.md) for print settings, screws
   and assembly order.
2. **Wire it up**: follow the pin tables in [docs/HARDWARE.md](docs/HARDWARE.md#wiring).
3. **Flash the Arduino** with [`arduino_nano/arduino_nano.ino`](arduino_nano/arduino_nano.ino)
   (needs the `CapacitiveSensor` library).
4. **Set up the Pi** (32-bit Raspberry Pi OS, I2C + SPI on, AudioInjector
   overlay) and build:

   ```bash
   git clone https://github.com/trak3r-os/scratchTJ.git ~/ScratchTJ
   cd ~/ScratchTJ/software
   make -j4
   sudo LC_ALL=en_GB.utf8 nice -n -19 ./xwax
   ```

   Step by step: [docs/INSTALLATION.md](docs/INSTALLATION.md).
5. **Add music**: put beats in `~/beats/` and scratch samples in `~/samples/`
   (WAV 16-bit stereo loads fastest), by USB stick, `scp` or FTP.
6. **Play**: [docs/USAGE.md](docs/USAGE.md) explains the controls and menus,
   and [docs/SETTINGS.md](docs/SETTINGS.md) explains every setting.

## Documentation

| Document | Contents |
|----------|----------|
| [docs/HARDWARE.md](docs/HARDWARE.md) | Every component, why it was chosen, full wiring and pin map, touch circuit |
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Raspberry Pi OS setup, sound card, build, autostart, Arduino flashing, FTP |
| [docs/USAGE.md](docs/USAGE.md) | Controls, home screen, menu tree, button modes |
| [docs/SETTINGS.md](docs/SETTINGS.md) | Every Config menu setting in plain English, SC1000 values, `scsettings.txt` and `config.cfg` keys |
| [docs/SOFTWARE.md](docs/SOFTWARE.md) | Threads, modules, serial protocol, configuration files |
| [enclosure/README.md](enclosure/README.md) | Printed parts, print settings, screw list, platter stack, assembly, editing the model |
| [hw_test/README.md](hw_test/README.md) | Hardware test programs |

<!-- o3chords: the nine notes -->
## One note of a chord

Every project at [o3chords.com](https://o3chords.com/) is a note, and three notes make a chord. ScratchTJ is the D of G major.

| Chord | | | |
|---|---|---|---|
| **C major** | **C** · [o3Chords](https://o3chords.com/)<br>a chord instrument you build | **E** · [rpi-audio](https://o3chords.com/rpi-audio/)<br>a USB audio box on a Raspberry Pi 5 | **G** · [zero-synth](https://o3chords.com/zero-synth/)<br>a synth on a Raspberry Pi Zero |
| **F major** | **F** · [track3r-os](https://o3chords.com/track3r-os/)<br>firmware for the Polyend Tracker | **A** · [o3-303](https://o3chords.com/o3-303/)<br>the Tracker as an acid bass machine | **C** · [o3-voc03er](https://o3chords.com/o3-voc03er/)<br>the Tracker as a vocoder |
| **G major** | **B** · [o3-sdk](https://o3chords.com/o3-sdk/)<br>the kit to write your own | **D** · **ScratchTJ**<br>a scratch deck you can print | **G** · [KuboShow](https://o3chords.com/kuboshow/)<br>live visuals and projection mapping |

## Credits and license

ScratchTJ is a fork of **[SC1000](https://github.com/rasteri/SC1000)** by
**the_rasteri**, the open-source portable scratch turntable, and is built on
**[xwax](http://www.xwax.co.uk/)** by Mark Hills. Neither project's work is
replaced here: ScratchTJ adapts it to a Raspberry Pi with off-the-shelf parts.

- [xwax](http://www.xwax.co.uk/), Mark Hills: digital vinyl engine
- [SC1000](https://github.com/rasteri/SC1000), the_rasteri: the instrument this is forked from
- [AudioInjector](http://www.audioinjector.net/): sound card
- [CapacitiveSensor](https://github.com/PaulStoffregen/CapacitiveSensor), Paul Badger / Paul Stoffregen: Arduino touch library

Licensed under the **GNU General Public License v2**, see [LICENSE](LICENSE).
