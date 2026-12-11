# Kenar

Kenar is a native Windows desktop companion built in Rust. It adds a configurable top bar, an expandable media notch, and an auto-hiding app dock.

[Privacy policy](https://github.com/Farketmezzz/kenar-releases/releases/latest/download/Kenar-Privacy.txt)

**[Download Kenar for Windows x64](https://github.com/Farketmezzz/kenar-releases/releases/latest/download/Kenar-win-x64-Setup.exe)** · [Release notes](https://github.com/Farketmezzz/kenar-releases/releases)

![Kenar’s compact top bar and centered app dock on the Windows desktop](screenshots/idle.png)

## What Kenar does

- **Top bar** — Open Kenar’s Start menu, system tray, and audio mixer from the top of your screen.
- **Media notch** — Hover over the center of the top bar for artwork, playback controls, and volume. Choose a classic indicator or your own animated GIF.
- **Weather and clipboard** — Check a city forecast from Open-Meteo or reuse copied text and images from Windows clipboard history.
- **App dock** — Pin apps by dragging shortcuts onto the dock, switch to running apps, and hover over an icon to preview its open windows.
- **Per-monitor settings** — Enable the top bar, notch, and dock on the displays you choose. Adjust their size, position, or visibility and choose between solid and glass effects.

## Screenshots

These screenshots show Kenar’s desktop layout, media controls, weather, and per-monitor settings. Windows notification access inside the notch is currently limited to signed development builds.

### Expanded notch and dock

![Windows desktop with Kenar’s expanded media notch and bottom dock](screenshots/all.png)

### Media controls

The expanded notch shows artwork, playback progress, transport controls, and a volume slider for the active media source.

![Close-up of the media notch with artwork, playback controls, and a volume slider](screenshots/music.png)

### Weather

Choose a city to see current conditions and a short forecast from Open-Meteo.

![Weather tab showing current conditions and a three-day forecast](screenshots/weather.png)

### Display settings

Choose which screens use Kenar and toggle each component independently.

![Kenar settings with separate controls for each monitor](screenshots/settings.png)

## Install and update

1. Download and run [`Kenar-win-x64-Setup.exe`](https://github.com/Farketmezzz/kenar-releases/releases/latest/download/Kenar-win-x64-Setup.exe).
2. Press **Ctrl + Alt + K** to open Settings. To check for a new version, go to **Settings → System → Updates** (`Ayarlar → Sistem → Güncellemeler`).

If Kenar is already running when you launch the installer, press **Ctrl + Alt + Q** to quit it first.

Kenar uses the `.nupkg` and `releases.win-x64.json` files for in-app updates.

Found a bug? [Open an issue](https://github.com/Farketmezzz/kenar-releases/issues/new) and include your Kenar version and Windows version.
