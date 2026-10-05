# Fork Feature Gaps

Features and fixes that other PS2 loaders, forks and launchers have and RiptOPL does not have yet. Each entry
was checked against RiptOPL's own code rather than taken from another project's changelog, and links to where that
project implements it.

**A tracking list, not a roadmap**

An entry here means another project has something RiptOPL does not; it does not mean the feature is scheduled.
Re-audited on 2026-09-27 against `rebuild/main` at
[abf14079](https://github.com/NathanNeurotic/Open-PS2-Loader/commit/abf14079e66ae5a5f3f943011dbe3356e2e1152b).
This pass adds an exhaustive source-level audit of [OPHTML](https://github.com/coffeedevsolutions/OPHTML) by
[coffeedevsolutions](https://github.com/coffeedevsolutions) (Blake Coffee) at
[`main@60810bd`](https://github.com/coffeedevsolutions/OPHTML/commit/60810bd2ec0e2656d7425603e760ac010883f53a)
(v0.10.0, format v7; [details below](#ophtml)). While presented on its surface as an HTML/CSS UI compiler
for PS2 homebrew and memory cards, forensic analysis uncovers a complete standalone OPL-compatible game launcher
(`ophtml.elf`) and environment (`opl-env`) with 11 confirmed code-level gaps (after excluding overlapping launcher/Neutrino/ISO/texcache features already native to RiptOPL). The survey also retains the
source-level audit of [LUNA](#luna) by [darkladark](https://github.com/dnunezx) at
[`main@23112ec`](https://github.com/dnunezx/LUNA/commit/23112ecce73823b13d11d57fda0abd5968808d7c),
the completed eight-project **Awaiting Comparison** audit, and the expanded [Project Titan Magenta Edition](#project-titan) pass.
The legacy-variant sweep adds confirmed gaps from
[E2OPL](#e2opl), [Modular PADEMU](#modular-pademu), [historical uOPL](#uopl-historical),
[exaconn's RRVE / wheel work](#rrve) and [Stable OPL](#sopl), while moving OPL Daily Build,
Grimdoomer OPL and X2P to [Checked, nothing missing](#checked). Titan was audited against upstream
[`2a69c259`](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/commit/2a69c259c80e351da118cb416de1e6f0129e2816)
(`VERSION` 0.3.93-rc17), expanding its confirmed code-level gaps from 2 to 10 while preserving Titan's own
target/hardware-validation caveats below. The 2026-09-20 pass added [NHDDL v1.2.2](#nhddl); the earlier 2026-09-15 update also records
[PR #658](https://github.com/NathanNeurotic/Open-PS2-Loader/pull/658) shipping three former entries (see [Notes](#notes)).
Every entry has a short ID whose prefix names its source (see [Sources surveyed](#sources)), so it can be
referenced in issues and chat. Entries in the **Beyond game loading** area are general-purpose tools from PS2
environments built on OPL, listed so the survey is complete.
The 2026-10-04 addition compares [ORBIT](#orbit) at
[`d015baf7`](https://github.com/danielnuld/ps2-launcher/commit/d015baf7e4c004fa5db6964dc6bedd16484ea45d)
with RiptOPL [`rebuild/main@dc6206f6`](https://github.com/NathanNeurotic/Open-PS2-Loader/commit/dc6206f60bf8175d88946c175e839d59ada9d9ab).

<a name="sources"></a>

## Sources surveyed

| Code | Source | What it is | Gaps |
| --- | --- | --- | --- |
| `W` | [wOPL](https://github.com/ps2homebrew/wOPL) | The continuation of KrahJohlito's uOPL | 6 |
| `O` | [OPLattice](https://github.com/coffeedevsolutions/OPLattice) | Grid themes, the SHELF interface and theme tooling | 15 |
| `OH` | [OPHTML](https://github.com/coffeedevsolutions/OPHTML) | HTML/CSS declarative UI compiler, zero-allocation C99 runtime and standalone Neutrino console launcher | 11 |
| `U` | [Upstream OPL](https://github.com/ps2homebrew/Open-PS2-Loader/pulls) | Pull requests not yet merged into Open PS2 Loader | 6 |
| `B` | [BoliviaOS](https://boliviaos.site/) | A multifunction PS2 environment built on OPL | 7 |
| `P` | [PS2-Launcher](https://github.com/Irfanlesnar/PS2-Launcher) | An OPL-based launcher with a console-style interface | 5 |
| `OR` | [ORBIT](https://github.com/danielnuld/ps2-launcher) | A Neutrino-based PS2 launcher with console-side saves, achievements and a companion game catalog | 5 |
| `T` | [Project Titan Magenta Edition](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition) | A PS2 operating-system/system-platform project with integrated game engines | 10 |
| `E` | [OPL-Evolution](https://github.com/officialjuicedesigns/OPL-Evolution) | An experimental OPL fork with a unified dashboard | 1 |
| `H` | [xeRAbora](https://github.com/hacan359/xerabora) | RetroAchievements for real PS2 hardware | 1 |
| `R` | [RETROLauncher](https://github.com/Spaghetticode-Boon-Tobias/RETROLauncher) | A Lua launcher for retro emulators and PS2 games | 1 |
| `M` | [Modulo R1](https://github.com/AdityaKumar7209/Modulo-R1-Beta-Preview---PS2) | A Neutrino-based loader in beta | 1 |
| `N` | [NHDDL](https://github.com/pcm720/nhddl) | A deliberately small Neutrino front-end and launcher | 2 |
| `LU` | [LUNA](https://github.com/dnunezx/LUNA) | An NHDDL/Neutrino-derived visual loader with a coordinated frontend/runtime, by [darkladark](https://github.com/dnunezx) | 8 |
| `L` | [Extended APA](https://github.com/L10N37/Open-PS2-Loader-Extended-APA) | An OPL build for internal HDDs larger than 2 TiB | 1 |
| `X` | [E2OPL](https://sourceforge.net/projects/e2opl/) | A historical OPL fork adding EXT2 USB storage | 1 |
| `MP` | [Modular PADEMU](https://github.com/belek666/Open-PS2-Loader/tree/modularPademu) | A historical modular controller-emulation branch | 2 |
| `K` | [uOPL (historical)](https://github.com/slimpuggamer/uOPL/tree/uOPL-1) | KrahJohlito-era uOPL before the later wOPL line | 1 |
| `RR` | [RRVE / exaconn OPL](https://github.com/exaconn/Open-PS2-Loader) | The former RRVE repository, now carrying wheel and negCon experiments | 1 |
| `S` | [Stable OPL](https://github.com/mystyq/Stable-Open-PS2-Loader) | A stability-focused OPL fork with storage-driver changes | 1 |

Twelve more projects were checked and had nothing RiptOPL lacks — see [Checked, nothing missing](#checked).

<a name="at-a-glance"></a>

## At a glance

All 86 entries in one list. Click a column heading to sort.

| ID | Feature | Area | Source | Type |
| --- | --- | --- | --- | --- |
| `W1` | Themes loaded from a `.tar` archive | Theme engine | wOPL | Feature |
| `W2` | `wsX` widescreen X position | Theme engine | wOPL | Feature |
| `W3` | PADEMU, GSM and cheat status icons | Theme engine | wOPL | Feature |
| `W4` | Disc art toggle without restart | Library \& menu | wOPL | Feature |
| `W5` | Held scrolling stalls every \~29 seconds | Controllers \& input | wOPL | Fix |
| `W6` | Info page without list navigation | Library \& menu | wOPL | Optional |
| `O1` | Grid game list | Theme engine | OPLattice | Feature |
| `O2` | `GameImage offset` for non-selected games | Theme engine | OPLattice | Feature |
| `O3` | Recently played list | Library \& menu | OPLattice | Feature |
| `O4` | Sort modes | Library \& menu | OPLattice | Feature |
| `O5` | `MenuTabs` device tab strip | Theme engine | OPLattice | Feature |
| `O6` | `GameCountText` prefix and suffix | Theme engine | OPLattice | Feature |
| `O7` | `x_scaled` widescreen alignment | Theme engine | OPLattice | Feature |
| `O8` | VRAM texture budget clamp | Theme engine | OPLattice | Fix |
| `O9` | Play stats | Library \& menu | OPLattice | Feature |
| `O10` | SHELF sidebar interface | Library \& menu | OPLattice | Feature |
| `O11` | App subtitles | Library \& menu | OPLattice | Feature |
| `O12` | Art conversion and VRAM checker | PC tools | OPLattice | Tool |
| `O13` | In-game screenshot importer | PC tools | OPLattice | Tool |
| `O14` | Browser theme previewer | PC tools | OPLattice | Tool |
| `O15` | Device staging and card sync scripts | PC tools | OPLattice | Tool |
| `OH1` | Declarative HTML/CSS flexbox compilation to zero-allocation C99 GS command list | Theme engine | OPHTML | Feature |
| `OH2` | Pre-resolved pairwise HarfBuzz font kerning on EE | Theme engine | OPHTML | Feature |
| `OH3` | Instant 1-byte palette theme switching without VRAM re-upload | Theme engine | OPHTML | Feature |
| `OH4` | Runtime 2D coordinate offsets for motion and expanding layouts | Theme engine | OPHTML | Feature |
| `OH5` | Runtime focus-subtree visibility masking with auto-bypassing navigation | Theme engine | OPHTML | Feature |
| `OH6` | Automated CRT overscan safe area and multi-layer alpha contrast linter | PC tools | OPHTML | Tool |
| `OH7` | Interactive web browser theme simulator and testbed | PC tools | OPHTML | Tool |
| `OH8` | Static VRAM budgeting and layout compiler | PC tools | OPHTML | Tool |
| `OH9` | Headless Play! emulator CI testbed with input scripting and frame diffs | PC tools | OPHTML | Tool |
| `OH10` | Fuzzed `.uib` loader with EE bus-alignment and malformed blob hardening | Theme engine | OPHTML | Fix |
| `OH11` | Hard compiler safety limits for untrusted themes | Theme engine | OPHTML | Fix |
| `U1` | Per-game parental lock | Cheats, launching \& network | Upstream OPL | Feature |
| `U2` | Remembered per-game cheat selections | Cheats, launching \& network | Upstream OPL | Feature |
| `U3` | Disc size from the real media | Game compatibility | Upstream OPL | Fix |
| `U4` | In-game reset without the VBLANK interrupt | Game compatibility | Upstream OPL | Fix |
| `U6` | Launch announcement for Discord rich presence | Cheats, launching \& network | Upstream OPL | Feature |
| `U9` | Bluetooth controller input lag | Controllers \& input | Upstream OPL | Investigate |
| `B1` | File explorer | Beyond game loading | BoliviaOS | Feature |
| `B2` | Music player | Beyond game loading | BoliviaOS | Feature |
| `B3` | Image and font viewers | Beyond game loading | BoliviaOS | Feature |
| `B4` | Text editor, code editor and terminal | Beyond game loading | BoliviaOS | Feature |
| `B5` | Memory card format and repair | Beyond game loading | BoliviaOS | Feature |
| `B6` | USB keyboard | Controllers \& input | BoliviaOS | Feature |
| `B7` | PDF viewer | Beyond game loading | BoliviaOS | Feature |
| `P1` | Xbox One and Series controllers over USB | Controllers \& input | PS2-Launcher | Feature |
| `P2` | Download covers from the PS2 | Library \& menu | PS2-Launcher | Feature |
| `P3` | One games list across every device | Library \& menu | PS2-Launcher | Feature |
| `P4` | Hold SELECT to leave a game | Controllers \& input | PS2-Launcher | Feature |
| `P5` | Launch transition animation | Library \& menu | PS2-Launcher | Feature |
| `OR1` | Animated PS2 save icons on game cards | Library \& menu | ORBIT | Feature |
| `OR2` | Create a per-game VMC on first play | Memory cards | ORBIT | Feature |
| `OR3` | RetroAchievements telemetry with Neutrino games | RetroAchievements | ORBIT | Feature |
| `OR4` | Browse achievement titles and progress on the console | RetroAchievements | ORBIT | Feature |
| `OR5` | Companion catalog for UDPFS games | Cheats, launching \& network | ORBIT | Optional |
| `T1` | Graphics patches kept apart from cheats | Cheats, launching \& network | Project Titan Magenta Edition | Feature |
| `T2` | Installable TPKG apps, in-process runtime and SDK | Beyond game loading | Project Titan Magenta Edition | Feature |
| `T3` | Smart IGR overlay with Resume / Return | Game compatibility | Project Titan Magenta Edition | Feature Hardware pending |
| `T4` | Named user profiles with per-profile VMC | Beyond game loading | Project Titan Magenta Edition | Feature |
| `T5` | Notification center and background-progress UI | Library \& menu | Project Titan Magenta Edition | Feature |
| `T6` | Integrated lightweight web browser | Beyond game loading | Project Titan Magenta Edition | Feature |
| `T7` | Transactional `.pup` system updater | Beyond game loading | Project Titan Magenta Edition | Feature |
| `T8` | Installable animated scene themes with audio | Theme engine | Project Titan Magenta Edition | Feature |
| `T9` | Xbox Bluetooth/BLE plus USB keyboard and mouse input | Controllers \& input | Project Titan Magenta Edition | Feature Hardware pending |
| `T10` | Repository-backed package download pipeline | Beyond game loading | Project Titan Magenta Edition | Feature Target pending |
| `E1` | Controller, memory card, storage and network status | Library \& menu | OPL-Evolution | Feature |
| `H1` | RetroAchievements pointer chains | RetroAchievements | xeRAbora | Feature |
| `R1` | Retro emulator ROM libraries | Beyond game loading | RETROLauncher | Feature |
| `M1` | Choose between several network servers | Cheats, launching \& network | Modulo R1 | Optional |
| `N1` | Generic forward-boot CLI | Launcher integration | NHDDL | Optional |
| `N2` | Reuse `SYS-CONF/IPCONFIG.DAT` for UDPFS IP | Cheats, launching \& network | NHDDL | Optional |
| `LU1` | Constellation spatial library view with Random Scan | Library \& menu | [LUNA](https://github.com/dnunezx/LUNA) | Feature |
| `LU2` | Orbit depth-sorted ring library view | Library \& menu | [LUNA](https://github.com/dnunezx/LUNA) | Feature |
| `LU3` | Grid fast-track paging with deferred artwork and page cascades | Library \& menu | [LUNA](https://github.com/dnunezx/LUNA) | Feature |
| `LU4` | Animated rotating `ICO` disc-label artwork | Library \& menu | [LUNA](https://github.com/dnunezx/LUNA) | Feature |
| `LU5` | Per-drive Favorites that travel with the game HDD | Library \& menu | [LUNA](https://github.com/dnunezx/LUNA) | Optional |
| `LU6` | Staged temp-file writes for key persistent library state | Reliability / persistence | [LUNA](https://github.com/dnunezx/LUNA) | Fix |
| `LU7` | Neutrino physical power-button DEV9-safe shutdown | Game compatibility | [LUNA](https://github.com/dnunezx/LUNA) | Fix |
| `LU8` | Neutrino in-game return / IGR | Game compatibility | [LUNA](https://github.com/dnunezx/LUNA) | Feature WIP |
| `L1` | APA HDDs over 2 TiB | Internal HDD | Extended APA | Not planned |
| `X1` | EXT2 USB filesystem support | USB / game sources | E2OPL | Feature |
| `MP1` | Xbox 360 controllers over USB | Controllers \& input | Modular PADEMU | Feature Historical |
| `MP2` | Generic USB HID gamepads | Controllers \& input | Modular PADEMU | Feature Historical |
| `K1` | Write debug logs to a BDM device | Developer / diagnostics | uOPL (historical) | Feature Debug build |
| `RR1` | USB Driving Force wheel with negCon presentation | Controllers \& input | RRVE / exaconn OPL | Feature Experimental |
| `S1` | ATA DRDY waiting for slow-starting SMR / SSD drives | Internal HDD | Stable OPL | Fix |

<a name="wopl"></a>

## wOPL

[ps2homebrew/wOPL](https://github.com/ps2homebrew/wOPL) — much of RiptOPL's Coverflow, Favorites and
Neutrino work started here. These are the parts RiptOPL does not have yet.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `W1` | **Themes loaded from a `.tar` archive** | Several themes packed into `THM/thm.tar`, with fonts and images read straight from the archive. | [PR #370](https://github.com/ps2homebrew/wOPL/pull/370) [PR #378](https://github.com/ps2homebrew/wOPL/pull/378) |
| `W2` | **`wsX` widescreen X position** | A separate X coordinate per element for 16:9, so one theme file serves both 4:3 and widescreen. | [src/themes.c](https://github.com/ps2homebrew/wOPL/blob/wOPL-base/src/themes.c) |
| `W3` | **PADEMU, GSM and cheat status icons** | On/off images showing each game's pad emulation, GSM and cheat settings, with built-in default images. | [src/textures.c](https://github.com/ps2homebrew/wOPL/blob/wOPL-base/src/textures.c) [src/themes.c](https://github.com/ps2homebrew/wOPL/blob/wOPL-base/src/themes.c) |
| `W4` | **Disc art toggle without restart** | An **Enable Disc Art** setting that takes effect immediately. RiptOPL has no disc art toggle. | [PR #308](https://github.com/ps2homebrew/wOPL/pull/308) |
| `W5` | **Held scrolling stalls every \~29 seconds** Fix | The pad timer wraps roughly every 29 seconds; when it does, a held direction stops repeating until the button is released. | [PR #308](https://github.com/ps2homebrew/wOPL/pull/308) |
| `W6` | **Info page without list navigation** Optional | Up, down and page buttons no longer move through the list from a game's info page. A design choice rather than a missing capability. | [PR #308](https://github.com/ps2homebrew/wOPL/pull/308) |

<a name="oplattice"></a>

## OPLattice

[coffeedevsolutions/OPLattice](https://github.com/coffeedevsolutions/OPLattice) — nine patches to
OPL's theme engine and menus, a sidebar interface, themes and PC tooling.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `O1` | **Grid game list** | A tile layout for the game list (`columns`, `cell_width`, `gap`, `frame`) with two-axis navigation. | [patch 01](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/01-opl-tile-grid.patch) |
| `O2` | **`GameImage offset` for non-selected games** | An image element can draw the game a set number of places down the page, which makes hero and filmstrip layouts possible. | [patch 01](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/01-opl-tile-grid.patch) |
| `O3` | **Recently played list** | The last 8 games launched, newest first, shown with `RecentImage` and `RecentText` elements. RiptOPL remembers only the last one. | [patch 02](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/02-opl-sort-and-recent.patch) |
| `O4` | **Sort modes** | A to Z, Z to A, most recent first, or as scanned. OPLattice cycles them with **R3**, which RiptOPL uses for Favorites. | [patch 02](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/02-opl-sort-and-recent.patch) |
| `O5` | **`MenuTabs` device tab strip** | Every device drawn at once with the active one highlighted, plus per-device label overrides. | [patch 03](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/03-opl-menu-tabs.patch) |
| `O6` | **`GameCountText` prefix and suffix** | Themes set their own wording around the game count. | [patch 03](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/03-opl-menu-tabs.patch) |
| `O7` | **`x_scaled` widescreen alignment** | Elements keep their position relative to a centred layout when widescreen is on. | [patch 03](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/03-opl-menu-tabs.patch) |
| `O8` | **VRAM texture budget clamp** Fix | Caps texture size to the video memory left after the framebuffers, so an oversized theme image is rejected instead of risking a hang in hi-res modes. | [patch 07](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/07-texture-safety.patch) |
| `O9` | **Play stats** | A launch count and playtime for each game. | [patch 08](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/08-play-stats.patch) |
| `O10` | **SHELF sidebar interface** | An opt-in sidebar with Home, Library, Apps and Settings pages. It opens with **L3**, which RiptOPL uses to switch between PS2 and PS1 views. | [patch 09](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/09-shelf-sidebar.patch) |
| `O11` | **App subtitles** | An optional `subtitle` key in an app's `title.cfg`. | [patch 09](https://github.com/coffeedevsolutions/OPLattice/blob/main/patches/09-shelf-sidebar.patch) |
| `O12` | **Art conversion and VRAM checker** Tool | Converts art to indexed PNG8 and reports how much memory each theme's art cache will use. | [palettize-art.py](https://github.com/coffeedevsolutions/OPLattice/blob/main/tools/palettize-art.py) [check-art.py](https://github.com/coffeedevsolutions/OPLattice/blob/main/tools/check-art.py) |
| `O13` | **In-game screenshot importer** Tool | Turns in-game screenshot BMPs from the memory card into the `_SCR.png` images the info page shows. | [import-igs.py](https://github.com/coffeedevsolutions/OPLattice/blob/main/tools/import-igs.py) |
| `O14` | **Browser theme previewer** Tool | A single HTML file that renders a theme's layout before it goes on a console. | [opl-theme-previewer.html](https://github.com/coffeedevsolutions/OPLattice/blob/main/opl-theme-previewer.html) |
| `O15` | **Device staging and card sync scripts** Tool | Scripts that copy a build onto a USB device or HDD and sync a memory card. | [tools/](https://github.com/coffeedevsolutions/OPLattice/tree/main/tools) |

<a name="ophtml"></a>

## OPHTML

[coffeedevsolutions/OPHTML](https://github.com/coffeedevsolutions/OPHTML) by [coffeedevsolutions](https://github.com/coffeedevsolutions) (Blake Coffee) — an HTML/CSS declarative UI compiler and zero-allocation C99 GS runtime (`OPHTML / ps2ui`), by the creator of [OPLattice](#oplattice). While the repository also contains a standalone game launcher (`console/ophtml.elf`) booting ISOs via Neutrino and an SD2PSX memory-card loader (`channel6`), those launcher features overlap capabilities already native to RiptOPL (see callout below). Audited against [`main@60810bd`](https://github.com/coffeedevsolutions/OPHTML/commit/60810bd2ec0e2656d7425603e760ac010883f53a) (v0.10.0, format v7).

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `OH1` | **Declarative HTML/CSS flexbox compilation to zero-allocation C99 GS command list** | Compiles modern CSS flexbox layouts (direction, wrap, alignment, justification, gap, percentage sizing, border radius) and dynamic UTF-8 text slots with multibyte truncation guards on the PC into a static `.uib` binary command list. The C99 runtime executes inside a pre-computed static arena (\~7–8 KiB for an entire 6-screen app) and never calls `malloc`, measures text, or lays out elements on the PS2. | [@ophtml/layout](https://github.com/coffeedevsolutions/OPHTML/tree/main/packages/layout) [runtime/ps2ui.c](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) |
| `OH2` | **Pre-resolved pairwise HarfBuzz font kerning on EE** | Measures kerning pairs at compile time via HarfBuzz and pre-resolves pairwise advance adjustments to exact pixel values per font size into compact tables. The C99 pen evaluates pairwise kerning in real-time on the EE with zero floating-point division or font-scaling overhead. | [ps2ui\_bake/fontgen.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/baker/ps2ui_bake/fontgen.py) [ps2ui.c kerning](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) |
| `OH3` | **Instant 1-byte palette theme switching without VRAM re-upload** | Multiple themes (such as light and dark modes) share the same geometry, textures, and fonts in a single blob, differing only by a row in the tint table. Calling `ps2ui_theme_set()` updates a context pointer instantly with 0 bytes of VRAM transfer, requiring no asset reloading or GS re-initialization. | [ps2ui.h](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.h) [ps2ui.c](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) |
| `OH4` | **Runtime 2D coordinate offsets for motion and expanding layouts** | `ps2ui_offset_set(ctx, dx, dy)` offsets all primitive and texture coordinates at render time, allowing smooth programmatic translations, sliding sidebars (such as expanding navigation rails), carousels, and parallax scrolling layers on static baked geometry without re-baking. | [ps2ui.c offset](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) [BACKLOG F27](https://github.com/coffeedevsolutions/OPHTML/blob/main/BACKLOG.md) |
| `OH5` | **Runtime focus-subtree visibility masking with auto-bypassing navigation** | A 256-bit bitmask in `ps2ui_visible_set()` suppresses rendering of entire focusable subtrees (including backgrounds and borders) for empty or inactive elements. Crucially, `ps2ui_move()` automatically routes gamepad focus *past* hidden nodes rather than trapping navigation on invisible elements. | [ps2ui.c visibility](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) [BACKLOG F21](https://github.com/coffeedevsolutions/OPHTML/blob/main/BACKLOG.md) |
| `OH6` | **Automated CRT overscan safe area and multi-layer alpha contrast linter** Tool | Build-time static analysis tool enforcing NTSC/PAL CRT action-safe and title-safe margins. Evaluates text contrast across translucent alpha scrims by compositing against worst-case black and white background scenes underneath, and validates seated-distance legibility (11px/14px thresholds based on visual arcminutes). | [layout/src/lint.js](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/layout/src/lint.js) [findings.md (F-046)](https://github.com/coffeedevsolutions/OPHTML/blob/main/docs/findings.md) |
| `OH7` | **Interactive web browser theme simulator and testbed** Tool | `ps2ui serve` launches a local HTTP server that replays baked GS draw commands server-side and serves an interactive web preview with keyboard/controller D-pad navigation, theme switching, multi-screen navigation, and live slot text editing without requiring a PS2 console or emulator. | [ps2ui\_bake/serve.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/baker/ps2ui_bake/serve.py) [serve\_page.html](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/baker/ps2ui_bake/serve_page.html) |
| `OH8` | **Static VRAM budgeting and layout compiler** Tool | Models GS VRAM allocation at compile time, tracking 8 KiB page boundaries and 256 B block alignment groups for framebuffers, Z-buffers, CLUT palettes, and texture pages. Prevents console crashes and hangs by refusing over-budget themes at bake time with an itemized memory breakdown. | [ps2ui\_bake/vram.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/baker/ps2ui_bake/vram.py) [check-vram-model.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/tools/check-vram-model.py) |
| `OH9` | **Headless Play! emulator CI testbed with input scripting and frame diffs** Tool | Continuous integration harness that builds the console ELF, boots it headlessly in the Play! emulator under xvfb, injects scripted gamepad inputs (Down, R1, L1), captures GS framebuffers, and asserts pixel-level image diffs against Python reference renders. | [.github/workflows/hw.yml](https://github.com/coffeedevsolutions/OPHTML/blob/main/.github/workflows/hw.yml) [play\_input.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/console/tests/play_input.py) |
| `OH10` | **Fuzzed `.uib` loader with EE bus-alignment and malformed blob hardening** Fix | Runtime loader hardened with LibFuzzer and ASan/UBSan against corrupted or malicious blobs. Enforces strict 4-byte struct alignment and 16-byte glyph/kern table alignment (`PS2UI_ERR_ALIGN`) to protect against unaligned EE memory access bus errors when reading untrusted themes from storage. | [fuzz\_load.c](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/tests/fuzz_load.c) [ps2ui.c alignment](https://github.com/coffeedevsolutions/OPHTML/blob/main/runtime/ps2ui.c) |
| `OH11` | **Hard compiler safety limits for untrusted themes** Fix | Compile-time safety ceilings that reject untrusted or maliciously crafted themes exceeding safe hardware parameters: canvas max 2048px (hardware scanout ceiling), max 10,000 DOM elements, max 64 nesting levels, and max 32 megapixel source images. | [caps.py](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/baker/ps2ui_bake/caps.py) [limits.js](https://github.com/coffeedevsolutions/OPHTML/blob/main/packages/layout/src/limits.js) |

**What did not become a gap: The console launcher \& runtime overlap**

While OPHTML hides a standalone console game launcher (`console/ophtml.elf`) and sample environments (`opl-env`, `channel6`), its core game-loading and management capabilities directly overlap existing RiptOPL infrastructure and are not counted as gaps:

- **Neutrino No-IOP-Reset launch handoff:** OPHTML launches Neutrino using `-qb`, `-bsd=`, and `-dvd=` through `LoadELFFromFileWithPartitionNoReset`. RiptOPL already has full native No-IOP-Reset handoff ([`src/elfldr_noreset.c`](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/7f0c672a8d8d489eff57250cfb4c1519fc21a1b5/src/elfldr_noreset.c)), copying the child loader into BIOS-unused memory at `0x84000` and passing target paths and arguments to `ExecPS2` so Neutrino can read its config and ISO without resetting OPL's live storage mounts.
- **In-memory ISO9660 volume \& `SYSTEM.CNF` title ID extraction:** OPHTML traverses sector 16 PVD records and parses `SYSTEM.CNF` in memory. RiptOPL already performs sector 16 PVD root-directory traversal in memory to extract `BOOT2` game IDs and creation timestamps ([`src/retrogem.c`](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/7f0c672a8d8d489eff57250cfb4c1519fc21a1b5/src/retrogem.c) and [`src/ps2cnf.c`](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/7f0c672a8d8d489eff57250cfb4c1519fc21a1b5/src/ps2cnf.c)).
- **Dynamic cover art streaming \& VRAM texture caching:** OPHTML's streaming texture slots overlap RiptOPL's dedicated async texture worker ([`src/texcache.c`](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/7f0c672a8d8d489eff57250cfb4c1519fc21a1b5/src/texcache.c)), which provides lookahead caching, multi-epoch invalidation, chunked staging, memory clamps, and SIO2 controller-bus read throttling.
- **Virtualized list windowing \& selection binding:** OPHTML's `ps2ui_list` windowing and selection clamping are standard OPL core features in RiptOPL's item and GUI management.
- **Multi-device \& SD2PSX/MMCE support:** USB, internal HDD, MX4SIO, and MMCE channel support are already fully functional in RiptOPL's storage drivers and RetroGEM/SD2PSX integration.

**Validation status and emulator testing**

OPHTML v0.10.0's `ophtml.elf` launcher has booted and proven its D-pad navigation and list virtualisation inside the Play! emulator in CI (via automated pad input injection and frame diffing). However, because Play! does not emulate USB, HDD or memory card controllers, physical-console bench cases C1–C8 remain formally `[open]` pending user sitting reports. Conversely, its underlying `ps2ui` GS rasterization runtime has undergone extensive physical PS2 hardware validation across multiple test sessions (documented in `docs/bench-phase1.md` and `docs/bench-phase2.md`).

<a name="upstream-prs"></a>

## Upstream OPL pull requests

[ps2homebrew/Open-PS2-Loader](https://github.com/ps2homebrew/Open-PS2-Loader/pulls) — RiptOPL is built
on upstream's master branch, so the gaps here are pull requests not yet merged there.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `U1` | **Per-game parental lock** | A Parental Lock toggle in a game's settings; starting that game asks for the parental lock password. | [PR #1779](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1779) |
| `U2` | **Remembered per-game cheat selections** | Saves which optional cheats were enabled for each game, by cheat name, with master codes always on. | [PR #1748](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1748) |
| `U3` | **Disc size from the real media** Fix | Out-of-bounds read checks use the image's real sector count instead of the ISO volume field, so discs mastered with a short volume (Zombie Zone, Demolition Girl) boot again. RiptOPL still reads the volume field. | [PR #1763](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1763) |
| `U4` | **In-game reset without the VBLANK interrupt** Fix | Checks the in-game reset button combo from a timer instead of the VBLANK handler; titles that black-screened with the old hook boot, and in-game reset still works. | [PR #1762](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1762) |
| `U6` | **Launch announcement for Discord rich presence** | When a game starts, a small UDP broadcast carries its title ID so a PC listener can set Discord rich presence. | [PR #1736](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1736) |
| `U9` | **Bluetooth controller input lag** Investigate | Shortens [PADEMU](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PADEMU) Bluetooth polling delays to remove input lag. As submitted it also turns off rumble and the menu's pad delay, so it is a lead rather than a finished fix. | [PR #1675](https://github.com/ps2homebrew/Open-PS2-Loader/pull/1675) |

<a name="boliviaos"></a>

## BoliviaOS

[boliviaos.site](https://boliviaos.site/) — an OPL-based environment that adds file management,
media and system tools around game loading. Its source is not published, so these entries come from the features its
site lists.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `B1` | **File explorer** | Browse and move files across memory cards, USB, HDD and host from inside the loader, with transfers checked against the source. | [boliviaos.site](https://boliviaos.site/) |
| `B2` | **Music player** | Plays MP3 and OGG files with ID3 tags and a spectrum visualizer. | [boliviaos.site](https://boliviaos.site/) |
| `B3` | **Image and font viewers** | Views JPG and PNG images with zoom and transparency inspection, and TrueType fonts with Unicode coverage. | [boliviaos.site](https://boliviaos.site/) |
| `B4` | **Text editor, code editor and terminal** | Edits `.txt` and `.cfg` files, with a JavaScript editor and a command terminal. | [boliviaos.site](https://boliviaos.site/) |
| `B5` | **Memory card format and repair** | Low-level memory card formatting and repair through Memory Card Annihilator. | [boliviaos.site](https://boliviaos.site/) [Memory Card Annihilator](https://github.com/ffgriever-pl/Memory-Card-Annihilator) |
| `B6` | **USB keyboard** | USB HID keyboard input. | [boliviaos.site](https://boliviaos.site/) |
| `B7` | **PDF viewer** | Reads PDF documents. The site lists it as still in development. | [boliviaos.site](https://boliviaos.site/) |

<a name="ps2-launcher"></a>

## PS2-Launcher

[Irfanlesnar/PS2-Launcher](https://github.com/Irfanlesnar/PS2-Launcher) — an OPL-based launcher with a
console-style interface. Checked against its published v4.0 source, not only its README.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `P1` | **Xbox One and Series controllers over USB** | Wired Xbox controllers through a new IOP driver. RiptOPL supports DualShock 3, DualShock 4 and DualSense. | [modules/xboxusb](https://github.com/Irfanlesnar/PS2-Launcher/tree/main/modules/xboxusb) |
| `P2` | **Download covers from the PS2** | Fetches missing covers, or refreshes all of them, over the network from the console. | [src/opl.c](https://github.com/Irfanlesnar/PS2-Launcher/blob/main/src/opl.c) [PS2-Launcher-Manager](https://irfanlesnar.github.io/PS2-Launcher-Manager/) |
| `P3` | **One games list across every device** | A single Games list combining every connected source, part of its console-style interface. | [src/opl.c](https://github.com/Irfanlesnar/PS2-Launcher/blob/main/src/opl.c) |
| `P4` | **Hold SELECT to leave a game** | Holding SELECT for 7–10 seconds in a game returns to the launcher, an alternative to the multi-button [in-game reset](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/In-Game-Reset) combo. | [ee\_core/src/padhook.c](https://github.com/Irfanlesnar/PS2-Launcher/blob/main/ee_core/src/padhook.c) |
| `P5` | **Launch transition animation** | An animated transition as a game starts. OPL-Evolution adapted it too. | [src/opl.c](https://github.com/Irfanlesnar/PS2-Launcher/blob/main/src/opl.c) |

<a name="orbit"></a>

## ORBIT

[danielnuld/ps2-launcher](https://github.com/danielnuld/ps2-launcher) by
[danielnuld](https://github.com/danielnuld) — a standalone PS2 launcher built around Neutrino.
Audited against [`d015baf7`](https://github.com/danielnuld/ps2-launcher/commit/d015baf7e4c004fa5db6964dc6bedd16484ea45d)
and RiptOPL [`rebuild/main@dc6206f6`](https://github.com/NathanNeurotic/Open-PS2-Loader/commit/dc6206f60bf8175d88946c175e839d59ada9d9ab).
These are capability differences, not claims that every game or storage device has passed on a console.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `OR1` | **Animated PS2 save icons on game cards** | Reads a game's newest save from a physical or virtual memory card, parses its `icon.sys` and 3D icon mesh, and renders the animated model on the selected game's card. RiptOPL stamps its own memory-card save icon but does not parse and display each game's save model. | [icon.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/icon.c) [launcher.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/launcher.c) |
| `OR2` | **Create a per-game VMC on first play** | With virtual cards selected, creates an 8 MB card on the game's device when play starts; a UDPFS game asks the companion server to provide its card. RiptOPL can create and assign per-game VMCs through its settings dialog, but does not do this automatically at first launch. ORBIT's own phase-14 report records host and PCSX2 checks and leaves the physical-console VMC gate open. | [launcher.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/launcher.c) [vmc.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/vmc.c) [phase-14 evidence](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/docs/phase14-results.md) |
| `OR3` | **RetroAchievements telemetry with Neutrino games** | ORBIT passes a watch list to its Neutrino fork and loads an in-game agent that streams watched memory to xeRAbora. RiptOPL's RA flavour loads telemetry through its own OPL core and explicitly excludes Neutrino and UDPFS launches. ORBIT reports one real-console UDPFS/Neutrino session with snapshots; that does not establish broad game compatibility. | [launcher.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/launcher.c) [Neutrino agent](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/third_party/neutrino-igr/ra.c) [console report](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/docs/phase17-results.md) |
| `OR4` | **Browse achievement titles and progress on the console** | The selected game's panel lists individual achievement titles, descriptions, points and earned state. RiptOPL's RA support check shows the title and aggregate counts returned by the PC client, but has no per-achievement browser. ORBIT's phase-16b report records host/PCSX2 checks for this panel and leaves the console check open. | [launcher.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/launcher.c) [achievements.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/achievements.c) [phase-16b evidence](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/docs/phase16b-results.md) |
| `OR5` | **Companion catalog for UDPFS games** Optional | An HTTP companion service lists titles, paths, IDs and precomputed RA hashes for games whose ISO data is served through UDPFS, without mounting UDPFS in the menu. RiptOPL already lists UDPFS files through its filesystem driver and has a separate `games.csv` catalog for HTTP streaming; this row tracks ORBIT's distinct UDPFS catalog workflow, not a missing ability to list or launch UDPFS games. | [launcher.c](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/launcher.c) [orbit\_catalog.py](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/tools/orbit_catalog.py) [console report](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/docs/phase17-results.md) |

**ORBIT overlap and validation**

ORBIT's on-console HTTPS cover fetch overlaps [P2](#ps2-launcher); its combined-source library and animated launch screen overlap P3 and P5; and its resumable Neutrino in-game menu overlaps the capability tracked in [T3](#project-titan) and [LU8](#luna). ORBIT's [phase-13 report](https://github.com/danielnuld/ps2-launcher/blob/d015baf7e4c004fa5db6964dc6bedd16484ea45d/docs/phase13-results.md) records a menu pass in one game at 480p, with other video modes and later core builds needing separate checks. Those overlaps receive no new OR-series IDs. ORBIT's standard-source and Neutrino per-game options, PS1/Apps paths and two interface languages also have RiptOPL counterparts.

<a name="project-titan"></a>

## Project Titan Magenta Edition

[sobecapaklebs-dev/project-titan-magenta-edition](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition)
— a PS2 operating-system/system-platform project with its own shell, services, application runtime and integrated
Titan Neutrino / Titan UL game engines. Re-audited against [`main@2a69c259`](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/commit/2a69c259c80e351da118cb416de1e6f0129e2816)
with [`VERSION` 0.3.93-rc17](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/VERSION).

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `T1` | **Graphics patches kept apart from cheats** | Graphics patches such as widescreen live in `ENH/<id>.enh`, separate from gameplay cheats in `CHT/`. Per-game selections persist independently and graphics patches can carry `@auto` / `@experimental` metadata. RiptOPL currently feeds these through its normal cheat path instead of a separate enhancement class. | [TITAN\_GAME\_PATCHES.md](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/TITAN_GAME_PATCHES.md) |
| `T2` | **Installable TPKG apps, in-process runtime and SDK** | TPKG v2 can install native R5900 application modules that execute inside Titan's application runtime and consume shared UI, input, notification, storage and media services. A public App/Game SDK lets software target Titan itself rather than only launching a separate ELF. | [README](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition#product-components) [TPKG format](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/TITAN_PACKAGE_FORMAT.md) [SDK](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/reference/TITAN_STANDALONE_SDK.md) |
| `T3` | **Smart IGR overlay with Resume / Return** Hardware pending | For titles with a safe compatibility profile, Titan can suspend the running title, show a small in-game overlay, then resume the same threads without ResetEE/GS/IOP or return through the engine cleanup path. Unknown titles fail closed to return-only/legacy behavior. RiptOPL's IGR returns out of the game; it has no equivalent resumable in-game overlay. | [TITAN\_SMART\_IGR.md](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/history/imported-root-artifacts/TITAN_SMART_IGR.md) |
| `T4` | **Named user profiles with per-profile VMC** | Up to four named users can be created, selected and renamed, each carrying its own avatar and VMC path. RiptOPL has per-game VMC configuration but no system-wide user/profile layer that selects an exclusive VMC by user. | [titan\_user\_profile.h](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/kernel/src/services/titan_user_profile.h) [titan\_profile\_storage.c](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/kernel/src/services/titan_profile_storage.c) |
| `T5` | **Notification center and background-progress UI** | A system Notifications page and top status/ticker surface alerts plus background activity and download progress, including transfer bytes, percentage and speed. RiptOPL has transient dialogs/status text but no comparable system notification/activity service. | [titan\_notifications.h](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/kernel/src/ui/titan_notifications.h) [titan\_shell\_catalog.c](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/kernel/src/ui/titan_shell_catalog.c) |
| `T6` | **Integrated lightweight web browser** | An installed system app stays inside the running shell and provides URL entry, lightweight HTML text/link parsing, scrolling and back/forward history. HTTP uses PS2IP directly; HTTPS is translated through Titan's configurable Stream Bridge. RiptOPL has network game protocols but no interactive web browser. | [Internet / Titan Browser](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/apps/internet-browser/README.md) |
| `T7` | **Transactional `.pup` system updater** | Settings can discover forward-only TPUP update packages, verify table/payload CRCs, stage files privately and roll back already-published files if a multi-file update fails. RiptOPL updates are distributed as release artifacts rather than installed by an in-console transactional updater. | [SYSTEM\_UPDATE\_PUP.md](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/SYSTEM_UPDATE_PUP.md) |
| `T8` | **Installable animated scene themes with audio** | `.tthm` packages can provide full HOME/TOP scene frames, reversible transition keyframes, bounded idle loops, background music, navigation/interface sounds and icon styling. RiptOPL's theme engine does not have Titan's packaged state/keyframe scene-animation model. | [THEME\_AUTHORING.md](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/THEME_AUTHORING.md) |
| `T9` | **Xbox Bluetooth/BLE plus USB keyboard and mouse input** Hardware pending | Titan's Unified Input has source paths for Bluetooth-capable Xbox One and Xbox Series pads over Bluetooth/BLE, plus USB keyboard and mouse input. Wired Xbox USB is already counted as [P1](#ps2-launcher); this row counts Titan's additional Bluetooth/HID input classes. Titan explicitly labels these host-contract PASS but physical-PS2 validation pending. | [Modern Controller Matrix](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/history/imported-root-artifacts/TITAN_MODERN_CONTROLLER_MATRIX.md) |
| `T10` | **Repository-backed package download pipeline** Target pending | Titan can accept a static repository catalog, resolve package/dependency metadata, queue HTTP/HTTPS package downloads, verify size and SHA-256 plus TPKG structure, then atomically publish the package for installation. Its documentation calls this a Store foundation rather than a finished storefront and says real target downloads remain pending. | [Store architecture](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/TITAN_STORE_ARCHITECTURE.md) [Download Service](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/blob/main/docs/TITAN_DOWNLOAD_SERVICE.md) |

**Titan validation and overlap notes**

Titan distinguishes source/host-contract completion from physical-PS2 validation. In particular, Smart IGR, the modern-controller paths and Store/Download path are kept above because this page audits implemented code capabilities, but Titan's own hardware/target-pending labels are preserved rather than treating them as proven compatibility.\
\
Several other Titan capabilities are real but do not get extra T-series IDs because the same RiptOPL gap is already represented elsewhere on this page: direct cover/background fetching overlaps [P2](#ps2-launcher), its native wLaunchELF work overlaps [B1](#boliviaos), Project NES overlaps [R1](#retrolauncher), its launch transition overlaps [P5](#ps2-launcher), and wired Xbox USB overlaps [P1](#ps2-launcher). Titan's Neutrino/UL launching, VMC support and ordinary PS2RD cheats also have RiptOPL equivalents and are not gaps by themselves.

<a name="opl-evolution"></a>

## OPL-Evolution

[officialjuicedesigns/OPL-Evolution](https://github.com/officialjuicedesigns/OPL-Evolution) — an
experimental OPL fork with a unified PS2 and PS1 dashboard.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `E1` | **Controller, memory card, storage and network status** | A status strip showing each controller port, both memory card slots, the storage source and the network state. | [src/evo\_ui.c](https://github.com/officialjuicedesigns/OPL-Evolution/blob/evo-development/src/evo_ui.c) |

<a name="xerabora"></a>

## xeRAbora

[hacan359/xerabora](https://github.com/hacan359/xerabora) — the PC client RiptOPL's
[RetroAchievements](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/RetroAchievements) build talks to. Its console code lives on hacan359's OPL fork,
branch [`ra`](https://github.com/hacan359/Open-PS2-Loader/tree/ra).

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `H1` | **RetroAchievements pointer chains** | Achievements that read game memory through a pointer can unlock. Without it, they never trigger — 22 of 50 in one measured achievement set. | [commit 0c5f61a3](https://github.com/hacan359/Open-PS2-Loader/commit/0c5f61a31c2b54bdd9424af0bb6da2721818e8b0) |

<a name="retrolauncher"></a>

## RETROLauncher

[Spaghetticode-Boon-Tobias/RETROLauncher](https://github.com/Spaghetticode-Boon-Tobias/RETROLauncher)
— a launcher written in Lua for the Enceladus environment, covering retro emulators alongside PS2 and PS1 games.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `R1` | **Retro emulator ROM libraries** | Libraries of retro ROMs launched through emulators such as RetroArch, SNESticle and TempGBA. | [README](https://github.com/Spaghetticode-Boon-Tobias/RETROLauncher#readme) |

<a name="modulo-r1"></a>

## Modulo R1

[AdityaKumar7209/Modulo-R1-Beta-Preview---PS2](https://github.com/AdityaKumar7209/Modulo-R1-Beta-Preview---PS2)
— a Neutrino-based loader in beta. Only its PC server source is published.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `M1` | **Choose between several network servers** Optional | Lists every UDPFS server found on the network and lets you pick one. RiptOPL already finds a server automatically — see [Network Boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot). | [README](https://github.com/AdityaKumar7209/Modulo-R1-Beta-Preview---PS2#readme) |

<a name="nhddl"></a>

## NHDDL

[pcm720/nhddl](https://github.com/pcm720/nhddl) — a deliberately small Neutrino front-end whose
README explicitly keeps OPL-only features such as PADEMU, IGR and cheats out of scope unless Neutrino itself provides
them. Audited against the released [v1.2.2](https://github.com/pcm720/nhddl/tree/v1.2.2) code and documentation.
The core features most likely to look unique at first glance are already present in RiptOPL: PixelFX/RetroGEM visual
Game ID signalling, per-title SD2PSX/MemCard PRO2 card switching, cover art, persistent title caching, remembered
last-played selection, global and per-game Neutrino arguments, VMC handoff and the principal Neutrino storage backends.
The two remaining differences below are launcher/network conveniences rather than missing game-source support.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `N1` | **Generic forward-boot CLI** Optional | Launching NHDDL with `-mode=<type>` and `-dvd=<path>` bypasses its UI and hands the target straight to Neutrino; `-noinit` can reuse an environment whose modules are already loaded. RiptOPL has positional HDD/BDM autolaunch entry points, but not an equivalent documented generic backend/path command line. | [Forward Boot Mode](https://github.com/pcm720/nhddl/blob/v1.2.2/README.md#forward-boot-mode) |
| `N2` | **Reuse `SYS-CONF/IPCONFIG.DAT` for UDPFS IP** Optional | When no explicit `udpfs_ip` is supplied, NHDDL can obtain the PS2 network address from the wLaunchELF/uLaunchELF-style `SYS-CONF/IPCONFIG.DAT`. RiptOPL's [UDPFS](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot) path currently uses its own Network settings and the active Neutrino TOML instead of inheriting that shared file. | [UDPFS documentation](https://github.com/pcm720/nhddl/blob/v1.2.2/README.md#udpfs) [IPCONFIG.DAT fix](https://github.com/pcm720/nhddl/commit/81905e1f68f50ded828fe59a04f6313a9c4f21de) |

**What did not become a gap**

NHDDL's visual Game ID output and SD2PSX/MemCard PRO2 per-title switching both have direct RiptOPL equivalents.
RiptOPL also already remembers the last-played title, caches parsed ISO metadata, supports global and per-game Neutrino
arguments, and can hand VMCs to Neutrino. NHDDL's backend-forcing ELF filename suffixes are a different configuration
interface for selecting a device mode, not a separate game-loading capability, so they are not counted independently.

<a name="luna"></a>

## LUNA

[dnunezx/LUNA](https://github.com/dnunezx/LUNA) by [darkladark](https://github.com/dnunezx) — **Lightweight Unified Neutrino Access**, a
new visual loader built from pinned NHDDL and Neutrino sources, and **our #1 recommended alternative to RiptOPL**
for lightweight, customized Neutrino gameplay (see [Credits](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Credits#darkladark)). Audited against current
[`main@23112ec`](https://github.com/dnunezx/LUNA/commit/23112ecce73823b13d11d57fda0abd5968808d7c);
the published [v1.0.0-rc.1](https://github.com/dnunezx/LUNA/releases/tag/v1.0.0-rc.1) tag points to
`f758fa0b`. LUNA preserves NHDDL's scanning/launch contracts but adds an original multi-view frontend,
per-drive state handling and Neutrino-side shutdown work.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `LU1` | **Constellation spatial library view with Random Scan** | Places the ten-entry artwork window on an irregular constellation map and animates focus between spatial anchors. Square starts **Random Scan**: it chooses a different title, walks toward it one adjacent cache step at a time and cancels immediately on deliberate navigation. RiptOPL has no spatial-map or random-title browsing mode. | [view\_constellation.c](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/view_constellation.c) [Random Scan control](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/gui.c) |
| `LU2` | **Orbit depth-sorted ring library view** | Renders the selected game at the front of a tilted ring while the other cached covers move around it with perspective narrowing, size/brightness/opacity depth falloff and explicit rear-to-front sorting. RiptOPL's Coverflow is a linear carousel and has no equivalent orbital presentation. | [view\_orbit.c](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/view_orbit.c) |
| `LU3` | **Grid fast-track paging with deferred artwork and page cascades** | The 4×4 Grid keeps three page buffers and two selected-cover buffers. Shoulder taps request one page; holding L1/L2 or R1/R2 enters a 140 ms fast-track step loop after a 500 ms hold, suppressing intermediate PNG work until release. Normal page changes prepare the destination first and then run a staggered row cascade. The basic idea of a grid is already tracked as [O1](#oplattice); this row records LUNA's additional navigation/cache behavior rather than counting Grid twice. | [navigation constants](https://github.com/dnunezx/LUNA/blob/main/nhddl/include/ui/navigation.h) [Grid state/input](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/gui.c) [Grid renderer](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/view_grid.c) |
| `LU4` | **Animated rotating `ICO` disc-label artwork** | Classic view pairs the normal OPL `_COV.png` with `_ICO.png` disc art and rotates the disc texture continuously on a textured quad. RiptOPL already understands `ICO` as disc artwork and can toggle it at runtime, so the gap is specifically the animated disc presentation, not disc-art support itself. | [view\_classic.c](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/ui/view_classic.c) [paired-art fidelity note](https://github.com/dnunezx/LUNA/blob/main/NHDDL_FIDELITY.md) |
| `LU5` | **Per-drive Favorites that travel with the game HDD** Optional | LUNA resolves Favorites against the selected title's metadata device and stores them under that drive's `/LUNA/favorites.txt`; swapping game HDDs therefore swaps the Favorites set with the library. RiptOPL deliberately keeps one cross-device `favourites.bin` beside its shared master configuration, so this is a different persistence model rather than missing Favorites functionality. | [favorites.c](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/favorites.c) [RiptOPL favsupport.c](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/7f0c672a8d8d489eff57250cfb4c1519fc21a1b5/src/favsupport.c) |
| `LU6` | **Staged temp-file writes for key persistent library state** Fix | LUNA writes a complete temporary file before replacing `favorites.txt`, `lastTitle.bin` and the ISO title-ID `cache.bin`; readers can recover completed temporary last-title/cache records after interrupted replacement. RiptOPL has substantial config-write verification/restore logic, but its centralized Favorites store still opens `favourites.bin` with `O_TRUNC` and writes the replacement in place. | [Favorites staging](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/favorites.c) [last-title staging](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/options.c) [cache staging](https://github.com/dnunezx/LUNA/blob/main/nhddl/src/devices/iso.c) |
| `LU7` | **Neutrino physical power-button DEV9-safe shutdown** Fix | LUNA modifies Neutrino's IOP CD/DVD service so the native front-panel power event is handled by a priority-1 listener: it stops/synchronizes active emulated optical work, invokes DEV9's shutdown export when present, then issues the normal `sceCdPowerOff`. RiptOPL's OPL core already has its own orderly IGR/power-off path, but its **Neutrino** core does not include this coordinated DEV9 shutdown behavior. | [LUNA cdvdfsv.c](https://github.com/dnunezx/LUNA/blob/main/neutrino/iop/cdvdfsv/src/cdvdfsv.c) [RiptOPL Neutrino baseline](https://github.com/NathanNeurotic/neutrino/blob/master/iop/cdvdfsv/src/cdvdfsv.c) |
| `LU8` | **Neutrino in-game return / IGR** WIP | LUNA extends the **Neutrino** runtime itself with a held `L1+L2+R1+R2+START+SELECT` IGR path. After 45 VBlank frames (roughly one second) it calls LUNA's shutdown RPC to quiesce optical/DEV9 activity, then uses the configured `eec.ExitPath` as the return ELF path, resets IOP and EE/GS state, and uses `ExecPS2()` to return directly to the memory-card ELF. RiptOPL has OPL-side IGR, but games launched through its current Neutrino core do **not** have Neutrino IGR, so this is a distinct missing runtime capability. LUNA's current README still labels in-game return Work in progress, so the gap is tracked as WIP rather than presented as a stable feature. | [pad hook / combo](https://github.com/dnunezx/LUNA/blob/main/neutrino/ee/ee_core/src/padhook.c) [EE IGR RPC client](https://github.com/dnunezx/LUNA/blob/main/neutrino/ee/ee_core/src/luna_igr_rpc.c) [IOP shutdown RPC](https://github.com/dnunezx/LUNA/blob/main/neutrino/iop/cdvdfsv/src/cdvdfsv.c) [RiptOPL IGR scope](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/IGR-Reference) |

**LUNA overlap and validation notes**

LUNA inherits NHDDL's storage discovery, title cache, Neutrino arguments and launch handoff, so the existing N1/N2 audit is
not duplicated here. Classic is still fundamentally a list, Collection overlaps RiptOPL's Coverflow, the basic Grid
concept is already O1, and ordinary Favorites/disc-art support already exists in RiptOPL. LUNA's square
`/ART/PSBBN/<TITLE_ID>.png` cache is treated as support for its new views rather than another standalone gap.
Its HDD-only library filter and ATA-only `mass1:` probe shortcut are intentional scope/performance choices, not
general capabilities RiptOPL lacks.

**LU8 is source-backed but still marked WIP by LUNA**

LUNA's source contains the Neutrino-side pad hook, `0x80000598` shutdown RPC and direct ELF-return
path, while the v1.0.0-rc.1 release text and `FMCB.md` also describe direct return. The **current top-level
README nevertheless marks in-game return as Work in progress**. LU8 is therefore counted because it is a concrete
Neutrino capability RiptOPL does not have, but it remains explicitly labeled WIP rather than being represented as a
finished or hardware-proven feature.

**Hardware evidence scope**

LUNA's current `FMCB.md` says the complete 2026-09-19 FMCB package passed user-reported testing on the tested
fat PS2 / adapter setup, while the fidelity/build notes separately distinguish PCSX2 visual checks from physical-console
proof for individual UI paths. The rows above describe code that exists in the published tree; they do not generalize
one reported package pass to every console, adapter, storage mode or individual visual behavior.

<a name="extended-apa"></a>

## Extended APA

[L10N37/Open-PS2-Loader-Extended-APA](https://github.com/L10N37/Open-PS2-Loader-Extended-APA) — an OPL
build for internal HDDs formatted with PS2 HDD Manager's banked APA layout.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `L1` | **APA HDDs over 2 TiB** Not planned | Splits a large internal HDD into APA “banks” and lists and launches games from every bank. RiptOPL stays on the standard APA layout — see [Internal HDD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD#apa-pfs). | [EXTENDED\_APA.md](https://github.com/L10N37/Open-PS2-Loader-Extended-APA/blob/main/EXTENDED_APA.md) |

<a name="e2opl"></a>

## E2OPL

[E2OPL](https://sourceforge.net/projects/e2opl/) — a historical OPL branch whose defining change was
read-only EXT2 support for USB storage. Its published README requires the EXT2 partition to be first, uses 4096-byte
blocks and supports ISO files rather than USBExtreme splitting.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `X1` | **EXT2 USB filesystem support** | Loads PS2 ISO images from a read-only EXT2 USB partition, avoiding FAT32's 4 GiB file limit and fragmentation requirement. RiptOPL supports FAT/exFAT-style BDM filesystems but has no EXT2 filesystem driver, so this remains a distinct storage-format capability even though exFAT solves most of the same practical problem today. | [SourceForge project](https://sourceforge.net/projects/e2opl/) [source README](https://sourceforge.net/p/e2opl/code/HEAD/tree/trunk/README) |

<a name="modular-pademu"></a>

## Open PS2 Loader Modular PADEMU

[belek666/Open-PS2-Loader `modularPademu`](https://github.com/belek666/Open-PS2-Loader/tree/modularPademu)
— a 2020 experimental branch that split PADEMU into controller-specific modules. DS3/DS4 overlap modern OPL,
and its Xbox One USB path overlaps [P1](#ps2-launcher); the two controller classes below still have no
equivalent module in RiptOPL.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `MP1` | **Xbox 360 controllers over USB** Historical | A dedicated wired-Xbox-360 module recognizes Microsoft and several third-party VID/PID pairs, translates reports to DualShock 2 input and drives LEDs/rumble. RiptOPL has no `xbox360usb` PADEMU module. | [xbox360usb.c](https://github.com/belek666/Open-PS2-Loader/blob/modularPademu/modules/pademu/xbox360usb/xbox360usb.c) |
| `MP2` | **Generic USB HID gamepads** Historical | A generic HID module parses a USB gamepad's HID report descriptor and maps buttons, hats and axes into the emulated DS2 report instead of requiring a controller-specific driver. This is separate from Titan's keyboard/mouse support and BoliviaOS's USB keyboard support. | [hidusb.c](https://github.com/belek666/Open-PS2-Loader/blob/modularPademu/modules/pademu/hidusb/hidusb.c) |

**Modular PADEMU status**

These are historical source capabilities, not claims of current RiptOPL-era hardware validation. The branch head is
[`66b93542`](https://github.com/belek666/Open-PS2-Loader/commit/66b935422bc83619fc30187418cbf189c375002a)
from 2020\. Its Xbox One USB module is not counted separately because modern Xbox One / Series USB support is already P1.

<a name="uopl-historical"></a>

## uOPL (historical)

[slimpuggamer/uOPL `uOPL-1`](https://github.com/slimpuggamer/uOPL/tree/uOPL-1) — the
historical uOPL line mirrored by [NathanNeurotic/uOPL](https://github.com/NathanNeurotic/uOPL). Most of the
features that once distinguished it are now directly present in RiptOPL: Favorites, Coverflow, per-game Neutrino,
Mode 7, legacy `mass:` app paths, the extra theme keys, one-button Disable All in the cheat selector and
cancellation of pending artwork work during launch.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `K1` | **Write debug logs to a BDM device** Debug build | Debug builds can switch `LOG()` from the normal debug transport to a block-device file and append messages to `mass0:opllog.txt`. RiptOPL still has UDP/PPC/DECI2-style debug output, but no equivalent **BD Debug Log** setting or file-backed BDM logger. | [include/ioman.h](https://github.com/slimpuggamer/uOPL/blob/uOPL-1/include/ioman.h) [src/ioman.c](https://github.com/slimpuggamer/uOPL/blob/uOPL-1/src/ioman.c) |

<a name="rrve"></a>

## RRVE / exaconn OPL wheel work

[exaconn/Open-PS2-Loader](https://github.com/exaconn/Open-PS2-Loader) — the repository previously
listed here as the wOPL Ridge Racer V Edition. Its current 2026 source has moved beyond that label and contains
Logitech wheel work on `master`, plus a companion
[`Driving-Force-2-negCon-Edition`](https://github.com/exaconn/Open-PS2-Loader/tree/Driving-Force-2-negCon-Edition)
branch. The entry below describes the code that actually exists now rather than inferring features from the old RRVE name.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `RR1` | **USB Driving Force wheel with negCon presentation** Experimental | The DS34 USB path recognizes Logitech wheel devices, parses wheel/pedal reports and applies a spring/auto-centering command. The companion branch presents that wheel through the PS1 `negCon` protocol (`0x23`) instead of only emulating a normal DS2, which is useful to titles designed around negCon-style analog steering. RiptOPL's DS34 USB driver has no Logitech `dfreport` / negCon path. | [Logitech definitions](https://github.com/exaconn/Open-PS2-Loader/commit/3ab34d2028e3da9592b99b4681a7cdb324e3a070) [auto-centering](https://github.com/exaconn/Open-PS2-Loader/commit/e70e6cbddf39a68497c28b302d19695ee2ce753a) [negCon branch](https://github.com/exaconn/Open-PS2-Loader/tree/Driving-Force-2-negCon-Edition) |

<a name="sopl"></a>

## Stable Open PS2 Loader (sOPL)

[mystyq/Stable-Open-PS2-Loader](https://github.com/mystyq/Stable-Open-PS2-Loader) — a
stability-focused fork. Its artwork TAR caching, large-list work, BDM HDD support, game-size fixes, MMCE work and
other older changes either exist in RiptOPL or have since been superseded there. One lower-level ATA behavior remains
materially different.

| ID | Feature | What it does | Source |
| --- | --- | --- | --- |
| `S1` | **ATA DRDY waiting for slow-starting SMR / SSD drives** Fix | sOPL's in-game ATAD path adds an `ata_wait_until_ready()` loop that waits for BUSY to clear and DRDY to assert at driver start and around ATA commands. It was introduced specifically for newer SMR/SSD drives that can take longer to become ready. RiptOPL has its own post-ATAD settling and HDD-detection safeguards, but its current `cdvdman/atad.c` does not implement this in-driver DRDY wait strategy. | [commit 3495d55b](https://github.com/mystyq/Stable-Open-PS2-Loader/commit/3495d55b96ce72497b6a922ab540ac76a58ca74a) [current atad.c](https://github.com/mystyq/Stable-Open-PS2-Loader/blob/master/modules/iopcore/cdvdman/atad.c) |

**sOPL TAR claims vs. audited source**

The May 2026 sOPL release text advertises `ART/art.tar`, `CFG/cfg.tar` and `CHT/cht.tar`.
The published `release` tag points to an older commit, while current `master` visibly carries the
ART reader/cache path. This survey does not turn an unlocated release-note claim into a separate gap. More importantly,
RiptOPL `rebuild/main` now has a unified TAR engine for all three archive kinds, including
`art_cache.bin`, `cfg_cache.bin` and `cht_cache.bin`, so none of those archive features
is a current RiptOPL gap regardless.

**Awaiting Comparison cleared**

All eight variants that were previously reserved for comparison have now been audited. OPL Daily Build, Grimdoomer OPL
and X2P produced no remaining unique RiptOPL gap and are recorded in [Checked, nothing missing](#checked).
The five sources above produced six confirmed entries.

<a name="checked"></a>

## Checked, nothing missing

Surveyed with the rest. Everything these offer is already in RiptOPL or does not apply to it.

| Project | Why nothing is listed |
| --- | --- |
| [ps2homebrew/Open-PS2-Loader](https://github.com/ps2homebrew/Open-PS2-Loader) | RiptOPL is built on its master branch. Its open pull requests are listed above under [Upstream OPL pull requests](#upstream-prs). |
| [ps2-mmce/Open-PS2-Loader](https://github.com/ps2-mmce/Open-PS2-Loader) | MMCE support, switching MMCEs to the boot card during in-game reset, and VMC groups are all in RiptOPL; the rest are upstream fixes. |
| [Docmine17/Open-PS2-Loader-HTTP](https://github.com/Docmine17/Open-PS2-Loader-HTTP) | RiptOPL's [HTTP](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP) protocol comes from this project. Its only later change is an example `games.csv`. |
| [NathanNeurotic/xerabora](https://github.com/NathanNeurotic/xerabora) | A fork of hacan359's xeRAbora with no changes of its own; the upstream change is H1. |
| [SvenGDK/Open-PS2-Loader](https://github.com/SvenGDK/Open-PS2-Loader) | An OPL v1.0.0 build for PSX DESR consoles. Everything it lists is in upstream OPL 1.2, which RiptOPL is based on. |
| [rodrigo1593-dev/oplfork](https://github.com/rodrigo1593-dev/oplfork) | Two experiments with PADEMU module loading. The same author's Bluetooth change is U9. |
| [PS2-Widescreen/OPL-Widescreen-Cheats](https://github.com/PS2-Widescreen/OPL-Widescreen-Cheats) | A widescreen cheat collection that works with RiptOPL's [cheat engine](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Cheats) as it is. |
| [ps2homebrew/Open-PS2-Loader-lang](https://github.com/ps2homebrew/Open-PS2-Loader-lang) | RiptOPL builds its [UI languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages) from this repository, including Galician and Serbian. |
| [ps2homebrew/HDLGameInstaller](https://github.com/ps2homebrew/HDLGameInstaller) | A separate app that installs games into APA partitions. RiptOPL does not write APA partitions. |
| [Open PS2 Loader Daily Build (OPL DB / OPL TA)](https://github.com/Jay-Jay-OPL/OPL-Daily-Builds) | Its historical ELM/PS1 page is superseded by RiptOPL's dedicated [PS1 Games](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games) view and current POPSTARTER/Ember paths. Its theme sound effects, startup audio and related theme assets are also already present or extended in RiptOPL's current sound/theme engine. |
| [grimdoomer/Open-PS2-Loader](https://github.com/grimdoomer/Open-PS2-Loader) | The exFAT/GPT internal-HDD path that made this fork distinctive is already part of RiptOPL's [internal HDD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD) support. Its later 64-bit BDM LBA / VMC-range safety work is also present in RiptOPL's current `bdmsupport.c`. |
| [X2P (Xbox-to-PlayStation)](https://github.com/koraxial/Xbox-2-PlayStation-Emulator-AlFa) | X2P intentionally removes OPL features and presents a themed, USB-focused subset; it is not an Xbox emulator. Its sound/theme stack (SFX, startup audio and streamed OGG BGM) is already present and more extensively integrated in RiptOPL, so the audit found no net-added capability. |

<a name="notes"></a>

## Notes

- **OPHTML parity checked on 2026-09-27:** [OPHTML / ps2ui](https://github.com/coffeedevsolutions/OPHTML) by [coffeedevsolutions](https://github.com/coffeedevsolutions) (Blake Coffee), audited against [`main@60810bd`](https://github.com/coffeedevsolutions/OPHTML/commit/60810bd2ec0e2656d7425603e760ac010883f53a) (version 0.10.0, `.uib` format v7). While publicly titled as a web-technology UI toolkit, forensic inspection revealed an embedded OPL-compatible game launcher (`ophtml.elf`) and environment. Overlapping launcher features (Neutrino no-reset launch in `src/elfldr_noreset.c`, ISO9660 SYSTEM.CNF extraction in `src/retrogem.c`, texture streaming in `src/texcache.c`, and list windowing) were excluded as existing RiptOPL parity, leaving 11 genuine code-level gaps: declarative flexbox compilation to zero-allocation C99 GS runtime, pre-resolved pairwise HarfBuzz kerning on the EE, instant 1-byte palette theme switching, runtime 2D coordinate offsets, focus subtree visibility masking with automatic D-pad bypass, automated CRT overscan \& multi-layer alpha contrast linter, browser-based theme simulation, static VRAM budgeting, Play! emulator CI testing, EE bus-alignment fuzzer hardening, and compiler safety ceilings.
- **LUNA parity checked on 2026-09-22:** [LUNA](https://github.com/dnunezx/LUNA) by [darkladark](https://github.com/dnunezx), audited against [`main@23112ec`](https://github.com/dnunezx/LUNA/commit/23112ecce73823b13d11d57fda0abd5968808d7c) and RiptOPL [`rebuild/main@abf14079`](https://github.com/NathanNeurotic/Open-PS2-Loader/commit/abf14079e66ae5a5f3f943011dbe3356e2e1152b). Eight source-backed gaps survived overlap checking. LU8 tracks LUNA's Neutrino in-game return because the implementation is present and RiptOPL's Neutrino core lacks IGR; it remains marked WIP because LUNA's current README has not promoted the feature to stable status.
- **Previously awaiting variants fully audited on 2026-09-22:** E2OPL's historical SourceForge source; OPL Daily Build [`aa531a85`](https://github.com/Jay-Jay-OPL/OPL-Daily-Builds/commit/aa531a858c583104bfd577c4715339c8ce68d534); Modular PADEMU [`66b93542`](https://github.com/belek666/Open-PS2-Loader/commit/66b935422bc83619fc30187418cbf189c375002a); Grimdoomer's large-capacity branch [`d1f51be4`](https://github.com/grimdoomer/Open-PS2-Loader/commit/d1f51be4452074c2352931e0b9c474da9242e481) plus its later BDM LBA fix branch; historical uOPL [`0daf81fe`](https://github.com/slimpuggamer/uOPL/commit/0daf81fe035f5d29e5ca653cd8e4fe588fe9ea64); X2P [`160c3e18`](https://github.com/koraxial/Xbox-2-PlayStation-Emulator-AlFa/commit/160c3e18c508432323946fca9bb5cb989705f28e); exaconn master [`73a4921d`](https://github.com/exaconn/Open-PS2-Loader/commit/73a4921dee722837c18150d0c0f1a7f3675e8349) and negCon branch [`f9717f76`](https://github.com/exaconn/Open-PS2-Loader/commit/f9717f7676a6d7db588a1c042c3eaff36ec414b0); and Stable OPL [`770d5323`](https://github.com/mystyq/Stable-Open-PS2-Loader/commit/770d5323928ff20990d07d70a5ce266a95e0f6c4). Six new gaps survived code comparison; three projects moved to the no-gap table.
- **Project Titan Magenta Edition parity checked on 2026-09-22:** audited against upstream [`main@2a69c259`](https://github.com/sobecapaklebs-dev/project-titan-magenta-edition/commit/2a69c259c80e351da118cb416de1e6f0129e2816) / `VERSION` 0.3.93-rc17 and RiptOPL [`rebuild/main@abf14079`](https://github.com/NathanNeurotic/Open-PS2-Loader/commit/abf14079e66ae5a5f3f943011dbe3356e2e1152b). Titan's controller, Smart IGR and Store/Download documentation explicitly retains physical-target validation caveats; those rows describe source capability, not a hardware-compatibility guarantee.
- **NHDDL parity checked on 2026-09-20:** RiptOPL already has the visual Game ID signal used by PixelFX/RetroGEM hardware, MMCE GameID switching for SD2PSX/MemCard PRO2 on cross-device launches, remembered last-played selection with optional autostart, persistent ISO metadata caching, and global/per-game Neutrino arguments. Those are therefore not N-series gaps.
- **Already in RiptOPL, so not listed:** the fix from wOPL PR #435 (remember the last played game when it is
  the first list entry), [PS2RD cheat images (`.img`)](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Cheats#ps2rd-image), cover art from
  `ART/art.tar` ([Interface settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Settings#display-settings)), per-game configs from
  `CFG/cfg.tar`, cheats from [`CHT/cht.tar`](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Cheats#cht-files), persistent TAR
  index sidecars for all three archive kinds, the `<name>_show_run` theme key,
  RetroAchievements for [physical discs](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/RetroAchievements#physical-discs), per-game OSD language,
  virtual memory card creation, and the older USB driver that upstream PR #1752 proposes pinning.
- **Shipped since the survey** ([PR #658](https://github.com/NathanNeurotic/Open-PS2-Loader/pull/658)):
  Ratchet \& Clank 3 over SMB (was U5, from upstream PR #1761), Pro Evolution Soccer 2 defaulting to Accurate Reads
  (was U7, see [Compatibility Modes](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings#compatibility-modes)), and Galician and Serbian
  UI languages (was U8, see [Languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages#naming)). IDs are not reused.
- **wOPL's config format:** wOPL moved to libconfig. RiptOPL reads and writes both formats, so files the two
  loaders share, such as an app's `title.cfg`, keep working in both.
- **Device names:** RiptOPL accepts `usb0:` and `ata0:` style names for its boot path and
  ties each launch to its device by driver name, but reads files through `massN:`. wOPL uses the typed
  names throughout. That is a different approach rather than a missing feature, so it is not counted.
- **TAR archive status:** the older survey note about `CFG/cfg.tar` is obsolete. RiptOPL
  `rebuild/main` now has one indexed/persistently cached TAR engine for `ART/art.tar`,
  `CFG/cfg.tar` and `CHT/cht.tar`. Consequently, sOPL's TAR work is not a current gap, and an
  archive claim is counted only when its implementation can be located in the audited source.

---

Source: [fork-gaps.html @ a76001535458](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/a7600153545897062c645e4d559e8d1f4dbe8ea5/fork-gaps.html).
[Read on the documentation website](https://nathanneurotic.github.io/Open-PS2-Loader/fork-gaps.html).
