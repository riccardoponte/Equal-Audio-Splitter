<p align="center"><a href="README.md">Italiano</a> · <b>English</b></p>

# Audio Splitter

**Audio Splitter** is a web app in a **single HTML file** that splits an audio file into numbered parts, ready to download. It needs **no install, no server and no Internet**: just open `dividi-audio.html` in a browser.

![Audio Splitter](https://img.shields.io/badge/version-1.0.0-22d3ee) ![License](https://img.shields.io/badge/license-MIT-4ade80)

## Features

| Feature | Details |
|---|---|
| Single file | HTML, CSS and JavaScript inside `dividi-audio.html`: no external dependency |
| Offline | No upload: the file stays on your computer |
| Input | mp3, wav, m4a, aac, ogg, opus, flac, webm |
| Parts | 2 to 50, with the duration of each part shown before splitting |
| M4A | container split **without re-encoding**: same quality, works for files of several hours |
| Other formats | decoded in the browser and written as **16-bit WAV** |
| Download | one button per part and "Download all" |
| Interface | Italian, drag and drop, waveform with the cut lines |

## How to use

1. Open `dividi-audio.html` with a double click (Chrome, Edge or a recent browser).
2. Drag the audio file into the drop zone, or click to choose it.
3. Choose the number of parts with the field or the `+` and `−` buttons.
4. Press **Dividi e prepara il download** (Split and prepare the download).
5. Download the parts: names look like `name-parte-01-di-04.m4a` (or `.wav`).

## M4A files: original quality

For **M4A** files the app does not decode the audio. It reads the internal index (`moov`), copies the compressed data and rebuilds the header of each part. The result is a valid M4A with the **same quality as the original**, and splitting is fast even for very long files.

Tested with a **2:25:20** file (136 MB): 4 parts of about 36:20 in less than one second.

## Other formats: 16-bit WAV

For mp3, wav, ogg, flac and the other formats the app decodes the audio in the browser and writes **16-bit WAV** parts at the browser sample rate (usually 48 kHz). Parts can be larger than the source file. To avoid running out of memory, files longer than **30 minutes** are refused: use an M4A instead, or cut the file first with Audacity or VLC.

## Requirements

- A recent browser with the Web Audio API: Chrome, Edge, Firefox or Chromium.
- Tested on Chromium. Not tested on Safari and Firefox.
- No Internet connection needed.

## Privacy

Everything runs in the browser. The file is not sent to any server and is not saved anywhere: the parts exist only in the tab memory until you download them.

## License

MIT. See [LICENSE](LICENSE).
