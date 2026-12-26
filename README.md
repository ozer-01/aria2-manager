# Aria2 Manager

Manage files, torrents and videos from [Vicinae](https://vicinae.com/). Paste a URL or magnet link, choose the files you want and track progress from the launcher. Downloads continue when you close the window.

| Downloads | Torrent file selection |
| --- | --- |
| ![Sintel downloading with progress, speed and time remaining](docs/screenshots/downloads.png) | ![Selecting nine of eleven files from the Sintel torrent](docs/screenshots/select-files.png) |

## Installation

Search for **Aria2 Manager** in the Vicinae extension store. This repository tracks development. The store release can differ from this branch. See [the store update](https://github.com/vicinaehq/extensions/pull/509) for the changes in this version.

## Upgrading from the version that used port 6800

Earlier versions could leave an aria2 process running on port 6800 without an RPC secret. Updating the extension does not stop that process. Finish any old transfers, then restart your computer or stop just the aria2 process started by the old extension. Leave independently managed aria2 services alone.

The new version starts with a separate download list. Existing files stay on disk, including any unfinished `.video.mp4` and `.audio.m4a` pairs. The extension does not import or merge those old pairs.

## Requirements

Install the tools you need with your package manager. Make sure Vicinae can find them on your PATH.

| Tool | Needed for |
| --- | --- |
| `aria2` | Files, torrents, magnet links |
| `yt-dlp` | Videos |
| `ffmpeg` | Joining separate video and audio. Without it you only get formats that already include sound, usually at lower resolution. |

The extension starts yt-dlp with `--ignore-config` so local settings cannot change the output paths or progress format. If FFmpeg is unavailable, **Audio only** requires a separate audio stream. Install FFmpeg to extract audio from a combined format.

## Usage

Open **Downloads** and paste a link. Press Enter to start it. Typing anything else searches your list.

- YouTube, Vimeo, Twitch, X, Instagram, TikTok, Facebook and Dailymotion links are treated as videos. For other sites, choose **Add as Video** in the action panel.
- Use the dropdown next to the search bar to select Best, up to 1080p, up to 720p or Audio only.
- New torrents start paused so you can pick files with **Select Files**. Choose **Download All Files** to start a new multi-file torrent with every file selected. You can turn this off in the preferences.
- **Remove from List** keeps the files. **Move Files to Trash** removes them too.

**Quick Download** takes a link as an argument, or reads it from the clipboard.

## Keyboard shortcuts

With a link in the search bar, **Enter** adds it. Otherwise, the selected download determines the action.

| Download | Enter | Shift+Enter |
| --- | --- | --- |
| New multi-file torrent awaiting selection | Download all files | Select files |
| Started multi-file torrent | Pause or resume | Select files |
| Video, file or single-file torrent | Pause or resume | Copy link when available |
| Completed download on disk | Open file | Show in folder |
| Failed download with retry available | Retry | Copy link when available |

On Linux, **Ctrl+X** removes the entry and **Ctrl+Shift+X** moves its files to Trash by default. For a new paused torrent, use **Shift+Enter** to choose files before starting it.

In the file picker, **Enter** toggles the highlighted file. **Ctrl+A** selects all files and **Ctrl+Shift+A** clears the selection. Press **Ctrl+Enter** to start or apply your selection, or press Enter on the top action row. On macOS use Command in place of Ctrl.

If moving files to Trash fails, the stopped item stays in the list so you can try again. The extension removes empty torrent folders and leaves unrelated files in place.

## Preferences

Choose a download folder (default `~/Downloads`), video quality and whether torrents wait for file selection. The parallel download limit applies when aria2 starts. Stop the extension’s aria2 process before changing the RPC port to avoid running two instances against the same session.

## Background processes

Downloads keep running after you close Vicinae. aria2 runs as a local daemon, and each video has its own yt-dlp process.

The daemon listens on the loopback interface (port 16800 by default), requires a randomly generated secret and verifies TLS certificates.

The extension stores the RPC secret, aria2 session and video job records and logs in its support directory. These can contain download URLs. Removing a video from the list also removes its job record and log.

## Development

To run the development version locally, clone the repository and start the Vicinae development server. It uses the same extension ID as the store version.

```sh
git clone https://github.com/ozer-01/aria2-manager.git
cd aria2-manager
npm ci --legacy-peer-deps
npm run dev
```

Run the following checks from the project directory. The build uses a temporary folder so it leaves your installed extension alone.

```sh
npm run lint
npm run typecheck
npm test
npm run build -- --out "$(mktemp -d)"
```

The regression tests use a local stand-in for yt-dlp. Run `sh tests/run.sh tests/local-torrent.cjs` for the integration test. It starts aria2c and an HTTP server on loopback, uses a private test torrent and simulates Trash in a temporary directory.
