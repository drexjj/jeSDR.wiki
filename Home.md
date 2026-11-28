<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/jesdr-logo-dark-600.png">
  <img src="images/jesdr-logo-600.png" alt="jeSDR" width="360">
</picture></p>

# jeSDR wiki

jeSDR turns an **sBitx** HF transceiver into a network transceiver with its
own touch-friendly screen. It runs on the radio's Raspberry Pi 4 or Pi 5, drives the
hardware, and serves the radio to SDR, logging and digital-mode programs on
your network: TCI, HPSDR Protocol 1 and Hamlib. FT8/FT4/FT2, JS8 (with JS8Call), JTTY, RTTY, PSK,
a CW decoder with macros, FreeDV RADE V1, a voice keyer, DX cluster spots and
a logbook are built in.

Project website: **[www.jeSDR.com](https://www.jeSDR.com)**.

![The jeSDR main screen](images/main-desktop.png)

This wiki explains every screen and setting and how to use them. jeSDR is
closed source; downloads are on the
[releases page](https://github.com/drexjj/jeSDR/releases).

## Getting started

1. [Install jeSDR](Installing-and-updating) from the SD card image, the
   one-line installer or the package.
2. Open the radio's screen, or `https://<radio>:8443/` from any browser on
   your network.
3. Set your call sign and grid: **More → Station** ([Station and logbook](Station-logbook-and-country-file)).
4. Pick your country's transmit band plan: **More → Band plan** ([Band plan](Band-plan)).
5. Before the first transmission into an antenna, run the
   [PA power calibration](PA-power-and-calibration) into a dummy load.

## Using the radio

- [The main screen](The-main-screen): header, scope and waterfall, control
  strip, band and mode, volume
- [Quick page](Quick-page): your own shortcuts
- [Receive](Receive): gain, auto IF gain, filters, noise reduction, squelch
- [Transmit](Transmit): drive, mic, compressor, PTT, tune, SWR protection, a
  browser microphone, CTCSS
- [Band plan](Band-plan): country transmit limits and US privilege ribbons
- [Equalizer](Equalizer): receive and transmit equalizers
- [CW, voice keyer and recordings](CW-voice-keyer-and-recordings)
- [Digital modes](Digital-modes): FT8, FT4, FT2, JS8, JTTY, RTTY, PSK, RADE
- [Tuning, knobs and MIDI](Tuning-knobs-and-MIDI)
- [Display and themes](Display-and-themes)

## Station and connections

- [Station, logbook, country file and GPS](Station-logbook-and-country-file)
- [Headset and USB audio](Headset-and-USB-audio): a USB headset or sound
  card as headphones and microphone
- [Clock and band conditions](Clock-and-band-conditions): network time, the
  RTC, solar flux, K index and MUF
- [Connecting other programs](Connecting-other-programs): WSJT-X, SDROxide,
  GridTracker, loggers, audio routing, network servers
- [PA power and calibration](PA-power-and-calibration)
- [Diagnostics](Diagnostics)
- [Power, backup, shut down and About](Power-backup-shutdown-and-about)

## Reference

- [All settings A–Z](All-settings)
- [Console commands](Console-commands)
- [Managing the jeSDR service](Managing-the-jeSDR-service): stop, start,
  restart, start at boot, status and logs from a terminal
- [Safety](Safety-and-limitations) and limitations
- [Troubleshooting](Troubleshooting)

## How settings work

Every setting lives on the radio, so the touchscreen, a laptop and a phone
all see the same values; a change in one browser shows in all of them at
once. Open **More** (bottom right) for the settings menu. Each setting has a
plain name, a line of help and a ☆ that adds it to the [Quick page](Quick-page).
**Search** at the top of the menu finds a setting by name, help text or
common words ("swr", "volume", "power").

![Searching the settings](images/settings-search.png)

Each setting also has a console name (shown in the tables on these pages),
which you can type on the [console](Console-commands), e.g. `WPM 20`.

---

jeSDR is Copyright © 2026 J. Kujawa, W9JES. It is an independent project,
built to run on sBitx hardware, and is not affiliated with or endorsed by the
makers of the sBitx.
