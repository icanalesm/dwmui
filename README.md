# dwmui

Desktop layer around [my fork of dwm](https://github.com/icanalesm/dwm). dwm is only the window manager; dwmui provides the rest that dwm's keybinds and system events rely on, e.g., status bar updates, on-screen displays (desktop notifications) and desktop actions such as screenshots.


## Scope

dwmui is one of the pieces of my graphical setup:

* Window manager: [my fork of dwm](https://github.com/icanalesm/dwm)
* Desktop layer: dwmui
* Separate programs, such as the terminal ([my fork of st](https://github.com/icanalesm/st)), the application launcher ([my fork of dmenu](https://github.com/icanalesm/dmenu)) and the screen locker ([my fork of slock](https://github.com/icanalesm/slock))

dwmui calls the separate programs when needed, but it does not include them. Per-machine and per-user settings stay in dwm's `config.h` or in the user's configuration files.


## Components

The components are scripts named `dwmui-<component>`. There are two kinds of components.

### Status components

Status components provide system information to the UI elements. The UI elements are the status bar and on-screen displays. The status components are:

* `dwmui-backlight`: screen and keyboard backlight
* `dwmui-battery`: battery and power source
* `dwmui-rfkill`: wifi and bluetooth
* `dwmui-volume`: volume

Each status component updates the following UI elements:

| Component | Status bar | On-screen display | Updated by |
|---|---|---|---|
| `dwmui-backlight` | | ✓ | dwm keybinds |
| `dwmui-battery` | ✓ | | udev rules (change of power source) |
| `dwmui-rfkill` | ✓ | | udev rules (enable/disable wifi and bluetooth) |
| `dwmui-volume` | ✓ | ✓ | dwm keybinds |

The whole status bar can also be updated manually with `MODKEY`+`Shift`+`b`.

### Actions

Actions are called directly by dwm's keybinds (or other programs) to perform a task:

* `dwmui-screenshot`: take a screenshot of the whole screen, a region or a window, and save it to a file or copy it to the clipboard (see the usage in the script)


## Requirements

dwmui has the following dependencies:

* [dwmblocks-async](https://github.com/UtkarshVerma/dwmblocks-async) as status bar
* A notification server for on-screen displays
* Status components:
    * [brightnessctl](https://github.com/Hummer12007/brightnessctl) for backlight information
    * [`wpctl`](https://pipewire.pages.freedesktop.org/wireplumber/tools/wpctl.html)([wireplumber](https://pipewire.pages.freedesktop.org/wireplumber)) for volume information
* Actions:
    * [maim](https://github.com/naelstrof/maim), [xclip](https://github.com/astrand/xclip) and [xdotool](https://github.com/jordansissel/xdotool) for screenshots


## Design

`dwmui-adm` is the entry point for updating the UI elements. Callers (e.g., dwm's keybinds and udev rules) pass it the component and device that changed (e.g., `dwmui-adm volume @DEFAULT_AUDIO_SINK@`), and `dwmui-adm` updates the corresponding UI elements:

* Status bar: `dwmui-adm` sends dwmblocks-async the [signal](https://github.com/UtkarshVerma/dwmblocks-async?tab=readme-ov-file#signalling-changes) of the device's block, and dwmblocks-async calls the component script to obtain the new information
* On-screen display: `dwmui-adm` calls the component script to show it

`dwmui-adm statusbar` updates all the blocks of the status bar.

Actions do not use `dwmui-adm`; they are called directly.

### udev rules

dwmui can be called from udev rules to show/update UI elements when certain events are triggered. The `RUN` key is used to call `dwmui-adm` (passing the component and device name as parameters). For example, the following rule matches (with the `KERNEL` key) a battery with name `BAT0`:
```
ACTION=="change", SUBSYSTEM=="power_supply", KERNEL=="BAT0" RUN+="/usr/local/bin/dwmui-adm battery %k"
```
and the following rule matches (with the `ATTR{name}` key) a wifi device with name `phy0`:
```
ACTION=="change", SUBSYSTEM=="rfkill", ATTR{name}=="phy0", RUN+="/usr/local/bin/dwmui-adm rfkill %s{name}"
```

See `udev(7)` for information about udev rules.


## Configuration

Configuration is done via the `config.mk`, `dwmui-adm`, `99-dwmui.rules` and action files.

### `config.mk`

This file is where the installation options are specified. By default, installation is done under `/usr/local`.

### `dwmui-adm`

The `signal_dwmblocks` function sends dwmblocks-async the signal to update the corresponding block. This function must be configured to match the device with the signal specified in the [configuration of dwmblocks-async](dwmblocks-async/config.h).

### `99-dwmui.rules`

Configure here the rules to match devices whose status is to be displayed. Use the `RUN` key to call `dwmui-adm` (passing the component and device name as parameters)

### Actions

The options of each action are set at the top of its script (e.g., the directory where `dwmui-screenshot` saves the screenshots and the delay before taking a screenshot of a window).


## Installation

```
git clone https://github.com/icanalesm/dwmui.git
cd dwmui
```

Set the desired configuration, then install

```
sudo make install
```

To uninstall

```
sudo make uninstall
```

### Status bar

dwmblocks-async is installed separately. From the directory where dwmui was cloned, clone dwmblocks-async, replace its `config.h` with [`dwmblocks-async/config.h`](dwmblocks-async/config.h) and install it

```
git clone https://github.com/UtkarshVerma/dwmblocks-async.git
cp dwmui/dwmblocks-async/config.h dwmblocks-async/config.h
cd dwmblocks-async
sudo make install
```

Then, start it before dwm in `~/.xinitrc`, e.g.,

```
...
dwmblocks &
...
exec dwm
```
