# Linux Installation

This page explains how to run **Skibidi Toilet Defense — Sigma Edition** on Linux (Ubuntu/Debian/Fedora/Arch and derivatives).

## Download

Grab the latest `Skibidi_Toilet_Defense_Linux.zip` from the [Releases](https://github.com/athallajovian9-cyber/Skibidi_Toilet_Defense-PC/releases) or the repo root.

## Extract

```bash
unzip Skibidi_Toilet_Defense_Linux.zip -d SkibidiDefense
```

Or on most desktop environments: right-click the zip → **Extract Here**.

The extracted folder contains the full Electron app — no installer needed.

## Run

```bash
cd SkibidiDefense
chmod +x "Skibidi Toilet Defense"
./"Skibidi Toilet Defense"
```

If the file doesn't have execute permission:
```bash
chmod +x "Skibidi Toilet Defense"
```

### Desktop shortcut (optional)

Create a `.desktop` file:

```ini
[Desktop Entry]
Name=Skibidi Toilet Defense
Exec=/path/to/SkibidiDefense/Skibidi Toilet Defense
Icon=/path/to/SkibidiDefense/icon.png
Type=Application
Categories=Game;
```

Place it in `~/.local/share/applications/` or on your desktop.

## System Requirements

- **OS:** Linux x86_64 (Ubuntu 18.04+, Fedora 30+, Arch, etc.)
- **Display:** X11 or Wayland (Electron handles both)
- **RAM:** 512 MB minimum, 1 GB recommended
- **Storage:** ~200 MB (extracted)
- **GPU:** Any GPU with OpenGL support (software rendering works but is slow)

The game is a single-file HTML5 game bundled inside Electron. No internet connection required after download.

## Troubleshooting

### Game won't launch / black screen

```bash
# Run from terminal to see errors
cd SkibidiDefense
./"Skibidi Toilet Defense" --enable-logging 2>&1 | head -50
```

Common fixes:
- **Missing library:** `sudo apt install libgtk-3-0 libnss3 libxss1 libasound2`
- **GPU issues:** Try `./"Skibidi Toilet Defense" --disable-gpu`
- **Wayland issues:** Force X11: `GDK_BACKEND=x11 ./"Skibidi Toilet Defense"`

### Sound doesn't work

```bash
# PulseAudio
pactl list sinks short

# PipeWire
pw-dump | grep active
```

Make sure your system audio is working. The game uses the Web Audio API through Electron.

### Game is laggy

- Close other Electron/Chrome apps (they share Chromium)
- Try `--disable-gpu` if GPU compositing is the bottleneck
- Reduce system load — the game runs at 60fps and needs a responsive main thread

### File permission denied

```bash
chmod +x "Skibidi Toilet Defense"
```

If on a read-only filesystem (USB, mounted ISO):
```bash
cp -r SkibidiDefense ~/Games/
cd ~/Games/SkibidiDefense
chmod +x "Skibidi Toilet Defense"
./"Skibidi Toilet Defense"
```

## What's different from Windows

Nothing gameplay-wise. The Linux build is the same Electron app with the same `index.html` game file. The only difference is the binary — Linux uses the Linux Electron runtime instead of the Windows `.exe`.

Your save data, settings, and leaderboard are stored in:
```
~/.config/skibidi-toilet-defense/
```

## Running from the HTML file directly

If you don't want Electron, you can open the game HTML directly in any browser:

```bash
# Extract the zip, then:
xdg-open resources/app/index.html
# Or in Firefox:
firefox resources/app/index.html
# Or in Chromium:
chromium resources/app/index.html
```

This works but you lose the standalone app window, fullscreen mode, and some Electron features.

## Uninstall

Just delete the extracted folder:

```bash
rm -rf SkibidiDefense
```

No system-wide changes were made. Save data in `~/.config/skibidi-toilet-defense/` can be kept or removed.
