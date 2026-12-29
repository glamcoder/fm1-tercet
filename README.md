# Tercet

<p align="center">
  <img src="assets/readme/banner.png" alt="Tercet" width="100%">
</p>

<p align="center">
  <b>A fork of <a href="https://github.com/ruppert/fmini-1">FMini-1</a> by Guilherme Ruppert</b>, with chord mode, USB MIDI host and Bluetooth MIDI added by Georgiy Mogelashvili.
</p>

<p align="center">
  The emulation of the classic Minimoog Model D for the M-VAVE FM-1, plus onboard effects, arpeggiator, sequencer and more.
</p>

<p align="center">
  <a href="https://tercet.glamcoder.org/emu/">🎹 Try Tercet in your browser</a> · <a href="https://tercet.glamcoder.org/editor/">🎛 Patch editor</a>
</p>

## What comes from where

| From [FMini-1](https://github.com/ruppert/fmini-1), by Guilherme Ruppert | Added in this fork, by Georgiy Mogelashvili |
| --- | --- |
| The Minimoog-style sound engine and ladder filter | [Chord mode](#3-chord-mode-fm-1) |
| The 200 factory presets | [USB MIDI host](USB_HOST.md), adapted from [Melodee](https://github.com/keremimo/melodee) |
| The effects, the sequencer and the arpeggiator | [Bluetooth LE MIDI](BLUETOOTH.md), adapted from [Optimist](https://github.com/w0ts/optimist) |
| The screens and their controls, the web installer, the editor and the emulator | A light colour scheme |

This project is maintained separately and is not an official FMini-1 release. Until version 1.0.3 it was called FMini-1 Pro. For the original, see the
[FMini-1 site](https://ruppert.github.io/fmini-1/) and [repository](https://github.com/ruppert/fmini-1).

## 1. Screenshots

<p align="center">
  <img src="assets/readme/screen-splash.png" alt="Splash screen" width="23%">
  <img src="assets/readme/screen-osc.png" alt="OSC page" width="23%">
  <img src="assets/readme/screen-mix.png" alt="MIX page" width="23%">
  <img src="assets/readme/screen-filter.png" alt="FILTER page" width="23%">
</p>

<p align="center">
  <img src="assets/readme/screen-fx.png" alt="FX page" width="23%">
  <img src="assets/readme/screen-preset.png" alt="Preset pop-up, patch 00" width="23%">
  <img src="assets/readme/screen-arp.png" alt="ARP pop-up" width="23%">
  <img src="assets/readme/screen-seq.png" alt="SEQ pop-up" width="23%">
</p>

## 2. Installation

Coming from FMini-1 Pro? See the [1.0.4 release notes](docs/release-1.0.4.md): the update keeps your presets and settings.

Official site: <https://tercet.glamcoder.org/> (with Web Installer)

Supports the new FM-1 versions (with the UC25HQ80 flash chip).

USB MIDI controllers can be plugged straight into the FM-1 (GLO > MIDI SETTINGS > USB HOST; needs external 5 V):
see [USB_HOST.md](USB_HOST.md).

Bluetooth MIDI devices (a ROLI Piano M, a phone app) can connect to it wirelessly (GLO > MIDI SETTINGS > BLUETOOTH):
see [BLUETOOTH.md](BLUETOOTH.md).

## 3. Chord mode (FM-1)

Press **HOME + ARP** in either order to enter chord mode. Hold an upper-row chord button or combination and play a key.
With no chord buttons held, a key plays an in-scale triad, or a single note in CHR. Press **HOME** to return to the previous page.
The four knobs set KEY, SCALE, VOICING and STRUM. Turn ALGORITHM clockwise for low-to-high strum or counterclockwise for
high-to-low. User presets save the chord settings, including strum direction. Enter chord mode from the panel.

The key strip matches the FM-1's F3–G5 keyboard. SEQ REC stores one note per slot, so a recorded chord
plays back as successive notes. See the [FM-1 manual](docs/manual/fm1/index.html#chord) for the controls and chord combinations.

## 4. Credits

Tercet is a fork of [FMini-1 by Guilherme Ruppert](https://github.com/ruppert/fmini-1), maintained by [Georgiy Mogelashvili (@glamcoder)](https://github.com/glamcoder). FMini-1 is based on [Felucca by Leo Kuroshita and Hügelton Instruments](https://github.com/hugelton/Felucca). See [Credits](CREDITS.md) and [Licensing](LICENSING.md).

## 5. Support

- [Support FMini-1, the original project (Guilherme Ruppert)](https://ko-fi.com/ruppert)
- [Support this fork's additions (Georgiy Mogelashvili)](https://ko-fi.com/glamcoder)

**AI disclaimer:** this project was developed with the assistance of [Claude](https://claude.ai), an AI model by Anthropic.

<p align="center"><sub>Based on <a href="https://github.com/ruppert/fmini-1">FMini-1</a> by Guilherme Ruppert and <a href="https://github.com/hugelton/Felucca">Felucca</a> by Leo Kuroshita · <a href="LICENSE">GPL-3.0-only</a></sub></p>
