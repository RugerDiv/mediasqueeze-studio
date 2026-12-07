# MediaSqueeze Studio

Compress and transform audio or video in the browser with FFmpeg WebAssembly. The app does not include a media-upload backend.

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## Features

- Compress video and audio.
- Extract audio and trim clips.
- Create GIFs, mute clips, rotate or mirror video, and change playback speed.
- Export PNG frames.

Video inputs include MP4, MOV, WebM, MKV, AVI, M4V, and 3GP. Audio inputs include MP3, WAV, M4A, AAC, OGG, FLAC, Opus, and WMA.

## Clone, run, and update

This is a static browser app: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/mediasqueeze-studio.git
cd mediasqueeze-studio
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `mediasqueeze-studio`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/mediasqueeze-studio.git
cd mediasqueeze-studio
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `mediasqueeze-studio`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Browser requirements and trade-offs

The page loads Tailwind CSS, FFmpeg WebAssembly, FFmpeg utilities from jsDelivr, and Google Fonts from public CDNs. The first processing run downloads roughly 31 MB of FFmpeg WebAssembly assets. An internet connection is needed to load these dependencies.

Encoding is CPU- and memory-intensive, especially for large files. Lossy settings can reduce quality; test settings on a copy of important media and check the exported result.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies retain their own licenses and terms.
