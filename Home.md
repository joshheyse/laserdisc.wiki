# laserdisc

Graphics-aware terminal demo recorder. Like [VHS](https://github.com/charmbracelet/vhs), but captures the *real* terminal window — GPU-composited Kitty Graphics Protocol images and all.

## Why laserdisc?

VHS renders inside a headless virtual terminal. It captures ANSI text perfectly but cannot see anything that requires a real GPU-composited window: KGP images, sixel graphics, custom renderer visuals.

laserdisc launches a real kitty terminal, drives input via remote control, and captures frames at the OS level with `screencapture` (macOS), `maim` (X11), or `grim` (Hyprland). What you see is what you get.

| Feature | VHS | laserdisc |
|---|---|---|
| Capture method | Virtual terminal (ttyd) | Real OS window capture |
| KGP / sixel | Not captured | Full fidelity |
| `Screenshot` | N/A (continuous) | Explicit frame capture |
| `Bubble` | N/A | Text annotation overlay |
| `Badge` | N/A | Keystroke badge overlay |
| Mouse commands | N/A | MouseMove, Click, Drag, Scroll |
| Platform | Any (headless) | macOS, X11, Hyprland |

## Installation

### Pre-built Binaries

Download from the [latest release](https://github.com/joshheyse/laserdisc/releases/latest).

### With `go install`

```bash
go install github.com/joshheyse/laserdisc@latest
```

### With Nix

```bash
nix run github:joshheyse/laserdisc -- examples/demo.tape

# Or add to your flake inputs
nix profile install github:joshheyse/laserdisc
```

### From Source

```bash
git clone https://github.com/joshheyse/laserdisc.git
cd laserdisc
go build -o laserdisc .
```

## Quick Start

```bash
# Dry-run the example tape (parses without launching kitty)
laserdisc --dry-run examples/demo.tape

# Record for real
laserdisc examples/demo.tape

# Override platform detection
laserdisc --platform macos examples/demo.tape
```

## How It Works

laserdisc launches kitty itself and owns the PID and socket from birth. It generates a unique socket path, launches kitty with remote control enabled, then uses `kitty @` commands for all interaction. Screenshots are real OS-level pixel captures — not terminal buffer scrapes.

```
CLI
  └── Tape Parser     (parse .tape files)
  └── Executor
        ├── KittySession   (launch + remote control)
        ├── CaptureDriver  (platform-specific screenshot)
        ├── Compositor     (bubble + badge overlays)
        └── Renderer       (ffmpeg → GIF / MP4 / WebM)
```

## Platform Support

| Platform | Capture Tool | Auto-detected via |
|---|---|---|
| macOS | `screencapture -l` | `runtime.GOOS == "darwin"` |
| X11 | `maim` or `import` | `$DISPLAY` |
| Hyprland | `grim` | `$HYPRLAND_INSTANCE_SIGNATURE` |

## Tape Files at a Glance

laserdisc uses `.tape` files — a superset of VHS syntax. Here's a minimal example:

```tape
Output demo.gif
Output demo.mp4

Set App       "htop"
Set Framerate 25
Set KeyDelay  50ms
Set Settle    600ms

# Launch and wait for htop to render
Sleep 3s
Bubble "htop running in kitty" BottomRight
Screenshot

# Sort by memory
Type "M"
Sleep 1s
Badge
Screenshot

# Quit
Type "q"
Sleep 500ms
```

See the **[Tape Syntax](Tape-Syntax)** page for the full command reference — all settings, input commands, mouse commands, overlays, and more.

## Deep Dive

- **[Tape Syntax](Tape-Syntax)** — full `.tape` file reference (all commands, settings, and examples)
- **[Architecture](Architecture)** — system design, component overview, platform drivers, timing model, and rendering pipeline
