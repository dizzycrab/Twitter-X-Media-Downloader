# Twitter/X Media Downloader (English)

A simplified, English-only userscript that adds a one-click download button to tweets on **x.com** / **twitter.com**. Downloads photos, videos, and GIFs in original quality, and automatically packages multi-media tweets into a single ZIP file.

This is a fork of [Twitter/X Media Downloader](https://greasyfork.org/en/scripts/529453-twitter-x-media-downloader) (MIT License), stripped down to English and patched to fix the link-card bug.

## Features

- **One-click download** button next to the share button on every tweet with media
- **Original quality** — photos are fetched at `:orig` resolution, videos at the highest available bitrate
- **ZIP packaging** — tweets with multiple photos/videos download as a single ZIP (can be toggled off in settings)
- **Per-image download** buttons on multi-image tweets
- **Quoted tweets** — a dialog lets you choose between the original and the quoted tweet's media
- **Download history** — already-downloaded tweets are marked, with optional Markdown export
- **Sensitive content** — optional setting to always reveal sensitive media
- Works on the media tab of profiles and (legacy) TweetDeck layouts

## Filename format

Default pattern:

```
[Display Name (@user)] postID
```

Examples:

```
[Dizzy 🦀 Crab (@dizzycrab)] 1899865564773859555.mp4          ← single media
[Dizzy 🦀 Crab (@dizzycrab)] 1899865564773859555.zip          ← multi-media tweet
  ├─ [Dizzy 🦀 Crab (@dizzycrab)] 1899865564773859555_1.jpg
  ├─ [Dizzy 🦀 Crab (@dizzycrab)] 1899865564773859555_2.jpg
  └─ [Dizzy 🦀 Crab (@dizzycrab)] 1899865564773859555_3.mp4
```

- Files inside a ZIP get `_1`, `_2`, … suffixes
- **Emoji in display names are kept**
- Filesystem-unsafe characters (`\ / | < > * ? : "`) and invisible/zero-width characters are stripped

The pattern is fully customizable in the settings dialog using these tags:

| Tag | Meaning |
|---|---|
| `{user-name}` | Display name (emoji kept) |
| `{user-id}` | Handle after the @ sign |
| `{status-id}` | Tweet ID |
| `{date-time}` | Post time in UTC (custom format supported, e.g. `{date-time:YYYY-MM-DD hh.mm}`) |
| `{date-time-local}` | Post time in your local time zone |
| `{full-text}` | Tweet text |
| `{file-type}` | `photo`, `video`, or `gif` |
| `{file-name}` | Original filename from the media URL |

## What this fork changes

1. **Fixed: "This tweet contains a link, which is not supported by this script."**
   The original script refused to download *any* tweet that had a link card attached — even when the tweet also contained real photos or videos. This fork removes that check; downloads now only fail when the tweet genuinely has no media (link-preview thumbnails are not downloadable media and never were).
2. **English only.** All non-English locales and translated metadata removed (~56 KB smaller).
3. **New default filename** format as described above; the ZIP is named after the base pattern instead of the first file's name.
4. **Emoji preserved** in display names; unsafe characters are stripped instead of being replaced with fullwidth lookalikes.
5. Minor fix: the Markdown history export used a variable from the wrong scope; sanitization is now a shared helper.

## Installation

1. Install a userscript manager:
   - [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Firefox, Safari, Opera)
   - [Violentmonkey](https://violentmonkey.github.io/)
2. Click the raw `twitter-media-downloader-en.user.js` file in this repo — your userscript manager will prompt you to install it.
3. Open x.com and look for the download button on any tweet with media.

> **Upgrading from the original script?** The filename pattern is saved in userscript storage, so your old pattern may carry over. Open **Settings** from the Tampermonkey menu, clear the pattern field (or paste `[{user-name} (@{user-id})] {status-id}`), and save.

## Settings

Open the userscript manager menu → **Settings**:

- Remember download history (with a clear option)
- Always show sensitive content
- Package multiple files into a ZIP
- Custom filename pattern

An **Export History (Markdown)** menu entry saves your download history as a `.md` file with links back to each tweet.

## Notes & limitations

- You must be logged in to X (or have a valid guest token) for the API requests to succeed.
- Link-preview thumbnails on link-only tweets are not media and cannot be downloaded.
- If X changes its internal GraphQL API, the script may need updating.

## Credits & license

Based on [Twitter/X Media Downloader](https://greasyfork.org/en/scripts/529453-twitter-x-media-downloader) by goemon2017, 天音, Tiande, and 人民的勤务员 (ChinaGodMan).

Licensed under the [MIT License](LICENSE).

## Disclaimer

This script is for personal archival use. Respect creators' rights and X's Terms of Service when downloading and sharing media.
