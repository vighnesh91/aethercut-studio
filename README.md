# AetherCut Studio

Offline Audio Cutter, DSP EQ, WAV Archiver, Ringtone Engine & Video Quality Converter packed into a single local HTML file. All processing stays in your browser—no files are uploaded, and no external libraries are loaded at runtime.

## Features

### Audio Studio
- **Multi-format input:** Loads MP3, WAV, FLAC, OGG, M4A, AAC, and video containers (decoded locally via `AudioContext`). Includes a 10-second demo stereo track.
- **PCM waveform timeline:** Zoom up to 16x (`Ctrl/Cmd + Scroll`), pan, drag selection handles, place markers, split selections to WAV, auto-trim silence, or strip silent gaps to WAV.
- **DSP effects & mastering rack:** Quick presets (*Voice clarity*, *Bass boost*, *Smooth fades*), 3-band EQ (100 Hz, 1 kHz, 8 kHz), gain boost, speed control (0.5x–2.0x), fade in/out, vocal compressor, -1 dBFS normalization, 85 Hz voice clarity cut, reverse audio, and automatic background music ducking.
- **Loudness & spectrum tools:** 31-band processed preview spectrum plus integrated BS.1770 LUFS and oversampled true-peak measurement.
- **Export & ringtone studio:** Bit-level 44-byte RIFF/WAVE PCM archiver (16-bit or 24-bit; source, 44.1, 48.0, or 96.0 kHz; stereo or mono) with a binary header inspector, M4A/Opus export, and 1-click 30-second mobile ringtone presets for iPhone (`.m4r`) and Android.

### Video Studio & Dual Studio
- **Local conversion & compression:** Supports browser-decoded MP4, WebM, and MOV files, plus an 8-second demo video generator, frame snapshot export, and WAV audio extraction.
- **Timeline & framing:** Marker clip export, ripple cuts, 90° rotation, horizontal mirror, aspect-ratio crops (`Original`, `16:9`, `9:16`, `1:1`, `4:5`) with X/Y positioning, and brightness/contrast/saturation controls.
- **Presets & encoding:** Resolution presets from Original down to 240p/ultra tiny (or custom width), 15–60 fps, quality/bitrate tuning, TV USB Safe MP4 mode (under 4 GB for FAT32), WebCodecs fast export, Smart Fast-Remux, and MKV `.SRT` subtitle extraction.
- **Audio routing:** Keep/mute audio, replace with a local file, use the loaded Audio Studio track, or send the processed Audio Studio clip directly to video.

### Workspace & Projects
- **Themes:** Studio Dark (Online Pro), Daylight Clean (Light), Emerald Studio, and Crimson Studio.
- **Local projects:** Saves edit state without storing media; re-select original files (and any ducking music file) after reloading.

## Usage

1. Open the standalone HTML file directly in a modern browser (`file://` works offline).
2. Switch between **Video Studio**, **Audio Studio**, and **Dual Studio**.
3. Keep the browser tab visible during video conversion. App installation requires a supported browser and HTTPS hosting.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Play / pause preview |
| `←` / `→` | Seek ±5s |
| `I` / `O` | Set selection in / out |
| `M` | Add marker |
| `[` / `]` | Nudge active boundary ±0.01s |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Esc` | Cancel video conversion |

*Editing shortcuts work in the individual Audio or Video Studio when focus is outside input fields.*

## License & Third-Party Notices

AetherCut Studio is licensed under the **MIT License** (Copyright (c) 2026 Park Jihoon — Tools That Don't Upload). Bundled third-party components keep their respective licenses:

- `Mediabunny` 1.66.0 — MPL-2.0 (`https://github.com`)
- `@mediabunny/ac3`, `@mediabunny/dts`, `@mediabunny/prores` 1.66.0 — MPL-2.0 (`https://github.com`)
- `bs1770-loudness` 1.0.0 — MIT (`https://github.com`)
- `@ffmpeg/ffmpeg` 0.12.15 — MIT (`https://github.com`)
- `@ffmpeg/core` 0.12.10 (single-threaded) — GPL-2.0-or-later (`https://npmjs.com`)
