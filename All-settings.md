# All settings A–Z

Every setting by its console name, with the menu page it is on. Type
`<NAME> <value>` on the [console](Console-commands) to set one.

| Console name | Setting | Menu page | Default | Values |
|---|---|---|---|---|
| `ADIF_UDP` | ADIF over UDP | [Logging programs](Connecting-other-programs) | (empty) | text |
| `AGC` | AGC | [Receive](Receive) | SLOW | OFF, SLOW, MED, FAST |
| `ANF` | Auto notch | [Receive](Receive) | OFF | ON, OFF |
| `APF` | CW peak filter | [CW](CW-voice-keyer-and-recordings) | OFF | ON, OFF |
| `ATT` | Attenuator | [Receive](Receive) | OFF | OFF, 6, 12, 18 |
| `AUDIO` | Volume | [Receive](Receive) | 20 | 0–100 |
| `BATT` | Battery protection | [Power & battery](Power-backup-shutdown-and-about) | OFF | OFF, LIFEPO4, AGM |
| `BATT_SHUT` | Shut down when flat | [Power & battery](Power-backup-shutdown-and-about) | OFF | ON, OFF |
| `BFO` | Birdie shift | [Calibration](PA-power-and-calibration) | 0 | -3000–3000 |
| `BIRDIE_AUTO` | Birdie reduction | [Calibration](PA-power-and-calibration), [Diagnostics](Diagnostics#birdie-reduction) | ON | ON, OFF |
| `BIRDIES` | (each band's birdie shift) | set by the [birdie reduction](Diagnostics#birdie-reduction) | (empty) | e.g. `40m:+1200 20m:-600` |
| `BRIDGE` | SWR bridge | [Calibration](PA-power-and-calibration) | 100 | 25–400 |
| `BW` | Filter width | [Receive](Receive) | per mode | 50–5000 |
| `CESSB` | CESSB | [Transmit](Transmit) | OFF | ON, OFF |
| `CLUSTER` | Cluster connection | [Station](Station-logbook-and-country-file) | OFF | ON, OFF |
| `CLUSTER_AGE` | Spot age | [Station](Station-logbook-and-country-file) | 30 | 5–120 |
| `CLUSTER_HOST` | Cluster node address | [Station](Station-logbook-and-country-file) | ve7cc.net:23 | text |
| `COMP` | Compressor | [Transmit](Transmit) | 0 | 0–10 |
| `CONSOLE` | Console | [Network](Connecting-other-programs) | ON | ON, OFF |
| `CTCSS_RX` | CTCSS receive | [Receive](Receive) | OFF | OFF or one of the 38 standard tones (67.0–250.3 Hz) |
| `CTCSS_TX` | CTCSS transmit | [Transmit](Transmit) | OFF | OFF or one of the 38 standard tones (67.0–250.3 Hz) |
| `CW_DELAY` | Break-in delay | [CW](CW-voice-keyer-and-recordings) | 300 | 50–3000 |
| `CW_INPUT` | Key type | [CW](CW-voice-keyer-and-recordings) | STRAIGHT | STRAIGHT, IAMBIC, IAMBICB, ULTIMAT, BUG |
| `CWAUTOSP` | Autospace | [CW](CW-voice-keyer-and-recordings) | OFF | ON, OFF |
| `CWDEC` | CW decoder | [CW](CW-voice-keyer-and-recordings) | ON | ON, OFF |
| `CWLSPACE` | Letter space | [CW](CW-voice-keyer-and-recordings) | 3 | 3–9 |
| `CWM1` | Macro 1 | [CW](CW-voice-keyer-and-recordings) | CQ\|CQ CQ CQ DE {MYCALL} {MYCALL} K | text |
| `CWM2` | Macro 2 | [CW](CW-voice-keyer-and-recordings) | ANS\|{CALL} DE {MYCALL} {MYCALL} K | text |
| `CWM3` | Macro 3 | [CW](CW-voice-keyer-and-recordings) | RPT\|{CALL} TU UR {RST} {RST} 73 DE {MYCALL} K | text |
| `CWM4` | Macro 4 | [CW](CW-voice-keyer-and-recordings) | TU\|{CALL} TU 73 DE {MYCALL} SK | text |
| `CWM5` | Macro 5 | [CW](CW-voice-keyer-and-recordings) | QRZ\|QRZ? DE {MYCALL} K | text |
| `CWM6` | Macro 6 | [CW](CW-voice-keyer-and-recordings) | AGN\|AGN? K | text |
| `CWM7` | Macro 7 | [CW](CW-voice-keyer-and-recordings) | GRID\|{CALL} GRID {MYGRID} {MYGRID} K | text |
| `CWM8` | Macro 8 | [CW](CW-voice-keyer-and-recordings) | MYCALL\|{MYCALL} | text |
| `CWRATIO` | Dash length | [CW](CW-voice-keyer-and-recordings) | 3.0 | 2.5, 2.7, 3.0, 3.3, 3.5, 4.0, 4.5 |
| `CWREV` | Reverse paddles | [CW](CW-voice-keyer-and-recordings) | OFF | ON, OFF |
| `CWWEIGHT` | Weight | [CW](CW-voice-keyer-and-recordings) | 50 | 25–75 |
| `CWWSPACE` | Word space | [CW](CW-voice-keyer-and-recordings) | 7 | 5–21 |
| `DRIVE` | Drive | [Transmit](Transmit) | 40 | 1–100 |
| `ePTT` | External PTT | [Transmit](Transmit) | OFF | ON, OFF |
| `FDVR` | FreeDV Reporter | [FT8 and digital](Digital-modes#freedv-reporter) | OFF | ON, OFF |
| `FDVR_HOST` | Reporter server | [FT8 and digital](Digital-modes#freedv-reporter) | qso.freedv.org | text |
| `FDVR_MSG` | Reporter message | [FT8 and digital](Digital-modes#freedv-reporter) | (empty) | text |
| `FOLLOW` | Speaker follows TCI | [Network](Connecting-other-programs) | ON | ON, OFF |
| `FT8_AUTO` | FT8 automation | [FT8 and digital](Digital-modes) | ANS | OFF, ANS, CQRESP |
| `FT8_CQ` | CQ word | [FT8 and digital](Digital-modes) | (empty) | text |
| `FT8_CQEVERY` | CQ every | [FT8 and digital](Digital-modes) | 1 | 1–4 |
| `FT8_PREFER` | Hunt prefers | [FT8 and digital](Digital-modes) | (empty) | text |
| `FT8_RECENT` | Worked recently | [FT8 and digital](Digital-modes) | 24 | 0–720 |
| `FT8_SKIP` | Hunt skips | [FT8 and digital](Digital-modes) | BAND | NONE, BAND, ANY |
| `FT8_TXF` | FT8/FT4/FT2 TX audio | [FT8 and digital](Digital-modes) | 1500 | 200–3000 |
| `FT8_WDOG` | TX watchdog | [FT8 and digital](Digital-modes) | 10 | 0–60 |
| `FTXLOCK` | Lock tuning in FT modes | [FT8 and digital](Digital-modes) | ON | ON, OFF |
| `GPS` | GPS receiver | [GPS](Station-logbook-and-country-file) | ON | ON, OFF |
| `GPS_DELAY` | GPS delay | [GPS](Station-logbook-and-country-file) | 100 | 0–1000 |
| `GPS_GRID` | Grid from GPS | [GPS](Station-logbook-and-country-file) | OFF | AUTO, OFF |
| `GPS_HOST` | gpsd address | [GPS](Station-logbook-and-country-file) | 127.0.0.1:2947 | text |
| `GPS_TIME` | Set the clock from GPS | [GPS](Station-logbook-and-country-file) | AUTO | AUTO, OFF |
| `HAMLIB` | Hamlib (rigctld) | [Network](Connecting-other-programs) | ON | ON, OFF |
| `HIGHCUT` | High cut | [Receive](Receive) | per mode | 50–5000 |
| `HPSDR` | HPSDR server | [Network](Connecting-other-programs) | ON | ON, OFF |
| `HPSDR_IQINV` | HPSDR swap I/Q | [Network](Connecting-other-programs) | OFF | ON, OFF |
| `HPSDR_LNA` | HPSDR LNA to IF gain | [Network](Connecting-other-programs) | OFF | ON, OFF |
| `HSMIC` | Microphone (headset) | [Headset & USB audio](Headset-and-USB-audio) | OFF | OFF or a PipeWire input |
| `HSMICGAIN` | Headset mic gain | [Headset & USB audio](Headset-and-USB-audio) | 0 | −20–30 dB |
| `IF` | IF gain | [Receive](Receive) | 60 | 0–100 |
| `IFAUTO` | Auto IF gain | [Receive](Receive) | OFF | ON, OFF |
| `JS8_API` | JS8Call API | [FT8 and digital](Digital-modes#js8) | 127.0.0.1:2442 | text |
| `JS8_STALE` | JS8 entries kept | [FT8 and digital](Digital-modes#js8) | 30 | 0–1440 |
| `JS8_TXF` | JS8 offset | [FT8 and digital](Digital-modes#js8) | 1500 | 100–2900 |
| `JTTY_TXF` | JTTY TX audio | [FT8 and digital](Digital-modes) | 1500 | 200–3000 |
| `KEYER` | Keyer | [CW](CW-voice-keyer-and-recordings) | AUTO | AUTO, ON, OFF |
| `KNOBS` | Knobs | [Tuning and knobs](Tuning-knobs-and-MIDI) | AUTO | AUTO, LOCAL, MIDI |
| `LICENSE` | US license class | [Band plan](Band-plan) | OFF | OFF, NOVICE, TECHNICIAN, GENERAL, ADVANCED, EXTRA |
| `LOCALPTT` | Mic PTT | [Transmit](Transmit) | ON | ON, OFF |
| `LOWCUT` | Low cut | [Receive](Receive) | per mode | 0–4900 |
| `MIC` | Mic gain | [Transmit](Transmit) | 30 | 0–50 |
| `MIDI` | MIDI | [Tuning and knobs](Tuning-knobs-and-MIDI) | ON | ON, OFF |
| `MODEQRG` | Tune to mode frequency | [FT8 and digital](Digital-modes) | ON | ON, OFF |
| `MYCALL` | My call sign | [Station](Station-logbook-and-country-file) | (empty) | text |
| `MYGRID` | My grid | [Station](Station-logbook-and-country-file) | (empty) | text |
| `NB` | Noise blanker | [Receive](Receive) | 0 | 0–10 |
| `NR` | Noise reduction | [Receive](Receive) | 0 | 0–10 |
| `NRMODE` | Noise reduction type | [Receive](Receive) | SPEC | SPEC, LMS |
| `NTP_SERVER` | Network time server | [Clock & conditions](Clock-and-band-conditions) | pool.ntp.org | text |
| `PA_MODEL` | sBitx board | [Calibration](PA-power-and-calibration) | V3 | DE, V2, V3 |
| `PHONES` | Headphones | [Headset & USB audio](Headset-and-USB-audio) | OFF | OFF or a PipeWire output |
| `PHONESLVL` | Headphone level | [Headset & USB audio](Headset-and-USB-audio) | 0 | −20–20 dB |
| `PHONESSPK` | Speaker with headphones | [Headset & USB audio](Headset-and-USB-audio) | OFF | ON, OFF |
| `PITCH` | Pitch | [CW](CW-voice-keyer-and-recordings) | 700 | 100–3000 |
| `PRE` | Preamp | [Receive](Receive) | OFF | OFF, 6, 12 |
| `PSK_AFC` | PSK AFC | [RTTY and PSK](Digital-modes) | ON | ON, OFF |
| `PSK_MODE` | PSK speed | [RTTY and PSK](Digital-modes) | BPSK31 | BPSK31, BPSK63, BPSK125 |
| `PSK_SQL` | PSK squelch | [RTTY and PSK](Digital-modes) | 30 | 0–100 |
| `PSK_TXF` | PSK center | [RTTY and PSK](Digital-modes) | 1000 | 200–2900 |
| `RADESB` | RADE sideband | [Digital modes](Digital-modes) | USB | USB, LSB, AUTO |
| `RTM1` | Macro 1 | [RTTY and PSK](Digital-modes) | CQ\|CQ CQ CQ DE {MYCALL} {MYCALL} {MYCALL} K | text |
| `RTM2` | Macro 2 | [RTTY and PSK](Digital-modes) | ANS\|{CALL} {CALL} DE {MYCALL} {MYCALL} K | text |
| `RTM3` | Macro 3 | [RTTY and PSK](Digital-modes) | RPT\|{CALL} DE {MYCALL} UR {RST} {RST} {MYGRID} {MYGRID} {CALL} DE {MYCALL} K | text |
| `RTM4` | Macro 4 | [RTTY and PSK](Digital-modes) | TU\|{CALL} TU 73 DE {MYCALL} SK | text |
| `RTM5` | Macro 5 | [RTTY and PSK](Digital-modes) | QRZ\|QRZ? DE {MYCALL} K | text |
| `RTM6` | Macro 6 | [RTTY and PSK](Digital-modes) | AGN\|AGN AGN K | text |
| `RTM7` | Macro 7 | [RTTY and PSK](Digital-modes) | TEST\|CQ TEST {MYCALL} {MYCALL} | text |
| `RTM8` | Macro 8 | [RTTY and PSK](Digital-modes) | EXCH\|{CALL} {RST} {RST} {MYGRID} | text |
| `RTTY_BAUD` | RTTY speed | [RTTY and PSK](Digital-modes) | 45.45 | 45.45, 50, 75, 100 |
| `RTTY_REV` | RTTY reverse | [RTTY and PSK](Digital-modes) | OFF | ON, OFF |
| `RTTY_SHIFT` | RTTY shift | [RTTY and PSK](Digital-modes) | 170 | 170, 200, 425, 850 |
| `RTTY_SQL` | RTTY squelch | [RTTY and PSK](Digital-modes) | 30 | 0–100 |
| `RTTY_TXF` | RTTY center | [RTTY and PSK](Digital-modes) | 1500 | 200–2900 |
| `RTTY_USOS` | Unshift on space | [RTTY and PSK](Digital-modes) | ON | ON, OFF |
| `RXEQ` | Receive EQ | [Equalizer](Equalizer) | OFF | ON, OFF |
| `RXEQ1` | RX band 1 | [Equalizer](Equalizer) | 0 | -12–12 |
| `RXEQ2` | RX band 2 | [Equalizer](Equalizer) | 0 | -12–12 |
| `RXEQ3` | RX band 3 | [Equalizer](Equalizer) | 0 | -12–12 |
| `RXEQ4` | RX band 4 | [Equalizer](Equalizer) | 0 | -12–12 |
| `RXEQ5` | RX band 5 | [Equalizer](Equalizer) | 0 | -12–12 |
| `SAVER` | Battery saver | [Power & battery](Power-backup-shutdown-and-about) | AUTO | OFF, ON, AUTO |
| `SCANPTS` | SWR scan points | [Transmit](Transmit) | 41 | 5–201 |
| `SCANPWR` | SWR scan drive | [Transmit](Transmit) | 10 | 1–100 |
| `SIDETONE` | Sidetone | [CW](CW-voice-keyer-and-recordings), [FT8](Digital-modes) | 25 | 0–100 |
| `SMCAL10M` | 10 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL12M` | 12 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL15M` | 15 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL17M` | 17 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL20M` | 20 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL30M` | 30 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL40M` | 40 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL60M` | 60 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SMCAL80M` | 80 m | [Calibration](PA-power-and-calibration) | 0 | -200–200 |
| `SOLAR` | Band conditions | [Clock & conditions](Clock-and-band-conditions) | ON | ON, OFF |
| `SQL` | Squelch | [Receive](Receive) | 0 | 0–20 |
| `STEP` | Tuning step | [Tuning and knobs](Tuning-knobs-and-MIDI) | 100H | 10H, 100H, 500H, 1K, 10K |
| `TCI` | TCI server | [Network](Connecting-other-programs) | ON | ON, OFF |
| `TCI_IQINV` | TCI swap I/Q | [Network](Connecting-other-programs) | OFF | ON, OFF |
| `TCI_PORT` | TCI port | [Network](Connecting-other-programs) | 50001 | 1–65535 |
| `TCI_TXLEVEL` | TCI TX level | [Network](Connecting-other-programs) | 100 | 1–200 |
| `TNDUR` | Tune time | [Transmit](Transmit) | 5 | 2–30 |
| `TNPWR` | Tune power | [Transmit](Transmit) | 20 | 1–100 |
| `TOT` | Transmit timeout | [Power & battery](Power-backup-shutdown-and-about) | 10 | 0–30 |
| `TTDUR` | Two-tone time | [Transmit](Transmit) | 30 | 5–120 |
| `TUNEKNOB` | Tuning knob | [Tuning and knobs](Tuning-knobs-and-MIDI) | ON | ON, OFF |
| `TXEDGES` | Custom ranges | [Band plan](Band-plan) | (empty) | text |
| `TXEQ` | Transmit EQ | [Equalizer](Equalizer) | OFF | ON, OFF |
| `TXEQ1` | TX band 1 | [Equalizer](Equalizer) | 0 | -12–12 |
| `TXEQ2` | TX band 2 | [Equalizer](Equalizer) | 0 | -12–12 |
| `TXEQ3` | TX band 3 | [Equalizer](Equalizer) | 0 | -12–12 |
| `TXEQ4` | TX band 4 | [Equalizer](Equalizer) | 0 | -12–12 |
| `TXEQ5` | TX band 5 | [Equalizer](Equalizer) | 0 | -12–12 |
| `TXMON` | TX monitor | [Transmit](Transmit) | 0 | 0–10 |
| `TXPLAN` | Transmit band plan | [Band plan](Band-plan) | OFF | OFF, US, CANADA, UK, AUSTRALIA, JAPAN, NZ, REGION1, REGION2, REGION3, CUSTOM |
| `UI` | Web UI | [Network](Connecting-other-programs) | ON | ON, OFF |
| `UI_PORT` | Web UI port | [Network](Connecting-other-programs) | 8080 | 1–65535 |
| `UI_TLS_PORT` | Web UI HTTPS port | [Network](Connecting-other-programs) | 8443 | 0–65535 |
| `UPDATECHK` | Check for updates daily | [About](Power-backup-shutdown-and-about) | ON | ON, OFF |
| `VFOLK` | VFO lock | [Tuning and knobs](Tuning-knobs-and-MIDI) | OFF | ON, OFF |
| `VKLEVEL` | Voice keyer level | [Voice keyer](CW-voice-keyer-and-recordings) | 100 | 0–200 |
| `VKM1` | Message 1 label | [Voice keyer](CW-voice-keyer-and-recordings) | CQ | text |
| `VKM2` | Message 2 label | [Voice keyer](CW-voice-keyer-and-recordings) | QRZ | text |
| `VKM3` | Message 3 label | [Voice keyer](CW-voice-keyer-and-recordings) | 73 | text |
| `VKM4` | Message 4 label | [Voice keyer](CW-voice-keyer-and-recordings) | MSG 4 | text |
| `VKM5` | Message 5 label | [Voice keyer](CW-voice-keyer-and-recordings) | MSG 5 | text |
| `VKM6` | Message 6 label | [Voice keyer](CW-voice-keyer-and-recordings) | MSG 6 | text |
| `VKM7` | Message 7 label | [Voice keyer](CW-voice-keyer-and-recordings) | MSG 7 | text |
| `VKM8` | Message 8 label | [Voice keyer](CW-voice-keyer-and-recordings) | MSG 8 | text |
| `VKREPEAT` | Voice keyer repeat | [Voice keyer](CW-voice-keyer-and-recordings) | 6 | 1–60 |
| `VOLKNOB` | Volume knob | [Tuning and knobs](Tuning-knobs-and-MIDI) | ON | ON, OFF |
| `VOLMIDI` | Volume knob to MIDI | [Tuning and knobs](Tuning-knobs-and-MIDI) | OFF | ON, OFF |
| `WEBTXLVL` | Browser mic level | [Transmit](Transmit) | 100 | 0–200 |
| `WPM` | Speed | [CW](CW-voice-keyer-and-recordings) | 12 | 5–50 |
| `WSJTX_UDP` | WSJT-X UDP | [Logging programs](Connecting-other-programs) | (empty) | text |
| `XOTA` | Activating | [FT8 and digital](Digital-modes) | OFF | OFF, POTA, SOTA, WWFF, IOTA |
| `XOTA_REF` | Your reference | [FT8 and digital](Digital-modes) | (empty) | text |
| `XVTR` | Transverter | [Station](Station-logbook-and-country-file) | OFF | OFF, 2M, 70CM, CUSTOM |
| `XVTR_OFS` | Transverter offset | [Station](Station-logbook-and-country-file) | 116000 | 0–9000000 |

Some values are kept by the radio but not shown in the menu: the band stacks
(`BS80M`…`BS10M`), each mode group's filter (`FLT_SSB`, `FLT_CW`, …), the
equalizer band frequencies and Q (`RXEQ1F`…`TXEQ5Q`), RIT and XIT
(`RIT`, `RIT_OFS`, `XIT`, `XIT_OFS`, set from the Quick page), and the Quick page's list (`QUICK`).

Display settings (theme, waterfall contrast, scope colors, waterfall speed,
ribbons, spots, on-screen keyboard) and the browser's microphone and listening choices are
kept in each browser, not on the radio.
