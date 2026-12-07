# Rokid_Max_2
Switch Rokid Max 2 modes
# rokid-mode

A zero-dependency Python CLI tool to switch display modes on **Rokid Max 2** (`04d2:2002`) and **Rokid Max / Air** (`04d2:162f`) AR glasses under Linux—including unlocking the hidden **`3840x1200 @ 90Hz`** Full-SBS mode that cannot be reached via the physical brightness button.

Instead of compiling heavy Rust/C++ toolchains or third-party USB libraries, `rokid-mode` uses Python's standard library (`ctypes`) to talk directly to `libusb-1.0.so.0`, waits for the DisplayPort hot-plug EDID refresh, and automatically configures the resulting resolution and refresh rate on your desktop.

## Supported Modes

The mode naming scheme is chosen according to the following convention <2d|3d>[-1200p][-90hz|-120hz][-halfsbs]: We always start with 2d or 3d and append suffixes only if different from the lowest default

| Command | USB `wValue` | Resolution & Refresh Rate | Description |
| :--- | :---: | :--- | :--- |
| `rokid-mode 2d` | `0` | `1920x1080 @ 60Hz` | Standard 2D mirrored mode |
| `rokid-mode 2d-1200p` | `3` | `1920x1200 @ 60Hz` | Standard 2D mirrored mode |
| `rokid-mode 2d-120hz` | `3` | `1920x1080 @ 120Hz` | Standard 2D mirrored mode |
| `rokid-mode 2d-1200p-120hz` | `3` | `1920x1200 @ 120Hz` | Standard 2D mirrored mode |
| `rokid-mode 3d` | `1` | `3840x1080 @ 60Hz` | Standard Side-by-Side (SBS) 1080p @ 60 Hz|
| `rokid-mode 3d-1200p` | `5` | `3840x1200 @ 60Hz` | Full Side-by-Side (SBS) 1200p @ 60Hz |
| `rokid-mode 3d-1200p-90hz` | `4` | `3840x1200 @ 90Hz` | Full Side-bySide (SBS) @ 90Hz|
| `rokid-mode 3d-halfsbs` | `2` | `1920x1080 @ 60Hz` | Half Side-by-Side (SBS) 1080p @ 60Hz|
| `rokid-mode --raw x` | `x` | `mode x=0-6` | Desired mode x  |
| `rokid-mode reset` | `6` | `reset` | Resets Device completely |

## Supported Desktop Environments

After switching the glasses' firmware mode over USB, `rokid-mode` automatically detects and applies the new EDID profile using whichever tool is available:
* **KDE Plasma (Wayland & X11):** `kscreen-doctor`
* **Sway / wlroots compositors:** `wlr-randr`
* **X11 (XFCE, i3, Openbox, etc.):** `xrandr`
* **GNOME / Other:** Switches the USB hardware mode cleanly; select the new resolution in your desktop display settings if `xrandr`/`wlr-randr` is not installed.

## Requirements

* Python 3.8+ (standard library only; no `pip` packages required)
* `libusb-1.0` (pre-installed on virtually all Linux distributions)

## Installation

1. **Allow non-root USB access via udev:**

   Create `/etc/udev/rules.d/99-rokid.rules`:
   ```udev
   SUBSYSTEMS=="usb", ATTRS{idVendor}=="04d2", ATTRS{idProduct}=="2002", MODE="0666"
   SUBSYSTEMS=="usb", ATTRS{idVendor}=="04d2", ATTRS{idProduct}=="162f", MODE="0666"
   ```

   Reload the udev rules and replug your glasses:
   ```bash
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```

2. **Install the script:**
   ```bash
   mkdir -p ~/.local/bin
   cp rokid-mode ~/.local/bin/rokid-mode
   chmod +x ~/.local/bin/rokid-mode
   ```

## Usage

```bash
rokid-mode 2d               # Return to 1920x1080 @  60Hz 2D
rokid-mode 2d-1200p         # Enter     1920x1200 @  60Hz 2D
rokid-mode 2d-120hz         # Enter     1920x1080 @ 120Hz 2D
rokid-mode 2d-1200p-120hz   # Enter     1920x1200 @ 120Hz 2D
rokid-mode 3d               # Enter     3840x1080 @  60Hz 3D
rokid-mode 3d-1200p         # Enter     3840x1200 @  60Hz 3D
rokid-mode 3d-1200p-90hz    # Enter     3840x1200 @  90Hz 3D
rokid-mode 3d-halfsbs       # Enter     1920x1080 @  60Hz 3D
rokid-mode --raw x          # Force mode x=0-6
rokid-mode reset            # Reset Device completely
```

## Credits

* Reverse-engineered USB control transfer parameters (`0x41`, `0x01`, `wValue = 0..4`, `wIndex = 0x01`) inspired by the open-source [ar-drivers-rs](https://github.com) project.
* Rokid Max 2 (`04d2:2002`) discovery, `3840x1200 @ 90Hz` EDID testing on Debian Sid / KDE Plasma 6, and script co-development with **Google Gemini**.

## License

MIT / CC0 (Public Domain) — free to use, modify, and distribute.
