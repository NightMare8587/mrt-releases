# mrt

Pre-built binaries of the `mrt` command-line tool: a pre-release audit and ANR detection for Android and Flutter apps.

This repository only hosts release downloads. The source is not published here.

## Install

macOS / Linux (Homebrew):

```
brew install NightMare8587/tap/mrt
```

macOS / Linux (script):

```
curl -fsSL https://mrt-web-production.up.railway.app/install.sh | sh
```

Windows: download the `.zip` for your CPU from the [latest release](../../releases/latest) and put `mrt.exe` on your PATH.

Each release lists SHA-256 checksums in `checksums.txt`. Then run `mrt audit .` in your project.
