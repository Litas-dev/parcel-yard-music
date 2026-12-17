# Parcel Yard Radio - Music Pack

Offline music pack for **Parcel Yard** (Android). Version **1.1.0** adds 30 new lofi tracks to the original 30-track pack. All tracks are instrumental, licensed CC BY 4.0 or CC0 1.0, and sourced from the Free Music Archive.

## Releases

| Pack | Tag | Archive | Tracks | Licence |
|---|---|---|---|---|
| Parcel Yard Radio 1.1.0 | `music-v1.1.0` | `ParcelYard-Music-v1.1.0.zip` | 60 instrumentals | 43 x CC BY 4.0, 17 x CC0 1.0 |
| Parcel Yard Radio 1.0.0 | `music-v1.0.0` | `ParcelYard-Music-v1.0.0.zip` | 30 instrumentals | 26 x CC BY 4.0, 4 x CC0 1.0 |

Release page: https://github.com/Litas-dev/parcel-yard-music/releases/tag/music-v1.1.0

Release assets:

- `ParcelYard-Music-v1.1.0.zip` - OGG Vorbis tracks, `music-manifest.json`, artwork, credits and licence texts.
- `music-manifest.json` - machine-readable pack metadata, track list, licences and per-file SHA-256 values.
- `SHA256SUMS.txt` - archive and manifest checksums.

## Archive contents

```
artwork/cover.png             original cover artwork (CC0)
tracks/NN-title.ogg           60 level-matched stereo OGG Vorbis tracks (44.1 kHz)
music-manifest.json           pack version, track metadata, attribution and SHA-256 per file
MUSIC_CREDITS.md              full track list, artist credits and licence verification
LICENSES/CC-BY-4.0.txt        Creative Commons Attribution 4.0 legal code
LICENSES/CC0-1.0.txt          CC0 1.0 Universal legal code
SHA256SUMS.txt                SHA-256 checksums of every file in the archive
README.md                     this file
```

## Licensing

All 60 tracks come from the Free Music Archive. Each track was individually verified before inclusion. The pack contains 43 CC BY 4.0 tracks and 17 CC0 1.0 tracks. No NC or ND material is included. No track was downloaded from YouTube, Spotify or another streaming service. See [MUSIC_CREDITS.md](MUSIC_CREDITS.md) for the complete list with source URLs, licence URLs and attribution notices.

Tracks were re-encoded from MP3 to OGG Vorbis and loudness-matched for consistent background listening. The cover art was created originally for Parcel Yard and is CC0.

## How the game uses this repository

Parcel Yard's in-game **PARCEL YARD RADIO** downloads the release archive once from this repository, verifies its SHA-256 against the release manifest and GitHub asset digest, checks every archive entry against the expected file list, and installs it atomically into app-private storage. After installation, playback is completely offline. The app checks for newer music packs independently from Android app updates. Pack v1.1.0 replaces an installed v1.0.0 pack while keeping the same first 30 tracks.

## Integrity

Run `sha256sum -c SHA256SUMS.txt` after downloading the release assets.
