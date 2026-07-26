# AI Music Player

AI Music Player is an offline-first desktop music-player concept focused on a personal library rather than a streaming service.

The idea is to help people rediscover music they already own: find tracks with a similar feel, build playlists around mood and energy, repair a library after files move, and keep the analysis on the local machine.

## Project direction

The planned desktop application brings together:

- Local music playback and library management
- BPM, energy, rhythm and spectral analysis
- Similar-track discovery
- Mood- and vibe-based playlist generation
- Audio fingerprinting for duplicates and moved files
- Metadata and cover-art editing
- Offline voice commands and natural-language search
- Common audio-format conversion
- A desktop interface built with PySide6

The intended analysis stack includes Librosa, CLAP embeddings, Chromaprint, Vosk and sentence-transformers.

## What is in this repository

This repository currently contains the **public project and download website**, not the Python desktop-application source described above.

| File | Purpose |
| --- | --- |
| `index.html` | Public project page |
| `download.html` | Download information page |
| `.github/workflows` | GitHub Pages deployment |

That distinction is deliberate in this README so visitors can see what is available today without confusing the product direction with the code currently published here.

## View the site locally

No build step is required.

```bash
git clone https://github.com/mignoncharly/musicplayer_ai.git
cd musicplayer_ai
```

Open `index.html` in a browser, or serve the directory with a small local web server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Status

The website is public and deployable through GitHub Pages. Application binaries, installation instructions and source-code documentation should only be added when the corresponding files are actually available for release.
