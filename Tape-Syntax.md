# Tape Syntax Reference

laserdisc uses `.tape` files to script terminal recordings. The syntax is a
superset of [VHS](https://github.com/charmbracelet/vhs) — all standard VHS
commands work, plus extensions for OS-level capture and overlays.

## Output

Declare output files. Multiple outputs are supported.

```tape
Output demo.gif
Output demo.mp4
Output demo.webm
```

If no `Output` is specified, defaults to `demo.gif` and `demo.mp4`.

## Settings

Configure recording behavior with `Set` directives.

| Directive | Default | Description |
|---|---|---|
| `Set App "cmd"` | *(none)* | Command to run inside the kitty window |
| `Set Framerate 25` | `25` | Output video framerate |
| `Set KeyDelay 50ms` | `50ms` | Delay between individual keystrokes in a `Type` |
| `Set Settle 600ms` | `500ms` | Wait after last keystroke before capture |
| `Set KittyArgs "..."` | *(none)* | Extra CLI args passed to kitty |
| `Set Width 1280` | *(none)* | Window width in pixels |
| `Set Height 720` | *(none)* | Window height in pixels |
| `Set PreRecord "cmd"` | *(none)* | Shell command to run after kitty launches, before recording |
| `Set PostRecord "cmd"` | *(none)* | Shell command to run after recording, before kitty terminates |

## Input Commands

### Type

Type a string character-by-character with `KeyDelay` between each.

```tape
Type "hello world"
Type 'single quotes work too'
```

### Special Keys

```tape
Enter
Tab
Escape
Up
Down
Left
Right
Backspace
Delete
Space
Home
End
PageUp
PageDown
F1 ... F12
```

### Ctrl Sequences

```tape
Ctrl+c
Ctrl+d
Ctrl+z
Ctrl+Space
```

## Timing

### Sleep

Pause execution for a duration.

```tape
Sleep 2s
Sleep 500ms
```

## Mouse Commands

### MouseMove

Move the mouse cursor to absolute coordinates (relative to the window).

```tape
MouseMove 400 300
```

### Click

Left-click at the given coordinates.

```tape
Click 400 300
```

### RightClick

Right-click at the given coordinates.

```tape
RightClick 400 300
```

### Scroll

Scroll up or down by a given amount (default: 3 lines).

```tape
Scroll Up
Scroll Down
Scroll Up 5
Scroll Down 10
```

### Drag

Click-and-drag from one point to another.

```tape
Drag 100 100 400 300
```

## Capture & Overlays

### Screenshot

Capture the current kitty window at the OS level. This is a real pixel capture
(GPU-composited), so KGP images, sixel graphics, and any renderer-specific
visuals are captured at full fidelity.

```tape
Screenshot
```

### Bubble

Add a text annotation overlay to the *next* `Screenshot`. Position is optional
(defaults to `BottomRight`).

```tape
Bubble "Arrow keys to navigate" BottomLeft
Bubble "Welcome!" TopRight
Bubble "Default position"
```

Positions: `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight`

### Badge

Show the last keystroke as a pill badge on the *next* `Screenshot`.

```tape
Down
Badge
Screenshot
```

The badge displays the human-readable key name (e.g., `↓`, `⏎`, `^C`).

## Comments

Lines starting with `#` are comments. Blank lines are ignored.

```tape
# This is a comment
Screenshot  # Inline comments are NOT supported
```

## Complete Example

```tape
Output demo.gif
Output demo.mp4

Set App       "htop"
Set Framerate 25
Set KeyDelay  50ms
Set Settle    600ms
Set Width     1280
Set Height    720

# Launch and wait for htop to render
Sleep 3s
Bubble "htop running in kitty" BottomRight
Screenshot

# Sort by memory
Type "M"
Sleep 1s
Bubble "Sort by memory usage" TopLeft
Badge
Screenshot

# Scroll through processes
Scroll Down 5
Sleep 500ms
Screenshot

# Quit
Type "q"
Sleep 500ms
```
