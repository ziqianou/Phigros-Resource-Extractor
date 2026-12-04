# Phigros Resource Extractor

**English** | [简体中文](README.zh-CN.md)

Extract game assets and metadata from a **Phigros** APK, and package the charts
as **Phira** `.pez` custom chart files.

The tool reads the Unity assets and Addressables bundles directly from the APK;
no running game or emulator is required.

> **Fan-made project.** This project is not affiliated with Pigeon Games.
> Phigros and its assets are copyrighted by their respective owners. Only use
> APKs that you legally own, and do not redistribute extracted assets. See
> [Legal](#legal) below.

## Features

- **Game information** — difficulty constants, song metadata (ID, title,
  artist, illustrator, charter), collection items, avatar mapping and tips.
- **Images** — avatars, illustrations, blurred illustrations and low-resolution
  illustrations.
- **Charts** — chart JSON files for every difficulty.
- **Music** — OGG tracks extracted from FSB5 audio banks.
- **Unlock videos** — chapter unlock animations from Unity `VideoClip` data and
  Addressables bundles (WebM or MP4, detected from content).
- **Phira packs** — one `.pez` per song and difficulty, including SP and Legacy
  charts; optional video-enabled variants.
- **Batch processing** — drop APKs into `input/`; already processed files are
  skipped using a SHA-256 ledger.
- **Cross-version deduplication** — identical files are hard-linked to older
  versions to save disk space.
- **Three interfaces** — terminal TUI, browser WebUI and step-by-step CLI.

## Output layout

Products are stored under `outputs/<version>/`, for example
`outputs/4.0.1/`:

| Category | Output directory | Contents |
| --- | --- | --- |
| Game information | `outputs/<version>/info/` | Difficulty constants, song info, collection, avatars, tips |
| Avatars | `outputs/<version>/avatars/` | PNG |
| Charts | `outputs/<version>/charts/` | JSON |
| Illustrations | `outputs/<version>/illustrations/` | PNG |
| Blurred illustrations | `outputs/<version>/illustrationsBlur/` | PNG |
| Low-resolution illustrations | `outputs/<version>/illustrationsLowRes/` | PNG |
| Music | `outputs/<version>/music/` | OGG |
| Unlock videos | `outputs/<version>/videos/` | WebM / MP4 |
| Phira charts | `outputs/<version>/phira/<song>/` | `<difficulty>.pez`, including SP / Legacy; `<difficulty>_video.pez` when video packaging is enabled |

### Unlock videos

Two sources are scanned:

1. **Unity data files** — `VideoClip` entries in `sharedassets*.assets` (3.x) or
   `data.unity3d` (4.x); the video stream is sliced from the corresponding
   `.resource` file using the `m_ExternalResources` offset and length.
2. **Addressables bundles** — `assets/aa/Android/*.bundle`, such as the
   `c9.video.*` chapter videos added in 4.0.0.

3.x and 4.0.0 videos are WebM; 4.0.1 and later use MP4. The extension is chosen
from the detected container, and the filename comes from the in-game asset name.

## Requirements

- Python 3.9 or newer.
- [uv](https://docs.astral.sh/uv/) for dependency management.
- Windows, Linux or macOS.
- Optional: [ffmpeg](https://ffmpeg.org/download.html) for Phira packs with
  unlock videos (`phira.generate_video`). Without it, video variants are
  skipped and normal `.pez` files are still produced.
- Optional music dependencies:
  - Windows: `libogg.dll` and `libvorbis.dll` are bundled; `MSVCR120.dll`
    (Visual C++ 2013 runtime) is also required.
  - Debian/Ubuntu: `sudo apt install libogg0 libvorbis0a libvorbisenc2`
  - Fedora: `sudo dnf install libogg libvorbis`
  - Arch: `sudo pacman -S libogg libvorbis`
  - macOS: `brew install libogg libvorbis`

If the music libraries are missing, the extractor stops before processing and
prints the relevant install command. You can also disable music extraction in
`config.json`:

```json
{ "types": { "music": false } }
```

The program prefers system libraries, then looks for `libogg` / `libvorbis` in
the repository root and the current working directory.

## Quick start

```bash
git clone https://github.com/ziqianou/Phigros-Resource-Extractor.git
cd Phigros-Resource-Extractor

uv sync

# Recommended: interactive TUI
uv run python src/tui.py

# Or the browser UI at http://127.0.0.1:8000
uv run python src/webui.py
```

In the TUI, select the APK and the extraction steps. The version is read from
`AndroidManifest.xml` (`versionName`); if that fails, the filename is used as a
fallback. You can override it with `--version`.

## Command-line usage

Run all commands from the repository root. The steps have a hard dependency
order: `gameInformation.py` must run before `resource.py`, because incremental
resource extraction reads `outputs/<version>/info/difficulty.csv`.

```bash
# 1. Game information
uv run python src/gameInformation.py <path-to-Phigros.apk>

# 2. Resources (avatars, charts, illustrations, music)
uv run python src/resource.py <path-to-Phigros.apk>

# 3. Unlock videos
uv run python src/videos.py <path-to-Phigros.apk>

# 4. Package Phira charts
uv run python src/phira.py [--version <version>]
```

Direct TUI run without the menu:

```bash
uv run python src/tui.py --apk <path-to-Phigros.apk> --all
```

## Batch processing

Put the APKs in `input/` (a filename containing the version, such as
`Phigros_4.0.1.apk`, is recommended), then run:

```bash
uv run python src/tui.py --input
```

You can also choose **Batch process the input/ folder** in the TUI, or click the
same button in the WebUI. The batch flow:

- validates that each APK is actually Phigros (Addressables directory and Unity
  data files);
- computes the full SHA-256 and skips APKs already recorded in
  `outputs/processed.json`;
- runs the complete pipeline for each new APK: information → resources → videos
  → Phira packaging.

## Configuration

`config.json` controls extraction:

| Key | Description |
| --- | --- |
| `types.avatar` | Avatars |
| `types.chart` | Chart JSON |
| `types.illustration` | Full-size illustrations |
| `types.illustrationBlur` | Blurred illustrations |
| `types.illustrationLowRes` | Low-resolution illustrations |
| `types.music` | Music (requires libogg / libvorbis) |
| `update.main_story` | Extract only the newest N main-story songs; `0` means all |
| `update.other_song` | Newest N other songs; `0` means all |
| `update.side_story` | Newest N side-story songs; `0` means all |
| `dedupe.enabled` | Enable cross-version hard-link deduplication |
| `dedupe.sample_bytes` | Bytes sampled from the head and tail for comparison |
| `phira.info_format` | `yml` (default, explicit constants) or `txt` (RPE-compatible) |
| `phira.generate_video` | Also generate `<difficulty>_video.pez` with unlock videos; requires ffmpeg |
| `phira.info.*` | Default `info.yml` fields: `preview_start`, `aspect_ratio`, `background_dim`, `line_length`, `offset`, `tags`, `intro`, `hold_partial_cover` |
| `webui.host` / `webui.port` | WebUI listen address and port |

The `phira` section controls chart packaging. `yml` writes an `info.yml` with
explicit difficulty constants; `txt` is compatible with RPE but Phira can only
infer the constant from the difficulty string, so decimals may be lost. With
`generate_video` enabled, the packer also produces a video-enabled `.pez` when
ffmpeg is available.

## Cross-version deduplication

When extracting a new version next to older outputs, files with identical
content are hard-linked to the previous version instead of being written again.
Comparison uses file size plus a blake2b digest of the first and last
`dedupe.sample_bytes` bytes (default 65536). If the filesystem does not support
hard links, the extractor falls back to normal writes.

Digests are cached in each version's `manifest.json`. Phira `.pez` archives also
participate; their zip entries use fixed timestamps so the bytes are
reproducible. Hard-linked files are shared read-only products — do not edit them
in place.

## Typetree data

`typetree/` contains the version-specific MonoBehaviour layouts used by
`gameInformation.py`:

- `default.json` — current game version;
- `<full-version>.json` — historical layouts, such as `3.20.0.json`;
- `index.json` — maps structurally identical versions to an existing layout.

After a game update, regenerate the typetree data. See
[`typetree/README.md`](typetree/README.md) for details. A version mismatch
usually appears as `ValueError: Can't read ... bytes`.

## Testing

```bash
uv run pytest
```

The test suite covers parsing, deduplication, Phira packaging and utility
modules without requiring a real APK. A full end-to-end check still needs a
Phigros APK.

## Project structure

```text
.
├── src/                  # Main scripts and shared modules
│   ├── tui.py            # Terminal UI
│   ├── webui.py          # Browser UI
│   ├── gameInformation.py
│   ├── resource.py
│   ├── videos.py
│   ├── phira.py
│   └── deprecated/       # Historical scripts, not maintained
├── typetree/             # Version-specific Unity typetrees
├── tests/                # pytest suite
├── input/                # APK drop folder (Git-ignored)
├── outputs/              # Extraction products (Git-ignored)
├── config.json           # Runtime configuration
├── pyproject.toml / uv.lock
└── libogg.dll / libvorbis.dll  # Windows music libraries
```

## Legal

- This is an unofficial, fan-made tool. It is not affiliated with or endorsed by
  Pigeon Games.
- Phigros, its music, artwork, charts and other assets are the property of
  Pigeon Games and their respective creators.
- Use the tool only with APKs you legally own. Do not redistribute extracted
  assets, music or artwork.
- The source code of this project is licensed under GPL-3.0-only; that license
  does not grant any rights to the game assets.

## License

[GPL-3.0-only](LICENSE)

## Credits

- Original project: [YFY0109/Phigros-Resource-Extractor](https://github.com/YFY0109/Phigros-Resource-Extractor)
- This fork: [ziqianou](https://github.com/ziqianou)
- [UnityPy](https://github.com/K0lb3/UnityPy), [fsb5](https://github.com/wjzhen/fsb5),
  [Phira](https://github.com/Phira-Project) and the Phigros community.

Bug reports and pull requests are welcome. Please include the game version and
the failing step when reporting an extraction issue.

## Contact

- Issues: <https://github.com/ziqianou/Phigros-Resource-Extractor/issues>
- Email: <Samuelziqianou@gmail.com>
- GitHub: [@ziqianou](https://github.com/ziqianou)
