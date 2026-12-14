# ElecWhat - Simple desktop WhatsApp client for Linux
<p align="center">
<img width="400" alt="elecwhat" src="https://github.com/user-attachments/assets/3a352d5b-04a8-4e90-a063-330b706d096c" />
</p>

## Features
* Desktop notifications
* Calls / Videos calls working (you need to join WhatsApp Web Beta)
* Tray icon with unread count, [custom tray icons](#custom-icons)
* Custom keyboard shortcuts ([default](https://github.com/piec/elecwhat/blob/master/src/keys.mjs))
* Custom CSS
* Spellcheck
* [Command line](#command-line) & [D-Bus](#d-bus) interface to show/hide/toggle window
* Opens `whatsapp://` links
* Dock unread count badge
* Very stable, I have been running it for 1+ year without crash/freeze
* Can be trusted:
  * Code easy to review - ~1200 lines of code currently in src*
  * Automatically built by GitHub Actions (CI)
* Preserve window position
* [Custom user scripts](#user-scripts)
* Supports Wayland or X11
* Translated in English, French, German, Italian and Portuguese

## Install

### Ubuntu/Kubuntu:
* [Snap](https://snapcraft.io/elecwhat)
* **or** [Buildkite deb]
* **or** .deb file in [Releases]
* **or** AppImage in [Releases] with `--no-sandbox` because of [issue]
* **or** Flatpak in [Releases]

### Arch Linux:
* [AUR package]: `yay -S elecwhat-bin`
* **or** Pacman package in [Releases]
* **or** AppImage in [Releases]
* **or** Flatpak in [Releases]

### Debian:
* [Buildkite deb]
* **or** .deb file in [Releases]
* **or** AppImage in [Releases]
* **or** Flatpak in [Releases]

### Fedora:
* [Buildkite rpm]
* **or** rpm file in [Releases]
* **or** AppImage in [Releases]
* **or** Flatpak in [Releases]

## Configuration

The file is [JSONC](https://code.visualstudio.com/docs/languages/json#_json-with-comments):
JSON with `//` and `/* */` comments and trailing commas allowed.

`config.json` in the config directory:
* `~/.config/elecwhat/`
* snap: `~/snap/elecwhat/current/.config/elecwhat/`
* flatpak: `~/.var/app/fr.carru.elecwhat/config/elecwhat/`

An invalid file is reported at startup, with the choice to continue with the default config or quit.

```jsonc
{
  "log-level": "info",
  "notification-prefix": "elecwhat - ",

  "quit-on-close": false, // default: true on GNOME, false elsewhere
  "show-at-startup": false,
  "close-chat-on-hide": true, // close the open chat when the window is hidden

  "dbus": true,
  "register-url-scheme": true, // handle whatsapp:// links
  "refresh-autostart": true, // keep the "Start on login" entry up to date

  "url": "https://web.whatsapp.com/",
  "retry-interval": 15000, // ms between retries

  "menu-bar": true,
  "menu-bar-auto-hide": true,

  "keys": {
    "C ArrowDown": {
      "whatsappAction": "GO_TO_NEXT_CHAT"
    }
  },
  "esc-toggle-window": false,

  "css": [
    "span { font-size: small !important; }",
    "https://gist.githubusercontent.com/piec/3f9a198a7694f1df37895ee3faee9b6e/raw/whatsapp-test.css",
    "file://~/mysheet.css"
  ],

  "spellcheck": true,
  "spellcheck-languages": ["en-US", "fr"],

  "user-agent": "...",
  "open-dev-tools": false,

  "scripts": [
    // <config directory>/user-scripts/myscript.js
    "${userData}/user-scripts/myscripts.js"
  ],
  "icons-directory": "..."
}
```
## Command line

Run on an already running instance:
* `elecwhat` or `elecwhat --show`: show the window
* `elecwhat --hide`, `elecwhat --toggle`, `elecwhat --quit`
* `elecwhat whatsapp://send?phone=...`: open a `whatsapp://` link

Other options:
* `--log-level=debug` (`trace`, `debug`, `info`, `warn`, `error`)
* `--ozone-platform=wayland` or `--ozone-platform=x11`: force Wayland or X11

(snap: `elecwhat`, flatpak: `flatpak run fr.carru.elecwhat`)

## D-Bus

Name `fr.carru.elecwhat`, object `/fr/carru/elecwhat`, interface `fr.carru.elecwhat`, methods:
* `Show`: show and raise the window
* `Hide`: hide the window
* `ToggleVisibility`: show or hide the window, returns whether it is now visible
* `Visible`: returns whether the window is visible
* `Quit`: quit the app

For example, to bind a global shortcut to:
```
gdbus call --session --dest fr.carru.elecwhat --object-path /fr/carru/elecwhat --method fr.carru.elecwhat.ToggleVisibility
```

## User scripts

JavaScript files run in the WhatsApp Web page once it is loaded.

They must be in `user-scripts/` in the config directory
and listed in `scripts` in `config.json`, where `${userData}` is replaced by the config directory.

## Custom icons

Tray icons are read from `user-icons/` in the config directory (or `icons-directory`). The naming scheme is based on WhatsApp Web favicon urls:
* `app.png` during startup
* `favicon.png` when there is no unread
* `f01.png` where fXX.png is the number of unread

See [examples](https://github.com/piec/elecwhat/issues/30#issuecomment-3470456738).


## Build from source

```
npm ci
npm start                       # run from the checkout
npx electron-builder --linux dir   # or AppImage, deb, rpm, pacman, tar.xz, snap
./build-flatpak.sh --install    # flatpak, see flatpak/
```

## Not planned
* Multi account
* Complex features
* Other OS support, official apps already exist. Porting would probably be easy though thanks to electron.

[Buildkite deb]: https://buildkite.com/organizations/piec/packages/registries/elecwhat-deb
[Buildkite rpm]: https://buildkite.com/organizations/piec/packages/registries/elecwhat-rpm
[Releases]: https://github.com/piec/elecwhat/releases
[AppIndicator]: https://extensions.gnome.org/extension/615/appindicator-support/
[issue]: https://github.com/electron/electron/issues/41066
[AUR package]: https://aur.archlinux.org/packages/elecwhat-bin
