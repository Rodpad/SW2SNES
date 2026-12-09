# SW2SNES

A Super Nintendo emulator for the Nintendo Switch 2, running as a homebrew app
from **hbmenu** under [kaiHEN](https://github.com/ouncebrew/kaihen). It uses the
**Snes9x** core with the [SW2NES](https://github.com/Rodpad/SW2NES) front end:
native C++ with OpenGL ES, built with devkitPro and the Switch 2 devkit
([ounce-devkit](https://github.com/ouncebrew/ounce-devkit)).

No game ROMs are included or provided.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b6233b79-10ad-48e5-9808-d9840623eb1f" />

## Installing

1. Set up kaiHEN on your Switch 2 so that hbmenu runs.
2. Copy `sw2snes.nro` from the latest release to `/switch/sw2snes/sw2snes.nro`
   on the SD card.
3. Copy your games (`.sfc`, `.smc`, `.fig`, `.swc` or `.zip`) to `/roms/snes` on
   the SD card. SW2SNES creates this folder on its first launch. A different
   folder can be chosen in Settings > ROM folder.
4. Launch **SW2SNES** from hbmenu.

Settings, saves and play time are kept in `/switch/sw2snes/` on the SD card.

### Updating

SW2SNES checks for a new version each time you open it, as long as your Switch 2 is
connected to the internet. When one is available, you can download and install it
right there in the app, and it restarts on the new version.

You can also check yourself at any time: go to **Settings → App → Check for updates**.
In the same place you can choose **Stable** (tested releases) or **Preview** (new
features earlier), and turn the check at launch on or off.

Your settings, saves, save states and play time are never touched by an update.

If your copy is older and can't update itself, download `sw2snes.nro` from the
[latest release](https://github.com/Rodpad/SW2SNES/releases/latest) and copy it over
`/switch/sw2snes/sw2snes.nro` on your SD card (close SW2SNES first if you copy it over FTP).

## Features

- **Browse your collection** as a list or a grid, with favourites, recent games, search and
  sorting. Download cover art and game details from [ScreenScraper](https://www.screenscraper.fr)
  directly on your Switch 2. In the details view, turn the 3D box with the right stick or by touch.
  Press the right stick to change views.
- Snes9x (libretro), including its enhancement-chip support (SuperFX, SA-1, DSP-n, CX4, S-DD1, SPC7110 and others)
- Hi-res and interlaced modes (512 wide, 448/478 high)
- **Responsive controls:** reduce input delay with run-ahead and frame delay settings.
- **Smooth display:** use 120 Hz on the Switch 2 screen or a compatible TV or monitor
  when docked. PAL games can also use VRR on supported handheld and docked displays.
- **Rewind and fast-forward:** hold ZL to rewind, and hold ZR to speed the game up (or set it to
  toggle). Pick the game speed in Settings, from 1.5x to 4x. You can also move
  fast-forward to another button in the button mapping screen.
- **Picture filters:** choose CRT-Royale (lite), CRT-Geom, CRT-Lottes, CRT-Easymode, CRT-Aperture,
  zfast CRT, LCD grid, Scale2x, Scale3x, Scale4x, sharp bilinear, bilinear
- **Classic video look:** simulate composite or S-Video, with optional dot crawl.
- **Picture adjustments:** add screen curvature, rounded corners or a vignette, and adjust brightness.
- **Motion at 120 Hz:** use Framegen for smoother movement, CRT beam simulation for a
  classic display effect, or BFI for sharper motion when docked. PAL games support BFI and
  Framegen when VRR is available on the Switch 2 screen or a compatible docked display.
- **PAL games:** play 50 Hz games at their intended speed, with VRR pacing on supported displays.
- **Picture size:** adjust the aspect ratio, scaling and overscan crop.
- **TV borders:** frame the game in one of 10 TV overlays by Duimon, from a classic grille
  to a RetroArch-style set, with night versions for a darker room. Each border sets up the matching
  picture effects and fits the game into the screen for you. Choose one in Picture settings, for
  all games or just one.
- **Save your progress:** use four save-state slots per game, in-game saves and optional Quick-resume when you return.
- **Two-player controls:** customise buttons and turbo for each player.
- Game list with All / Favourites / Recent tabs, search, sorting (name, last played, date added),
  Last Played dates and time played; games are found in subfolders of the ROM folder too
- Touch on every screen (tap, hold to highlight, drag to scroll), with an on-screen Menu button
  during play; UI size Normal (larger, easier to tap) or Compact
- **Themes:** choose Dark, Light, Black, Blue, Purple, Red, Green, Orange, Retro or Retro Colour.
- Button remapping screen per player (all games, or one game), including turbo and stick directions
- Single Joy-Cons held sideways work as a controller, with position-based button hints
- Game Genie and Pro Action Replay codes (on-screen editor)
- **ZIP support:** play a `.sfc` or `.smc` game inside a `.zip` file.
- **Make settings your own:** use global settings or customise individual games, with advanced options when needed.

## Controls

| Switch 2 | SNES / app |
| --- | --- |
| D-pad / left stick | D-pad |
| A, B, X, Y | SNES A, B, X, Y (default) |
| L, R | SNES L, R (default) |
| + / − | Start / Select |
| L + R + stick press | In-game menu (press again to close); SL + SR + stick press on a single Joy-Con |
| ZL (hold) | Rewind |
| ZR | Fast-forward |

Buttons can be remapped per player in Settings > Sound & controls (or for one game from
the in-game Controls tab), including turbo.

In the game list:

| Switch 2 | Game list |
| --- | --- |
| A | Play the highlighted game |
| L / R | All / Favourites / Recent |
| ZL / ZR | Page up / down (hold to keep paging) |
| Left stick press | Next sort order (name, last played, date added) |
| Right stick press | Next view: List & details, List, Grid & details, Grid |
| − / + | Favourite / Search |
| Y / X | Refresh / Settings |
| B | Exit (press twice) |

The list and the grid wrap round: past the first or last game, the D-pad stops on the header row
(tabs, search, sort) or the footer buttons, then carries on round. On a single Joy-Con, SL switches
tabs and SR pages down. Everything can also be tapped; drag to scroll, flick to glide.

## Building

The menu, graphics and box art code is shared with the other SW2 emulators in
[SW2UI](https://github.com/Rodpad/SW2UI), included as the `sw2ui/` submodule: clone with
`git clone --recursive`, or run `git submodule update --init` in an existing clone.

Requirements: [devkitPro pacman](https://devkitpro.org/wiki/devkitPro_pacman) with
`switch-dev`, `switch-freetype`, `switch-zlib`, `switch-curl` and `switch-mbedtls`, and the Switch 2 devkit
(`sh install.sh` from ounce-devkit).

```sh
export DEVKITPRO=/opt/devkitpro
make
```

This builds `sw2snes.nro`.
Box art downloads use [ScreenScraper](https://www.screenscraper.fr) and need a ScreenScraper
developer account, which is not in this repository: put `devid=...` and `devpassword=...` on two
lines in `~/.config/sw2/screenscraper.txt` and run `tools/make_ss_dev.sh`, which writes the
ignored `source/ss_dev.h`. Without it the app builds and runs but cannot download box art.
 `tests/host_build.sh` builds a host (Mac/Linux) test of
the core bridge under AddressSanitizer.

## Layout

| Path | Contents |
| --- | --- |
| `source/` | The app: menus, settings, game loop, video (OpenGL ES), audio, input, rewind |
| `romfs/shaders/` | Picture shaders (GLSL ES) and the NTSC encoder/decoder |
| `native/bridge_snes9x.cpp` | C interface to Snes9x (frames, audio, states, cheats) |
| `third_party/snes9x` | Snes9x (from libretro/snes9x, see `SOURCE.txt`) |
| `tests/` | Host tests for the core bridge |
| `licenses/` | Licences of the bundled components (also inside the app) |

## Licence

SW2SNES's own code (everything outside `third_party/`) is under the MIT licence
(see `LICENSE`). **Snes9x is not free software for commercial use**: its licence
allows free non-commercial use and distribution only, so SW2SNES as a whole may
only be used and distributed non-commercially. See `licenses/snes9x-LICENSE.txt`.

It also includes:

- libretro-common (MIT)
- Roboto (Apache 2.0) and Source Code Pro (SIL OFL 1.1) fonts
- libounce and libnx (ISC), libkaihen (ISC), OunceVK / Mesa (MIT), mimalloc (MIT),
  FreeType (FTL), HarfBuzz (MIT), libpng, zlib, minizip (zlib licence) and bzip2
- curl (curl licence), Mbed TLS (Apache 2.0), stb_image (MIT / public domain) and the
  Mozilla CA certificates (MPL 2.0), for downloading box art and game details

- TV borders by Duimon, included unmodified under CC BY-NC-ND 4.0 (see `licenses/Duimon-TV-overlays.txt`)
- Date formats from the Unicode CLDR (Unicode licence)

Their licence texts are in `licenses/`.
