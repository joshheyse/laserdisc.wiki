# Architecture

## Overview

laserdisc records terminal demos by launching a real terminal emulator (kitty),
driving input via its remote control protocol, and capturing frames at the OS
level using platform-native screenshot tools. This means everything the terminal
renders — including Kitty Graphics Protocol (KGP) images, sixel graphics, and
GPU-composited visuals — is captured at full fidelity.

## Why Not VHS?

[VHS](https://github.com/charmbracelet/vhs) runs commands inside a headless
virtual terminal (ttyd) and renders frames by compositing text and cursor layers
synthetically. It never touches a real terminal emulator window.

**What VHS captures:** ANSI/VT escape sequences — colors, text, cursor movement.

**What VHS cannot capture:** Anything requiring a GPU-composited terminal — KGP
images, sixel graphics, renderer-specific visuals. KGP content is simply absent
from VHS output.

laserdisc fills this gap.

## Component Architecture

```
CLI (internal/cli/)
  └── Tape Parser (internal/tape/)
  └── Executor (internal/executor/)
        └── KittySession (internal/session/)
              └── kitty @ send-text   (input delivery)
              └── kitty @ ls          (window ID / geometry)
        └── CaptureDriver (internal/capture/)
              ├── MacOSCapture    → screencapture -l <windowID>
              ├── X11Capture      → maim --window <xwindow-id>
              └── HyprlandCapture → hyprctl clients + grim
        └── MouseDriver (internal/mouse/)
              ├── MacOSMouse      → cliclick
              ├── X11Mouse        → xdotool
              └── HyprlandMouse   → ydotool
        └── WindowManager (internal/wm/)
              ├── MacOSWM         → AppleScript / system_profiler
              ├── X11WM           → xdotool
              └── HyprlandWM     → hyprctl
        └── Compositor (internal/compositor/)
              ├── text bubble overlay
              └── keystroke badge overlay
        └── Renderer (internal/renderer/)
              └── ffmpeg → GIF / MP4 / WebM
```

## Launch Model

Instead of enumerating windows or guessing focus, laserdisc launches kitty
itself and owns the PID and socket from birth:

1. Generate a unique socket path: `unix:/tmp/laserdisc-<pid>.sock`
2. Launch kitty with `--listen-on <socket> --override allow_remote_control=yes`
3. Poll until the socket exists
4. Use `kitty @ --to <socket>` for all remote control operations

`kitty @ ls` returns full JSON including the OS window ID, geometry, and PID.
The `platform_window_id` is fed directly to the platform capture tool.

## Platform Capture Drivers

| Platform | Tool | Window ID Source |
|---|---|---|
| macOS | `screencapture -l <id>` | `kitty @ ls` -> `platform_window_id` |
| X11 | `maim --window <id>` | `kitty @ ls` -> `platform_window_id`, fallback `xdotool` |
| Hyprland | `grim -g "X,Y WxH"` | `hyprctl clients -j` matched by PID |

Auto-detection order: `$HYPRLAND_INSTANCE_SIGNATURE` → `$DISPLAY` → macOS
(see `internal/platform/`).

## Timing Model

laserdisc uses a pure timing model — no flaky wait-for polling:

- **KeyDelay** (default 50ms): Delay between individual characters in a `Type`
- **Settle** (default 500ms): Wait after the last keystroke before capture
- **Sleep**: Explicit pauses in the tape script

## Rendering Pipeline

1. Captured PNG frames are composited with overlays (bubbles, badges) using
   [gg](https://github.com/fogleman/gg)
2. Frames are assembled into an ffmpeg concat demuxer playlist with hold durations
3. GIF output uses a two-pass palette generation for quality
4. MP4 output uses H.264 with yuv420p pixel format for compatibility
5. WebM output uses VP9

## Future: Additional Input Drivers

The architecture is designed for swappable input drivers:

- **KittyDriver** (current): `kitty @ send-text` — direct kitty remote control
- **TmuxDriver** (planned): `tmux send-keys` — for tmux-hosted apps
- **NvimDriver** (planned): `nvim_input` / `nvim_feedkeys` via RPC — for neovim plugins
