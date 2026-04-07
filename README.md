# Advance Leech

**Advance Leech** is a Pyrogram-based Telegram mirror/leech bot with direct download, torrent, JDownloader, Google Drive, rclone, yt-dlp, stream-link, and video-processing support.

It is built around async task handling, queue control, cloud uploads, Telegram leeching, and a fairly large interactive toolset for video workflows.

## Main Features

- Mirror links, magnets, torrents, Telegram media links, Google Drive IDs, and local paths.
- Leech uploads back to Telegram.
- Upload to Google Drive, rclone remotes, GoFile, Pixeldrain, and BuzzHeavier.
- Support Aria2, qBittorrent, JDownloader, yt-dlp, direct links, Telegram downloads, and rclone downloads.
- Torrent file selection and task cancellation controls.
- Stream and download link generation through the bundled web server.
- RSS support, torrent search, Google Drive count/search/delete/clone, backup tools, bypass tools, media info, hash tools, wayback, misc tools, and fast download helpers.
- User and bot settings panels with per-user preferences.
- Auto-processing settings for `Auto YT Leech`, `Auto Leech`, and `Auto Mirror`.
- Auto thumbnail support, including TMDB-based poster fetching for media filenames.
- Auto-processing hooks, queueing, incomplete-task resume, and optional database-backed config/state loading.

## User Settings Features

The per-user settings panel supports a broad set of preferences for upload behavior and output formatting. Based on the current code and UI text, documented settings include:

- Leech type selection such as media or document mode.
- Media-group toggle for grouped Telegram uploads.
- Custom thumbnail support.
- Auto thumbnail toggle.
- DM/Send-PM mode.
- Screenshot mode.
- Custom rclone path.
- Caption style modes.
- Prename support.
- Sufname support.
- Remname rules.
- Metadata title injection for videos.
- User dump / TDS destination.
- Custom Google Drive destination.
- Custom caption templates.
- Session string support for restricted Telegram content access.
- Default upload target selection.
- Per-user GoFile token support.
- Per-user Pixeldrain token support.
- Per-user BuzzHeavier token support.
- Custom yt-dlp options.
- Auto YT Leech.
- Auto Leech.
- Auto Mirror.
- User leech split size control.

## Video Tools

The repo includes dedicated video-tool commands:

- `/vtm` for cloud-upload video processing
- `/vtl` for Telegram-upload video processing

Supported video modes in code:

- Video + Video merge
- Video + Audio merge
- Video + Subtitle merge
- SubSync
- Compress
- Convert
- Watermark
- Extract
- Trim
- Remove Stream

The selector supports choosing multiple modes in one run, so workflows like merge -> compress -> watermark can be chained sequentially.

## Merge Features

The merge system is one of the more developed parts of this repo.

- Automatic merge-plan UI for `Video + Video` when multiple video files are detected.
- Default behavior merges all detected videos into one output.
- Custom merge grouping syntax:
  - `1-4 | 5-8`
  - `1+2+3 | 4 | 5`
  - `1,2,3 | 4,5`
  - newline-separated groups also work
- Validation for:
  - out-of-range episode numbers
  - invalid ranges
  - duplicate episodes across parts
  - malformed syntax
- Descriptive auto-generated part filenames such as `Show.Name [E01-E04].mkv`.
- Single-episode and non-contiguous naming support such as `[E01]` and `[E01+E03+E05]`.
- Part renaming flow after confirming the merge plan.
- Tests in the repo specifically target merge syntax and planner logic.

## Commands

Primary user-facing commands defined in the repo include:

- `/mirror`, `/m`
- `/leech`, `/l`
- `/qbmirror`, `/qm`
- `/qbleech`, `/ql`
- `/jdmirror`, `/jm`
- `/jdLeech`, `/jl`
- `/ytdl`, `/y`
- `/ytdlleech`, `/yl`
- `/clone`
- `/count`
- `/del`
- `/list`
- `/search`
- `/status`
- `/rss`
- `/uset`
- `/join`
- `/info`
- `/hash`
- `/mediainfo`
- `/ddls`
- `/fastdl`
- `/misc`
- `/bypass`
- `/scrap`
- `/backup`
- `/wayback`
- `/vtm`
- `/vtl`

Admin and owner flows also exist for authorization, sudo management, restart, logs, bot settings, shell/exec, broadcast, purge, and premium-user management.

## Common Download Arguments

The help text and command handlers support these common flags:

- `-n` rename output
- `-z` zip/archive
- `-e` extract archive
- `-j` join split files
- `-i` multi-link mode
- `-d` torrent seeding
- `-s` torrent file selection
- `-m` same-directory grouping
- `-b` bulk mode
- `-sv` sample video
- `-ss` screenshots
- `-sp` split size
- `-t` thumbnail
- `-gf` GoFile upload
- `-pd` Pixeldrain upload
- `-bh` BuzzHeavier upload
- `-up` upload destination
- `-rcf` rclone flags
- `-au` / `-ap` auth credentials
- `-vtt` video-tools selection during mirror/leech flows

## Auto Processing Settings

The user settings UI also includes an auto-processing section:

```text
AUTO PROCESSING SETTINGS
┎ Settings For: User Name
┃ Auto YT Leech: DISABLE
┃ Auto Leech: DISABLE
┖ Auto Mirror: DISABLE
```

These settings control automatic handling for supported incoming workflows:

- `Auto YT Leech` for automatic yt-dlp leech behavior
- `Auto Leech` for automatic Telegram leech-oriented handling
- `Auto Mirror` for automatic mirror-oriented handling

They are part of the per-user settings system alongside other user preferences such as thumbnail, PM mode, caption, dump channel, and upload preferences.

## Example User Settings

An example settings view exposed by the bot can include:

```text
Settings For: User
┃ Leech Type: DOCUMENT
┃ As Group: ENABLE ✅
┃ Thumbnail: EXISTS ✅
┃ Auto Thumbnail: DISABLE
┃ DM Mode: ENABLE ✅
┃ SS Mode: DISABLE
┃ RClone: NOT SET
┃ Caption: BOLD
┃ Prename: NOT SET
┃ Sufname: None
┃ Remname: DISABLE
┃ Metadata: DISABLE
┃ UserDump/Tds: -1001234567890
┃ Custom GDrive: EXISTS ✅
┃ Custom Caption: NOT SET
┃ Session String: DISABLE
┃ Default Upload: GDrive API
┃ GoFile: SET
┃ Pixeldrain: SET
┃ BuzzHeavier: SET
┃ YT-DLP Options: NOT SET
┃ Auto YT Leech: Disabled
┃ Auto Leech: Disabled
┃ Auto Mirror: Disabled
┖ Leech Split Size ~ 3.91GB
```


## Setup

### Local

1. Install Python 3.10+ and the system tools your workflow needs, especially `ffmpeg`, `ffprobe`, `aria2c`, and `qbittorrent-nox`.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create and fill `config.env`.
4. Start the bot:

```bash
bash start.sh
```

### Docker

```bash
docker build -t bot .
docker run --env-file config.env bot
```

## Required Configuration

At minimum, the code expects:

- `BOT_TOKEN`
- `OWNER_ID`
- `TELEGRAM_API`
- `TELEGRAM_HASH`

Commonly used optional configuration includes:

- `DATABASE_URL`
- `DOWNLOAD_DIR`
- `DEFAULT_UPLOAD`
- `GDRIVE_ID`
- `RCLONE_PATH`
- `QUEUE_ALL`
- `QUEUE_DOWNLOAD`
- `QUEUE_UPLOAD`
- `USER_SESSION_STRING`
- `SAVE_SESSION_STRING`
- `AUTO_THUMBNAIL`
- `ENABLE_STREAM_LINK`
- `STREAM_BASE_URL`
- `LEECH_LOG`
- `MIRROR_LOG`
- `LINK_LOG`
- `PREMIUM_MODE`
- `DISABLE_VIDTOOLS`
- `DISABLE_MULTI_VIDTOOLS`

Do not commit real secrets in `config.env`.

## Notes

- The bot depends on external services and binaries; some features are unavailable until their backing config is supplied.
- Merge planning and merge-part naming are implemented in code, not just documented.
- The old scattered Markdown notes have been consolidated into this file.

## Credits

Original code credits go to `AIOReleases`.

This repository is based on that source, and has been further customized with additional features, fixes, merge-related improvements, and user-setting enhancements.
