# Fly Scoreboard

Fly Scoreboard is an OBS Studio plugin for live scoreboard overlays. It provides a dock UI for teams, scores, match stats, timers, chapter-ready event logs, hotkeys, template-folder activation, and local WebSocket control.

The default overlay is plain HTML/CSS/JavaScript. It receives live state from `ws://127.0.0.1:4457` and falls back to `plugin.json` when the socket is unavailable.

[Support development via PayPal](https://www.paypal.com/donate/?hosted_button_id=ZKTLLYY9ADWYQ)

## Highlights

- OBS dock for teams, logos, colors, scores, single stats, and timers.
- Score values are not capped at 999.
- Multiple score/stat rows with per-field visibility.
- Multiple timers with count-up/countdown modes and live overlay rendering.
- Hotkeys for score bumps, visibility toggles, side swapping, and timers.
- Swap-safe overlay data through `team_x`, `team_y`, and `fields_xy`.
- Local WebSocket remote control on `ws://127.0.0.1:4457`.
- Automatic stream/recording event logs with relative or wall-clock timestamps.
- Template folder picker in the dock.
- Modular football overlay with separate scoreboard, fouls, cards, and corners HTML entry points.
- OBS locale files for English and Romanian UI text.
- Release artifacts use the native OBS plugin layout on Windows, macOS, and Linux.

## Preview

<p align="center">
  <picture>
    <img src="docs/assets/img/preview_v2.png" alt="Fly Scoreboard Preview" width="800">
  </picture>
</p>

## Video Tutorials

Watch the tutorials on YouTube, listed from newest to oldest:

1. [Don't Let OBS 33.0.0 Break Your Stream Scoreboards](https://youtu.be/heyZPL03ngA)
2. [How to Code a Sports Scoreboard for Live Streaming](https://youtu.be/5AR-zBoHdOA)
3. [Create Your Own Streaming Live Scoreboards using this Plugin](https://youtu.be/KUtw0wyafqk)
4. [Broadcasting Like the Pros? Here's How to Build Custom Scoreboards Fast](https://youtu.be/vuWZqBWGh8Y)
5. [Update Live Scores in OBS Studio Without Missing a Beat | Fly Scoreboard Plugin](https://youtu.be/GtM2ytRJVEg)
6. [Sports Broadcasting Just Got Easier - OBS Scoreboard Tutorial](https://youtu.be/iVcTWORlmJk)

Older tutorials may show an earlier dock or installation layout. Follow the current [installation](#install) and [quick start](#quick-start) instructions for Fly Score 5.1 and OBS Studio 33.

## Install

Download the latest release from:

https://github.com/mmlTools/fly-scoreboard/releases

### Requirements and plugin locations

Fly Score 5.1 requires OBS Studio 33 or later and Qt 6.10 or later. The build uses the OBS 33.0.0 SDK and the matching OBS dependency packages. Linux CI builds the pinned OBS SDK from its verified source archive, so release builds do not depend on the distribution repository already providing OBS 33. macOS builds require Xcode 26.5 and its SDK. See the [OBS 33 release](https://github.com/obsproject/obs-studio/releases/tag/33.0.0) and [plugin loader source](https://github.com/obsproject/obs-studio/tree/33.0.0/frontend/plugin-manager) for the updated runtime requirements and installation paths.

On Windows, extract the ZIP into `C:\ProgramData\obs-studio\plugins\`. It contains:

```text
fly-scoreboard/
  fly-scoreboard.dll
  data/
    locale/
    templates/
      README.md
      Modular Football/
    websocket-sample.html
```

The Windows installer selects this location by default. For portable OBS, use `<OBS folder>\plugins\fly-scoreboard\` instead. When upgrading from 5.0, remove the old `fly-scoreboard.dll` from `<OBS folder>\obs-plugins\64bit\` after closing OBS, so only one copy loads. Keep your writable templates and match data.

On macOS, install the plugin bundle in `~/Library/Application Support/obs-studio/plugins/`. Linux packages install the binary in `lib/<architecture>-linux-gnu/obs-modules/plugins/` and resources in `share/obs/obs-modules/plugins/fly-scoreboard/`.

The installed templates are read-only starter copies. Follow `templates/README.md` and copy the complete `Modular Football` folder to a writable per-user location before selecting it in the Fly dock. The plugin writes `plugin.json` and team-logo files there.

## Quick Start

1. Copy the included Modular Football template to the writable location recommended in `templates/README.md`.
2. Click **Template Folder...** in the Fly dock and choose that copied template directory.
3. Manually create a local-file Browser Source for `index.html` (scoreboard).
4. Add `fouls.html`, `cards.html`, and `corners.html` as separate Browser Sources when needed.
5. Resize, position, show, and hide every panel independently in OBS.
6. Configure teams, scores, fouls, cards, corners, and timers in the dock, then go live.

All module pages expect `style.css`, `script.js`, and `plugin.json` to live in the same folder.

## Dock Features

The header shows the active template, connection count, **Teams**, **Match stats...**, **Timers...**, and scoreboard visibility controls. Use the center tabs for live match controls; longer lists scroll inside the dock. The content follows the Sources dock surface. Stat rows use subtle borders, alternating shades, and grouped score controls. The footer is an icon-only toolbar: reset, hotkeys, information, choose template folder, and open template folder. Hover an icon for its action or the connection count for its WebSocket address. Reset asks for confirmation.

The Information dialog contains community links, the carousel, and the 30,000-download milestone with a PayPal support link.

### Teams

Set home/guest titles, subtitles, logos, and colors. The overlay runtime also exposes swap-safe teams:

- `team_x`: left-side team
- `team_y`: right-side team

When `swap_sides` is enabled, the runtime maps home/guest into the opposite visual positions automatically.

### Team Stats and Scores

Team stats are home/guest numeric pairs stored in `custom_fields[]`. The first row is the main score by default, but you can add rows for shots, saves, penalties, fouls, or any other numeric stat.

For templates, prefer the swap-safe view:

```html
<div>{{fields_xy[0].x}}</div>
<div>{{fields_xy[0].y}}</div>
```

Scores can be incremented through the dock, hotkeys, or WebSocket commands. They are clamped at zero but have no artificial 999 maximum.

### Single Stats

Single stats are one-value indicators such as `PERIOD`, `ROUND`, `SET`, or possession. Use:

```html
{{single_stats[0].label}} {{single_stats[0].value}}
```

### Timers

Timers support count-up and count-down modes. The overlay computes live values and exposes:

```html
{{timers[0].label}}
{{timers[0].mmss}}
{{timers[0].hhmmss}}
```

Use `fs-if` to guard optional timers:

```html
<div fs-if="timers[1] && timers[1].visible">
  {{timers[1].label}} {{timers[1].mmss}}
</div>
```

## Modular overlays and templates

Click **Template Folder...** in the dock and choose one writable template directory directly. There is no Browser Source or template-selection combo box. OBS sources are created and managed only by the user.

Example:

```text
My Templates/
  Soccer Lower Third/
    manifest.ini
    index.html
    fouls.html
    cards.html
    corners.html
    style.css
    script.js
  Handball Compact/
    manifest.ini
    index.html
    style.css
    script.js
```

Each valid theme folder must contain `index.html` and `manifest.ini`. The manifest is an INI file because Qt can parse it directly and it is easy for users to edit:

```ini
title=Soccer Lower Third
author=Your Name
author_url=https://example.com
description=Compact lower-third scoreboard for soccer streams.
version=1.0.0
```

After a valid directory is chosen, the dock displays its manifest title as plain text, makes it the shared state/resources folder, and ensures a `plugin.json` file exists there. To switch setups, click **Template Folder...** again and choose another template directory.

The plugin does not create, select, rename, resize, or edit Browser Sources. Users manually load each desired HTML entry point into OBS. The pages synchronize because they consume the same WebSocket state and the same folder-local `plugin.json` fallback.

The bundled football package uses `index.html` for the scoreboard, `fouls.html` for fouls, `cards.html` for yellow/red cards, and `corners.html` for corners. Each is a completely separate OBS Browser Source.

## Event Logs

The **Events** tab records score/stat changes, timer starts and pauses, visibility changes, and manual notes. Starting an OBS stream or recording opens a new timestamp file automatically. Choose stream-relative timestamps for chapter markers or wall-clock timestamps for audit logs.

Logs are saved under the plugin configuration directory in `event-logs/`. Remote controllers can also send `start_event_log`, `log_event`, and `stop_event_log` commands.

## Overlay Runtime

The default overlay runtime in `data/overlay/script.js` supports:

- `{{path.to.value}}` placeholders in text nodes and attributes.
- Array indexing like `{{fields_xy[0].x}}`.
- Named football fields such as `{{fields_by_key.fouls.x}}` and `{{fields_by_key.corners.y}}`.
- Attribute ternaries like `{{show_scoreboard ? 'hs-board' : 'hs-board is-hidden'}}`.
- Conditional rendering with `fs-if`.
- Live timer calculation from `remaining_ms`, `last_tick_ms`, `running`, and `mode`.
- WebSocket updates with polling fallback to `plugin.json`.

Supported `fs-if` operators:

- `!`
- `&&`
- `||`
- Parentheses

## WebSocket Remote Control

Connect to:

```text
ws://127.0.0.1:4457
```

Commands are JSON messages. Examples:

```json
{"type":"get_state"}
{"action":"bump_score","index":0,"side":"home","delta":1}
{"action":"set_score","index":0,"side":"away","value":12}
{"action":"timer_start","index":0}
{"action":"timer_pause","index":0}
{"action":"timer_reset","index":0}
{"action":"swap"}
{"action":"show_scoreboard","value":true}
{"action":"log_event","label":"Shot on Goal"}
```

The plugin broadcasts updated state after accepted changes.

See the hosted [Tags & Developer Reference](https://fly-score.streamwid.com/#developer-reference), [External Live Data](https://fly-score.streamwid.com/#live-data), and [Event Logging](https://fly-score.streamwid.com/#event-logging) guides for the full theme and integration workflow.

## Localization

Plugin UI strings are loaded through OBS locale files:

```text
data/locale/en-US.ini
data/locale/ro-RO.ini
```

Most visible dock and dialog text is referenced by keys in code through `fly_i18n(...)`. Add or edit locale entries there when changing user-facing UI text.

## Build From Source

Requirements:

- CMake 3.28+
- Visual Studio 2022 on Windows
- OBS dependencies from `buildspec.json`
- Qt, provided by the OBS dependency setup used by the workflow

### Windows

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64 --config RelWithDebInfo
cmake --install build_x64 --config RelWithDebInfo --prefix release/RelWithDebInfo
```

The GitHub workflow uses:

```powershell
.github/scripts/Build-Windows.ps1 -Target x64 -Configuration RelWithDebInfo
.github/scripts/Package-Windows.ps1 -Target x64 -Configuration RelWithDebInfo
```

### macOS

```bash
cmake --preset macos
cmake --build --preset macos
cmake --install build_macos --config RelWithDebInfo --prefix release/RelWithDebInfo
```

### Ubuntu

```bash
cmake --preset ubuntu-x86_64
cmake --build --preset ubuntu-x86_64
cmake --install build_x86_64 --config RelWithDebInfo --prefix release/RelWithDebInfo
```

## Repository Layout

```text
data/
  locale/
    en-US.ini
    ro-RO.ini
  overlay/
    index.html
    fouls.html
    cards.html
    corners.html
    manifest.ini
    style.css
    script.js
    plugin.json
docs/
  index.html
  pages/
installer/
  fly-scoreboard-installer.nsi
src/
  fly_score_dock.cpp
  fly_score_fields_dialog.cpp
  fly_score_hotkeys_dialog.cpp
  fly_score_logo_helpers.cpp
  fly_score_paths.cpp
  fly_score_plugin.cpp
  fly_score_qt_helpers.cpp
  fly_score_state.cpp
  fly_score_teams_dialog.cpp
  fly_score_timers_dialog.cpp
  fly_score_websocket_server.cpp
  widget.cpp
  include/
```

## Useful Files

- `data/overlay/index.html`: standalone football scoreboard panel.
- `data/overlay/fouls.html`: standalone fouls panel.
- `data/overlay/cards.html`: standalone yellow/red cards panel.
- `data/overlay/corners.html`: standalone corners panel.
- `data/overlay/manifest.ini`: default template metadata shown for the active folder.
- `data/overlay/style.css`: default overlay styling.
- `data/overlay/script.js`: template runtime and WebSocket client.
- `data/overlay/plugin.json`: default/fallback state.
- `data/websocket-sample.html`: browser-based sample remote for WebSocket control.
- `data/locale/*.ini`: OBS locale strings.
- `.github/scripts/Package-Windows.ps1`: Windows ZIP staging and archive layout.

## Local Windows build with Visual Studio 2026

Install CMake 4.2 or newer, then install the **Desktop development with C++** workload in Visual Studio Installer, including the MSVC v180 x64/x86 tools and a Windows 10 or Windows 11 SDK. Installing only the Visual Studio IDE is not sufficient.

You can add that workload from an elevated PowerShell terminal:

```powershell
$vsInstaller = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\setup.exe"
$vsArguments = 'modify --installPath "C:\Program Files\Microsoft Visual Studio\18\Insiders" --add Microsoft.VisualStudio.Workload.NativeDesktop --includeRecommended --passive --norestart'
$vsProcess = Start-Process -FilePath $vsInstaller -ArgumentList $vsArguments -Verb RunAs -Wait -PassThru
$vsProcess.ExitCode
```

Accept the UAC prompt and wait for the elevated installer process. Exit code `0` means success; `3010` means success with a restart required. Exit code `5007` means the installer was not elevated and made no changes.

Configure and build with the dedicated VS 2026 preset:

```powershell
cmake --preset windows-vs2026-x64
cmake --build --preset windows-vs2026-x64
cmake --install build_vs2026_x64 --prefix release/RelWithDebInfo --config RelWithDebInfo
```

The VS 2026 preset uses `build_vs2026_x64/`. GitHub Actions uses the VS 2026 `windows-ci-x64` preset in `build_x64/`. The dedicated local preset keeps its cache separate.

## Build once, release later

1. Commit the version bump and all release changes, then push the commit.
2. In Actions, manually run **Build release packages** on that branch or commit. This runs tests and builds Release packages for Windows x64, macOS Universal, and Ubuntu 26.04 x86_64. Signing and notarization are used when the relevant secrets are configured.
3. Wait for the complete workflow to succeed. Download and test its artifacts if desired.
4. Create and push a matching tag (for example, `5.1.0` or `v5.1.0`) on **that exact commit**.
5. The tag workflow downloads the existing packages, adds SHA-256 checksums, and attaches them to a draft GitHub Release. Review and publish the draft when ready.

Tags do not compile the plugin. Branch pushes and pull requests run formatting/tests only. Artifacts are retained for 90 days, subject to repository retention limits. If a tag is pushed before its build finishes, rerun the failed release job after the manual build succeeds. Missing, expired, mismatched, or incomplete packages fail the release with a clear message. If packages have expired, manually rebuild the same commit and rerun the release job.

## Support

- Issues: https://github.com/mmlTools/fly-scoreboard/issues
- Documentation: https://fly-score.streamwid.com/
- Product page: https://streamwid.com/fly-scoreboard-sports-esports-scoreboard-plugin-for-obs
- YouTube: https://www.youtube.com/@mmltechYT
- X: https://x.com/mmltechYT
- Donate with PayPal: https://www.paypal.com/donate/?hosted_button_id=ZKTLLYY9ADWYQ

## License

MIT License. See `LICENSE`.
