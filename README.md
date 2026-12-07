# Исходники ffmpeg для LB Convert / ffmpeg sources for LB Convert

LB Convert (Convert by Laterbee) ships static ffmpeg 9.1 builds licensed under **GPL v3** as a separate program inside the app.
This repository provides the corresponding source code, as required by GPL v3 §6(d).

Release [`ffmpeg-9.1`](../../releases/tag/ffmpeg-9.1):

| File | What |
|---|---|
| `ffmpeg-9.1-macos-arm64-riedl.zip`, `ffmpeg-9.1-macos-x86_64-riedl.zip` | Binaries for Mac (builds by Martin Riedl, ffmpeg.martin-riedl.de) |
| `ffmpeg-9.1-essentials_build.zip` | Binary for Windows (build by Gyan, github.com/GyanD/codexffmpeg) |
| `ffmpeg-9.1-sources-common.tar` | FFmpeg n9.1 source (with signature), x264, lame, openjpeg |
| `ffmpeg-9.1-sources-riedl.tar` | All libraries of the Mac builds and the build script |
| `ffmpeg-9.1-sources-gyan.tar` | Libraries of the Windows build, media-autobuild_suite and patches |
| `SOURCES.txt` | Every file with its upstream address, sha256 and size |
| `SHA256SUMS.txt` | Checksums of all files and of every file inside the tars |

Known gap (Windows build): sources of some MSYS2 libraries (zlib, libxml2, gnutls, bzip2, xz and others) are not yet included because the builder does not publish their exact versions; see `SOURCES.txt`. We have asked for them and will add them here.

Licence of ffmpeg: GPL v3 (`COPYING.GPLv3`). Questions: open an issue in this repository.
