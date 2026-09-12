# Settings Reference

Every settings screen in RiptOPL, grouped by menu. The tables list each option exactly as it
appears in the UI, with its values and a brief description. Options that open a sub-screen are marked
**\[sub-screen\]**. Options that exist only in per-game context are on the
[Per-game Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) page.

**Where settings live**

RiptOPL's master settings use `settings_riptopl.cfg` (with migration from
`conf_riptopl.cfg`). That filename is separate from stock OPL's master config, but
`conf_network.cfg`, app lists, per-game configuration and support files can still be shared.
Favorites import from uOPL/wOPL is **one-way**: the next write saves RiptOPL's own `OFAV`
format to `favourites.bin`, which those loaders cannot read back. Keep an original copy if
you use them too. The settings home follows boot-directory discovery or **Custom Settings Path**;
do not assume it is always `mc0:/OPL/`.

**i Page return retention**

Opening Start or Settings remembers the game/source page you paused on. Returning keeps that page
selected while it is still visible; RiptOPL falls back to the first visible page only when the old
page was disabled or removed.

<a name="general-settings"></a>

## General Settings

Reached via **Settings → General Settings**. Contains launch-path helpers, global Neutrino
configuration, housekeeping options, and — below their own splitters — the prefix paths and cache sizes.
The PS1/BDMA plumbing now lives on its own [PS Emulation Settings](#vcd-settings) page.

| Option | Values | Description |
| --- | --- | --- |
| Debug Colors | Off / On | Draws colored debug overlays on the screen. For developers; leave off in normal use. |
| PS2 Logo | Off / On | Shows the regional PS2 logo animation before launching a game (only when the disc signature matches the console region). |
| IGR Path | text (path) | Path to a custom ELF that is loaded instead of returning to the browser on an in-game reset (IGR). Leave blank to return to the browser. Hint: *Boots custom ELF after an IGR.* See [In-Game Reset](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/In-Game-Reset). |
| Default Loader Core | \<OPL\> / Neutrino | Global default core for games whose per-game *Loader Core* is set to *Default*. *\<OPL\>* (the default) is the native EE core; *Neutrino* chains the external `neutrino.elf`. A per-game choice always overrides this. See [Neutrino Core](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino). |
| Neutrino Launch Args | \[sub-screen\] | Opens the structured global [Neutrino Args](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino) editor. Flags set here apply to every game that uses the Neutrino core unless overridden per-game. Prefix a flag with `$` to disable it without deleting it. |
| Neutrino Device | Auto / Memory Card / USB / MX4SIO / MMCE / HDD (exFAT) / HDD (APA) / Game's Device / iLink | Which device *type* to scan for `<root>:/neutrino/neutrino.elf`. *Auto* probes the active game device first, then a legacy custom path, then mc0 and mc1. *Game's Device* probes the game's own device *only* — there is no memory-card fallback, so a miss aborts the launch with a "not found" message. Choose a specific type if your ELF is on USB, iLink, MMCE, or an HDD. See [Neutrino Core](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino). |
| Neutrino Video | Off / 240p / 480p / 1080i x1 / 1080i x2 / 1080i x3 | Global default for Neutrino's `-gsm` video mode. Games whose per-game *Neutrino Video* picker is left on *Default* follow this value. Off by default (no forced mode). See [Neutrino Core](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino). |
| Neutrino GSM Compatibility | Off / Type 1 (GSM/OPL) / Type 2 / Type 3 | Field-flipping fix for games that shake or tear under a forced Neutrino video mode — the `:c` half of `-gsm`. Only emitted when a video mode is actually set. Off by default. |
| Write Operations | Off / On | Enables write access to storage media. Required for VMC creation and some other write operations. Disable if you want a read-only mode. |
| Remember Last Played Game | Off / On | Remembers and pre-selects the last launched game on the next boot. |
| Auto Start *(seconds)* | 0–9 | Auto-launches the last played game after the specified number of seconds. Visible only when *Remember Last Played Game* is on. 0 disables the countdown. |
| Browse Folders in Game List | Off / On | Shows subfolders of `CD/` and `DVD/` as browsable entries — select to open, cancel to go back. Off by default. **Not supported on every device** — see [Folder browsing](#folder-browsing). |
| Controller Vibration in Menus | Off / On | Short vibration when moving the cursor, confirming, or going back. Needs a DualShock in analog mode. On by default; disable it here if preferred. |

**Setting the Neutrino ELF path longer than 31 characters**

The in-UI *Neutrino Device* picker covers the common locations automatically. If you need a
fully custom path (e.g. `mass0:NEUTRINO/neutrino.elf`) you can set the
`neutrino_path` key directly in `settings_riptopl.cfg`. The auto-detect logic in
`sbResolveNeutrinoPath()` gives this value priority when the file exists.



<a name="prefix-paths"></a>

### Prefix Paths

Prefix paths are prepended to game filenames when scanning a device. Useful when games are stored in a
subfolder rather than the device root. They sit below a *Prefix Paths* splitter on the same
General Settings screen.

| Option | Description |
| --- | --- |
| BDM Prefix Path | Subfolder path prepended when listing BDM (USB / MX4SIO / iLink / HDD-exFAT) games. Example: `PS2/`. |
| ETH Prefix Path | Subfolder path prepended when listing SMB share games. |
| MMCE Prefix Path | Subfolder path prepended when listing MMCE games. |

<a name="cache-storage"></a>

### Cache \& Storage

Below a *Cache \& Storage* splitter, at the bottom of the same General Settings screen.

| Option | Values | Description |
| --- | --- | --- |
| Automatic HDD Spin Down | 0–20 (minutes) | Spins down the internal HDD after this many minutes of inactivity. 0 disables spin-down. |
| Cache Game List (HDD) | Off / On | Caches the APA/HDD game list to speed up subsequent launches. |
| BDM Cache | 0–32 | Read-ahead cache size in sectors for BDM devices (USB, MX4SIO, iLink, HDD-exFAT). Default 16\. Larger values improve streaming but consume more IOP RAM. |
| HDD Cache | 0–32 | Read-ahead cache size for the APA/PFS HDD path. Default 8\. |
| SMB Cache | 0–32 | Read-ahead cache size for the SMB/ETH path. Default 16\. |

<a name="device-settings"></a>



<a name="game-sources"></a>

## Game Sources

Reached via **Settings → Game Sources**. Strictly device selection: which storage devices are
enabled, their start modes, and the network transport rows. Prefix paths and cache sizes live on
[General Settings](#general-settings); the MMCE game-config rows have their own
[MMCE Settings](#mmce-settings) page.

<a name="device-enable-modes"></a>

### Device enable \& Start Modes

| Option | Values | Description |
| --- | --- | --- |
| Default Menu | BDM Games / ETH Games / HDD Games / Apps / MMCE / Favorites | Which tab is shown first on boot. |
| BDM Start Mode | Off / Manual / Auto | Block-Device Manager (USB, MX4SIO, iLink) startup mode. *Auto* starts immediately; *Manual* waits for you to press Start; *Off* disables the whole BDM subsystem. |
| USB | Off / On | Enables the USB mass-storage driver. Disabling frees IOP RAM. See [USB / MX4SIO / iLink](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/USB-MX4SIO-and-iLink). |
| iLink | Off / On | Enables the iLink (IEEE 1394\) mass-storage driver. |
| MX4SIO | Off / On | Enables the MX4SIO SPI adapter driver. |
| HDD (GPT/MBR) | Off / On | Enables the BDM path for exFAT / GPT / MBR hard-drive access (shows as an HDD Games tab per slot). Coexists with the APA HDD Start Mode below — both rows stay enabled. One shared `ata_bd` stack serves APA and BDM, and per-drive arbitration happens at mount time (APA is refused on an MBR/GPT/exFAT disk). |
| HDD (APA) Start Mode | Off / Manual / Auto | OPL's native APA/PFS HDD mode. Coexists with HDD (GPT/MBR) above — enabling one no longer greys the other. See [Internal HDD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD). |
| Network Start Mode (Game Sources) | Off / Manual / Auto | Start mode for the network stack, and the gate for the three rows below. *Off* (the default) leaves the NIC alone and greys them; *Manual* waits for you to press Start; *Auto* starts immediately. See [Network Boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot). |
| Protocol (Network) | SMB / UDPFS / UDPBD / HTTP | Only one protocol can own the NIC in a session. First activation can start live; changing an already loaded protocol requires restarting RiptOPL. UDPFS/UDPBD need a static PS2 IP. HTTP has separate endpoint fields; see [HTTP setup and limitations](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP). |
| SMB Version | SMBv1 / SMB2 | Which SMB dialect to speak. *SMBv1* is the default. Live only while *Protocol* is SMB and greyed otherwise, but the chosen value is preserved rather than reset. It applies to both browsing and in-game reading, and takes effect on the next boot. See [SMB (network share)](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SMB). |
| Access | Files / IMG | *Files* uses the `udpfs_ioman` filesystem to serve loose ISOs from a folder (`-bsd=udpfs`); *IMG* uses the `udpfs_bd` block device to serve a served disk image (`-bsd=udpfsbd`). Only UDPFS lets you choose: SMB and HTTP lock the row to *Files* and UDPBD locks it to *IMG* — greyed, not hidden. See [Network Boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot). |
| Applications Start Mode | Off / Manual / Auto | Startup mode for the Apps tab. |
| Favorites Start Mode | Off / Manual / Auto | Startup mode for the Favorites tab. Set to *Off* to hide the Favorites tab entirely. See [Favorites](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Favorites). |
| MMCE Start Mode | Off / Manual / Auto | Startup mode for MMCE (SD2PSX / MemCard PRO2) game loading. See [MMCE](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MMCE). |

<a name="vcd-settings"></a>

## PS Emulation Settings

Reached via **Settings → PS Emulation Settings**. PS1-via-POPSTARTER launch configuration, the BDMA exFAT
driver equip, and the PS1 list display options. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games).

| Option | Values | Description |
| --- | --- | --- |
| PS2/PS1 Game Display | Both (L3) / Mixed / PS2 / PS1 | The same persisted picker shown on Interface. *Both (L3)* switches separate PS2 and PS1 views on each device. *Mixed* combines them and L3 cycles Mixed / PS2 / PS1. *PS2* or *PS1* locks applicable device pages and makes L3 fully inert — no hint, sound, notification, pause, or state change. APPS and Favorites are independent. |
| POPSTARTER Device | Default / Memory Card / USB / MX4SIO / MMCE / HDD (exFAT) / HDD (APA) / Custom / Game's Device / iLink | Which device *type* holds `POPS/POPSTARTER.ELF`. *Default* resolves the launch device automatically; *Game's Device* pins it to the device the PS1 game itself lives on. Selecting *Custom* reveals the free-text *POPSTARTER Path* field below. SMB PS1 VCDs additionally use an `SB.<name>.ELF` selector. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| POPSTARTER Path | text (path) | Custom path to `POPSTARTER.ELF` (up to 31 characters in the UI; longer paths can be set directly in `settings_riptopl.cfg`). Shown only when *POPSTARTER Device* is set to *Custom*. Blank silently falls back to the device POPS folder. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| VCD BDMA Apply on Launch | Off / On | On by default. When on, launching a PS1 VCD auto-equips its matching exFAT driver to the memory card before boot, and the manual *BDMA Source* and *BDMA Mode* pickers below are hidden. Turn it off to manage those pickers yourself. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| BDMA Source | USB / MX4SIO / MMCE / HDD / iLink | Which device's `POPS/` folder holds the loose BDMAssault driver files (`usbd.irx.*`, `usbhdfsd.irx.*`). Shown only when *VCD BDMA Apply on Launch* is Off. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| BDMA Mode | USB (FAT32) / USB (exFAT) / MX4SIO (exFAT) / MMCE (exFAT) / HDD (exFAT) / iLink | Block-device driver POPSTARTER loads for the selected transport. Changing this copies the matching loose pair from the source device's `POPS/` folder to the memory card; no BDMA pair is embedded in RiptOPL. FAT32 uses POPSTARTER's built-in driver. Shown only when *VCD BDMA Apply on Launch* is Off. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| Ember Display Mode | Default / 240p / 480p | Writes Ember's display key to `EMBER/settings.txt` on the launching device. Default removes that key and removes an otherwise-empty file. |
| Hide PS1 Game ID (VCD list) | Off / On | On by default. Cosmetic only — hides a leading game-ID prefix (e.g. `SLUS_005.51.`) from PS1/VCD list names, for both display and sorting. Names without an ID are shown as-is. Does not change launch, cover art, or favorites. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| First disc only (multi-disc PS1) | Off / On | On by default. Shows only Disc 1 of a multi-disc PS1 game in the device lists (POPSLoader style), hiding files named `(Disc 2)`, `(CD 2)`, etc. All discs stay on the card for in-game swapping, and Favorites are not filtered. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |

<a name="mmce-settings"></a>

## MMCE Settings

Reached via **Settings → MMCE Settings** — its own main-menu page; only the *MMCE Start Mode*
row remains on Game Sources. Settings for SD2PSX / MemCard PRO2 adapters. See [MMCE](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MMCE)
for full detail.

| Option | Values | Description |
| --- | --- | --- |
| MMCE Slot | 0 / 1 / Auto | Which memory-card slot the MMCE adapter is in. |
| IGR Bootcard Slot(s) | NONE / 0 / 1 / BOTH | Slot(s) to which the "switch to bootcard" command is sent on in-game reset (IGR). See [In-Game Reset](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/In-Game-Reset). |
| Send GameID on Launch | Off / On | Sends the Game ID to the MMCE adapter when a game is launched (for adapters that can auto-switch profiles by game ID). |
| Wait cycles after /ACK low | 0–5 | Extra wait cycles inserted after the SPI /ACK signal goes low. Lower values may improve performance at the cost of stability on some adapters. |
| Use timeout alarms | OFF / ON | Enables MMCE timeout alarms. Turning this off may improve performance but a timeout will then cause a freeze rather than a graceful error. |

<a name="display-settings"></a>

## Interface

Reached via **Settings → Interface**. Controls the visual appearance, video mode, and
cover-art behavior.

| Option | Values | Description |
| --- | --- | --- |
| Theme | *list of installed themes* | Active theme. The default is *Coverflow*. Themes are scanned from `thm/` on each device. See [Theme Engine](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Themes). |
| Language | *list of installed languages* | UI language. Languages are scanned from `lang/` folders. 31 languages ship internally; extra `*.lng` files extend the list. |
| Automatic Sorting | Off / On | Alphabetically sorts the game list automatically. When off, games appear in the order they are discovered. |
| Automatic Refresh | Off / On | Periodically re-scans for newly plugged-in devices and adds their games without requiring a manual refresh. |
| Cover Art | Off / On | Enables cover-art display. When off, no cover images are loaded even if present. |
| Cover Art .tar Archive | Off / On | Off by default. Opt-in loader that also reads cover art from an `ART/art.tar` archive alongside the loose image files. |
| PS2/PS1 Game Display | Both (L3) / Mixed / PS2 / PS1 | The same persisted picker shown on PS Emulation Settings. *Both (L3)* switches separate PS2 and PS1 views. *Mixed* combines them and L3 cycles Mixed / PS2 / PS1. *PS2* and *PS1* lock applicable device pages and make L3 fully inert. APPS and Favorites remain independent. See [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games). |
| Applications Display | Mixed / Apps / PS1ELF (L3) | *Mixed* keeps every configured ELF together and disables L3. *Apps / PS1ELF (L3)* moves titles containing `[PS1]` (case-insensitive) to a second L3 view. Both sides remain ordinary ELF launches. |
| Remembered L3 views | *(no picker — automatic)* | Wherever L3 does something, the view you leave a page on is remembered across reboots: every device page, the Favorites shelf and the APPS split side keep their own position. Pressing L3 never writes to storage: a position rides along with a write that already happens — launching a game, or saving settings — so toggling and then powering off without doing either is the one case that is not kept. A remembered view the display pickers above no longer allow is discarded, not forced. |
| Notifications | Off / On | Shows brief on-screen notifications when a config, theme, or language file is loaded, or when a storage partition is mounted. |
| Coverflow Settings | \[sub-screen\] | Opens the [Coverflow Settings](#coverflow-settings) sub-screen. See below. |
| Text Color | color picker | Color of normal UI text. |
| Selected Color | color picker | Color of selected/highlighted UI text. |
| Dialog Color | color picker | Background tint of dialog boxes. |
| Background Color | color picker | Background color of the main UI. |
| Plasma Blend Color | color picker | Low-end blend color of the animated plasma background. |
| Reset Colors | \[button\] | Resets all five color pickers to RiptOPL's own built-in defaults (the fork's navy `<OPL>` scheme), not the active theme's colors. |
| Video Mode | Default / PAL / NTSC / VESA / etc. | Forces a specific output video mode for the OPL UI. Default uses the console's region setting. Does not affect game launch video mode (see GSM in per-game settings). |
| H-POS | −300–300 | Horizontal screen offset adjustment. |
| V-POS | −300–300 | Vertical screen offset adjustment. |
| Overscan | 0–100 | Overscan compensation adjustment (shrinks the rendered area inward). |
| Widescreen | Off / On | Scales the UI to a 16:9 aspect ratio. On by default in RiptOPL. |
| Show GameID Barcode (Pixel FX) | Off / On | Renders a visual Game ID barcode overlay compatible with Pixel FX devices. See [Per-game Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) for Game ID configuration. |

<a name="coverflow-settings"></a>

### Coverflow Settings

Sub-screen opened from the *Coverflow Settings* button in Interface. Tunable live while the
Coverflow theme is active. See [Coverflow](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Coverflow) for full detail.

| Option | Values | Description |
| --- | --- | --- |
| Cover Count | 3 / 5 | How many covers are shown at once. *3* \= one centre plus one each side; *5* \= one centre plus two each side. |
| Center Scale | None / Small / Medium / Large | How much the center cover is enlarged relative to the side covers (stored as 0 / 15 / 30 / 45). *None* draws every cover the same size. |
| Animation Speed | Off / Fast / Normal / Slow | Duration of the sliding animation when scrolling through the carousel: *Off* \= instant snap (0 ms), *Fast* \= 100 ms, *Normal* \= 200 ms, *Slow* \= 400 ms. |
| Dim Side Covers | Off / On | Darkens the covers to the left and right of the centered selection. |

<a name="folder-browsing"></a>

## Folder browsing

With **Browse Folders in Game List** on, subfolders of `CD/` and `DVD/` appear in
the list as browsable entries instead of the loader flattening everything into one long list. It is
**off by default**.

- Folder rows sort to the **top** of the list, ahead of games, and are drawn with a trailing
  `/`. Within each group, entries sort by title.
- **Select** opens a folder; the **cancel** button goes back up a level. (Which face button that is
  depends on your Select button setting — see [Controls](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Controls).)
- A folder row has no info page and no per-game settings, so Square and Triangle do nothing on one.

**⚠ Supported devices only**

Folder browsing works on **BDM devices** (USB, MX4SIO, iLink, exFAT HDD), **MMCE**, and
**UDPFS in Files mode**. It does **not** apply to the APA/PFS HDD or the PS1/VCD list, which do not scan
a `CD`/`DVD` directory tree at all, nor to the UDPFS block device. **SMB is not
supported yet** — its paths use a different separator and it is deliberately deferred. Turning the setting
on simply has no effect on those pages.

<a name="audio-settings"></a>

## Audio Settings

Reached via **Settings → Audio Settings**.

| Option | Values | Description |
| --- | --- | --- |
| Sound Effects | Off / On | Enables UI navigation sound effects. On by default in RiptOPL. |
| Boot Sound | Off / On | Plays a boot sound when OPL starts. On by default in RiptOPL. |
| Background Music | Off / On | Enables background music streaming. The music file is set by the active theme or the *Default Theme Music* path below. |
| Sound Effects Volume | 0–100 | Volume of UI sound effects. |
| Boot Sound Volume | 0–100 | Volume of the boot sound. |
| Background Music Volume | 0–100 | Volume of background music. |
| Default Theme Music | text (path) | Path to a music file to stream when the active theme has no BGM of its own. Leave blank to use the theme's default. Hint: *Set path to stream music for internal theme.* |

<a name="audio-files"></a>

### Where the audio comes from

**Background music is Ogg Vorbis** (`.ogg`). RiptOPL streams it rather than loading it into
memory, so a long track costs no extra RAM. It looks in this order and takes the first that works:

1. `<theme>/sound/bgm.ogg` — a disk theme's own music.
2. The **Default Theme Music** path set above.
3. `THM/bgm.ogg` under the active settings home — **built-in themes only**
   (`<OPL>` and `<Coverflow>`). A disk theme never falls through to this.

That order is why a disk theme with its own `sound/bgm.ogg` ignores your Default Theme Music
setting: the theme wins. To use your own track everywhere, pick a theme that ships no music of its own.

**Sound effects are PS2 ADPCM** (`.adp`, 44.1 kHz), supplied by the theme in its
`sound/` folder. There are eight:

| File | Played when |
| --- | --- |
| `boot.adp` | RiptOPL starts (the Boot Sound setting) |
| `cursor.adp` | Moving the cursor |
| `confirm.adp` | Confirming |
| `cancel.adp` | Going back |
| `message.adp` | A message or dialog appears |
| `transition.adp` | Changing screen |
| `bd_connect.adp` | A block device is connected |
| `bd_disconnect.adp` | A block device is removed |

The two built-in themes use effects embedded in the ELF and read nothing from the card. A disk theme
supplying only some of the eight falls back to the built-in sound for the rest. See
[Theme Engine](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Themes).

<a name="controller-settings"></a>

## Controller Settings

Reached via **Settings → Controller Settings**. Controls navigation behavior and optionally opens
the PADEMU (DualShock 3/4 USB or Bluetooth) and PADMACRO sub-screens when those features are compiled in.

| Option | Values | Description |
| --- | --- | --- |
| Scrolling Speed | Slow / Medium / Fast | Speed of analog-stick and D-pad list scrolling in the UI. |
| Select Button | Cross / Circle | Which face button confirms a selection. Regional preference; Japanese convention uses Circle. |
| Analog X-Axis Sensitivity | Low / Normal / High | Sensitivity of the left analog stick's horizontal axis for list navigation. |
| Analog Y-Axis Sensitivity | Low / Normal / High | Sensitivity of the left analog stick's vertical axis for list navigation. |
| Configure PADEMU | \[sub-screen\] | Opens global pad-emulator settings for DualShock 3/4 USB or Bluetooth. Options include enable/disable, mode (USB/BT), Multitap emulation, port assignment, vibration, and device pairing. Compiled into the standard RiptOPL ELF by default. |
| Configure PADMACRO | \[sub-screen\] | Opens analog slowdown, axis invert, and turbo-button-speed settings. Compiled into the standard RiptOPL ELF by default. |

<a name="osd-settings"></a>

## OSD Settings

Reached from the per-game menu via **Game Settings → OSD**. Overrides the PS2 console OSD language
and video configuration for a specific game. *Settings Mode* controls whether changes are saved
globally or per-game.

| Option | Values | Description |
| --- | --- | --- |
| Settings Mode | Global / Per Game | Whether the OSD overrides apply to all games or just this one. |
| Enable | Off / On | Activates the OSD overrides below. When off, the console defaults are used. |
| OSD Language | Japanese / English / French / Spanish / German / Italian / Dutch / Portuguese / Russian / Korean / Traditional Chinese / Simplified Chinese | Forces a custom language in the PS2 system configuration handed to the game. Only active when Enable is on. |
| Screen Size | Full Screen / … | Forces TV aspect ratio in the PS2 system configuration. |
| Video Mode | System Default / … | Forces a video output mode in the PS2 system configuration. |

<a name="parental-lock"></a>

## Parental Lock Settings

Reached via **Settings → Parental Lock Settings**. Sets a password that must be entered before
changing settings. Leave the password blank to disable the parental lock entirely.

| Option | Description |
| --- | --- |
| Parental Lock Password | Text password. Leave blank to disable. The master override password bypasses any forgotten lock (ask in the community forums). An invalid password (e.g. the master password itself entered as a new password) is rejected. |

<a name="parental-lock-behaviour"></a>

### What the lock actually gates

The parental lock guards **configuration and destructive actions**, not game launching. Anyone can
still start any game on the list. What is behind the password:

- **Settings** and the per-game / per-app settings screens (Triangle on a title)
- **Rename** and **Delete** on a game entry
- **Network compatibility update** and **Start NBD Server**

**⚠ It is not a content filter**

If your aim is to stop a particular game being played, the parental lock will not do it — it stops the
library being *changed*, not played.

<a name="parental-lock-usage"></a>

### Setting, using and clearing it

**To set one**, enter a password in the field above and save. **To remove one**, clear the field and
save — RiptOPL confirms with *"Parental lock disabled."*

**Entering the correct password** unlocks for the rest of the session: RiptOPL stops asking until the
next restart, so you are not re-prompted between one settings screen and the next.

**ℹ The master override *disables* the lock, it does not just unlock it**

Entering the master override at the prompt does not grant one-time access — it deletes the stored password
and writes the config immediately, showing *"Parental lock disabled."* After that there is no lock at
all until you set a new one. The master password also cannot be chosen as your own: trying to set it is
rejected with *"Error \- this password cannot be used."*

<a name="network-settings"></a>

## Network Settings

Reached via **Settings → Network Settings**. Configures the PS2 IP address and the SMB server.
An *Advanced Options* toggle reveals Ethernet link-mode controls.

<a name="network-ps2-ip"></a>

### PS2 Network

| Option | Values | Description |
| --- | --- | --- |
| Advanced Options | Off / On | Shows the Ethernet Link Mode selector when on. |
| Ethernet Link Mode | Auto / 100Mbit Full-duplex / 100Mbit Half-duplex / 10Mbit Full-duplex / 10Mbit Half-duplex | Forces a specific NIC link speed and duplex. *Auto* auto-negotiates. Visible only when Advanced Options is on. |
| IP Address Type | Static / DHCP | How the PS2 acquires its network address. **UDPBD and UDPFS require Static** — they do not use the ETH/SMB stack, so DHCP is never resolved when the *Protocol* row is set to UDPFS or UDPBD. |
| IP Address | four octets | The PS2's static IP address. |
| Mask | four octets | Subnet mask. |
| Gateway | four octets | Default gateway. |
| DNS Server | four octets | DNS server address. |

<a name="network-smb"></a>

### SMB Server

| Option | Values | Description |
| --- | --- | --- |
| Address Type | IP / NetBIOS | Whether the server is addressed by IP or by NetBIOS name. |
| Address | text or four octets | Server IP or NetBIOS hostname. |
| Port | 0–65535 (default 1111\) | SMB port. RiptOPL defaults to `1111` (was 445), but the server and client must match. [PS2 Servers](https://github.com/NathanNeurotic/PS2-Servers) currently defaults to `1111`; enter the protocol-specific value its launcher displays. Standard Samba/native shares commonly use `445`. |
| Share | text (default `PS2SMB`) | Share name on the server. Leave blank to list available shares. |
| User | text (default `GUEST`) | SMB username. |
| Password | text | SMB password. Leave blank for guest authentication. |
| Write POPSTARTER Network Config | Off / On | Also saves the IP and SMB share values to POPSTARTER's own `IPCONFIG.DAT` / `SMBCONFIG.DAT` on the memory card when settings are saved. Required for PS1 VCD playback over SMB. |

**i Apply and reconnect immediately**

Confirming the Network
Settings dialog applies the current values and begins a fresh SMB connection attempt immediately;
the explicit **Reconnect** action does the same without leaving the dialog. If the network page
already shows a failed connection, **Select / Refresh** retries it there, without reopening
settings or saving the whole configuration.

<a name="per-game-reference"></a>

## Per-game Settings (quick reference)

Per-game settings are opened by pressing **Triangle** on any game and choosing **Game Settings**.
The sub-screens are documented in full on the [Per-game Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) page.
Here is a map of every sub-screen:

- **Game Settings (main)** — Loader Core, OPL compat Modes 1–7, DMA Mode, Game ID, Custom ELF, Neutrino Args (per-game), Neutrino Video. See [Per-game Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) and [Neutrino Core](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino).
- **Configure VMC** — VMC Slot 1 and Slot 2 assignment, VMC file creation and deletion. See [VMC](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Virtual-Memory-Cards).
- **GSM Settings** — GSM Selector (on/off), forced video mode (V-POS, H-POS), Emulate FIELD Flipping. Global or per-game. OPL core only. See [GSM Video Modes](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/GSM).
- **Cheat Settings** — PS2RD Cheat Engine on/off, mode (Auto Select / Select Game Cheats), PS2RD Cheat Image on/off. Global or per-game. See [Cheats](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Cheats).
- **OSD Settings** — OSD language, screen size, video mode override. Global or per-game. See [OSD Settings](#osd-settings) above.
- **Configure PADEMU** — pad emulator, mode, multitap, port, vibration, Bluetooth pairing.
- **Configure PADMACRO** — analog slowdown, axis invert, turbo speed.

**Which settings are greyed out under the Neutrino core?**

OPL-only features are unavailable when a game is set to use the Neutrino core. In the per-game
**Game Settings** screen the following are greyed (shown with a *"Not used with Neutrino"*
hint): Modes 4 and 6 (Skip Videos and Disable IGR), DL Defaults, GSM Settings, Cheat Settings, PADEMU / PADMACRO. Modes 1/2/3/5 stay active because they map directly to Neutrino's `-gc=` flag. Mode 7 is Neutrino-only and is
available (passes `-gc=7` to Neutrino). DMA Mode, Game ID, Custom ELF, and VMC settings
remain active regardless of core. See [Per-game Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings).



<a name="http-settings"></a>

## HTTP and RetroAchievements

See [HTTP](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP) for the separate server, port, base path and Test fields, and [RetroAchievements](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/RetroAchievements) for RA-build telemetry and badge settings.

**Detailed reference:** [Folders, parental lock and audio](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Interface-Behaviors).

**Startup behavior:** [Autolaunch and global settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Autolaunch).

---

Source: [settings.html @ caf436146034](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/caf436146034eb316d6e51e12448fdcbf2906795/settings.html).
[Read on the documentation website](https://nathanneurotic.github.io/Open-PS2-Loader/settings.html).
