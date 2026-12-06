# Noctivox

An audio-reactive screen saver for macOS. Noctivox listens to whatever your Mac is playing — Spotify, Music, a
browser, anything — and turns kicks, snares, hi-hats, bass, mids and treble into living visuals, rendered natively
in Metal at full Retina resolution.

**Website & demo video: [asliayk.github.io/noctivox](https://asliayk.github.io/noctivox/)**

[![Noctivox demo — click to watch](assets/poster.jpg)](https://asliayk.github.io/noctivox/#top)

| | |
|---|---|
| ![Nocturne style](docs/screenshots/nocturne.jpg) **Nocturne** — gothic ribbons, embers & fog | ![Digital Dream style](docs/screenshots/digital-dream.jpg) **Digital Dream** — retro neon horizon, grid locked to the beat |
| ![Liquid Chrome style](docs/screenshots/liquid-chrome.jpg) **Liquid Chrome** — molten metal shaped by sound | ![Ethereal style](docs/screenshots/ethereal.jpg) **Ethereal** — cosmic dust, nebulae, kick shockwaves |
| ![Monochrome style](docs/screenshots/monochrome.jpg) **Monochrome** — minimal black & white waveforms | |

## Features

* Real beat detection: kicks, snares and hi-hats each drive different parts of the animation, with about 5 ms latency.
* Five styles, with shuffle and automatic switching.
* Adjustable audio sensitivity and animation intensity.
* Colours that follow the album artwork, the style's own palette, or your own accent colour.
* Song title, artist and artwork on screen (optional).
* Calm ambient animation when nothing is playing.

## Download & install

Requires macOS 14.2 or later (Apple Silicon or Intel).

1. Download `Noctivox-<version>.zip` from [Releases](https://github.com/asliayk/noctivox/releases) and unzip it.
2. Move **Noctivox.app** to Applications; double-click **Noctivox.saver** to install the screen saver.
3. These builds are not signed with an Apple Developer ID yet, so macOS asks once: open Noctivox.app, then
   **System Settings › Privacy & Security › Open Anyway**.
4. Allow Noctivox under **Privacy & Security › Screen & System Audio Recording › System Audio Recording Only**.
5. **System Settings › Screen Saver** → choose **Noctivox**. Use the moon icon in the menu bar for Settings.

The zip includes the same steps in `INSTALL.txt`.

## Privacy

Audio is analysed on your Mac, in memory and in real time. It is never recorded, stored or sent anywhere. The only
network request Noctivox makes is fetching the album artwork of the Spotify track that is playing.

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/asliayk/noctivox/issues).

## License

Free to download and use. Redistribution and modification are not permitted — see [LICENSE.txt](LICENSE.txt).
