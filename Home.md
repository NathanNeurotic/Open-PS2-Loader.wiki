> [!WARNING]
> ## RetroAchievements and IGR Menu are Experimental, Regular Build Kit Recommended for Best Reliability and Compatibility.
>
> Regular Build Kit: `RIPTOPL-<version>.zip` from the [rolling release](https://github.com/NathanNeurotic/Open-PS2-Loader/releases/tag/rolling).

> [!IMPORTANT]
> **This is the legacy version of RiptOPL.** We have moved over to ps2build's **C++ Edition** at
> **[NathanNeurotic/RiptOPL](https://github.com/NathanNeurotic/RiptOPL)**, where new development now happens.

![RiptOPL](https://nathanneurotic.github.io/Open-PS2-Loader/assets/riptopl.png)

# RiptOPL Wiki

Setup guides and complete references for RiptOPL, the Open PS2 Loader fork.
Start with your storage device, choose the right game core, and keep the detailed
settings and troubleshooting guides close by.

**New installation:** [Getting started](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Getting-Started) → [Installation and first boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Installation) → [Controls](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Controls).

**Already running:** [Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Settings) · [Per-game settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) · [Troubleshooting](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Troubleshooting) · [Releases](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Releases).

The [documentation website](https://nathanneurotic.github.io/Open-PS2-Loader/), [repository documentation](https://github.com/NathanNeurotic/Open-PS2-Loader/tree/rebuild/main/docs),
and this wiki offer complementary ways to read the project guides. The wiki includes
the website's task guides and unique repository references. Overlapping source references are linked
as section indexes, so each subject has one main wiki reading page. Language support
and translation maintenance are covered under [Languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages).

## Choose a starting point

| I want to… | Start here |
| --- | --- |
| Run my first PS2 game | [Getting started](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Getting-Started) |
| Use ISO, ZSO, CHD or CSO game images | [Game image formats](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Game-Formats) · [ZSO](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/ZSO) |
| Use USB, MX4SIO or iLink storage | [USB, MX4SIO and iLink](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/USB-MX4SIO-and-iLink) |
| Use an SD2PSX or compatible MMCE device | [MMCE](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MMCE) |
| Test a supplied preview or diagnose a failed save card | [Test builds](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Test-Builds) · [VMC recovery](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/VMC-Recovery) |
| Diagnose by package, core and transport | [Launch diagnostics](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Launch-Diagnostics) |
| Compare and share improvements across projects | [Fork collaboration](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fork-Collaboration) |
| Use experimental special hardware | [DESR DVR](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PSX-DVR) · [PC CARD CF](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PC-CARD-CompactFlash) |
| Use an internal HDD | [APA and exFAT HDD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD) · [Disk safety and code 402](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/APA-Safety) |
| Share games from a PC or NAS | [SMB](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SMB) · [UDPFS / UDPBD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot) · [HTTP](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP) |
| Choose between OPL and Neutrino | [Neutrino](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino) · [Per-game settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings) |
| Play PS1 games | [POPStarter and Ember](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games) · [Full PS1 reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Reference) |
| Adjust startup and menu behavior | [Autolaunch](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Autolaunch) · [Settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Settings) · [Interface behaviors](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Interface-Behaviors) |
| Customize the interface | [Coverflow](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Coverflow) · [Themes](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Themes) · [Theme authoring reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Theme-Engine-Reference) |
| Build or contribute | [Repository guide](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Repository-Guide) · [Language maintenance](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Language-Maintenance) · [Credits](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Credits) |

## Compatibility and validation

Support depends on the **device, game core, and build**. Read the status and limitations
on each feature page before treating a setting as available for every launch path.
The HTTP and RetroAchievements guides explicitly distinguish implementation and host
tests from PS2 hardware validation. This wiki preserves those qualifications; publishing
a guide does not establish hardware compatibility.

## Browse all guides

### Start here

- [Getting started](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Getting-Started)
- [Installation and first boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Installation)
- [Releases and packages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Releases)
- [Launch diagnostics](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Launch-Diagnostics-Guide)

### Storage and networking

- [USB, MX4SIO and iLink](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/USB-MX4SIO-and-iLink)
- [MMCE](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MMCE)
- [Internal HDD: APA and exFAT](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD)
- [PSX DESR DVR (experimental)](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PSX-DVR)
- [PC CARD CompactFlash (experimental)](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PC-CARD-CompactFlash)
- [SMB shares](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SMB)
- [Network boot: UDPFS and UDPBD](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot)
- [HTTP](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP)
- [NBD server](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/NBD-Server)

### Games and features

- [Game image formats: ISO, ZSO, CHD and CSO](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Game-Formats)
- [Neutrino core](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino)
- [PS1: POPStarter and Ember](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Games)
- [Per-game settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Per-Game-Settings)
- [Virtual memory cards](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Virtual-Memory-Cards)
- [File Manager](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/File-Manager)
- [GSM video modes](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/GSM)
- [In-game reset](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/In-Game-Reset)
- [Cheats](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Cheats)
- [PADEMU](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PADEMU)
- [RetroAchievements](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/RetroAchievements)
- [Apps](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Apps)

### Interface and customization

- [Settings reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Settings)
- [Controls](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Controls)
- [Coverflow](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Coverflow)
- [Favorites](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Favorites)
- [Game library: All Games, Recent, Hide and Delete](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Game-Library)
- [Theme engine](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Themes)
- [Languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages)
- [Japanese / Unicode game titles](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Unicode-Game-Titles)

### Help and reference

- [Troubleshooting](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Troubleshooting)
- [ZSO format](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/ZSO)
- [Backward-compatible PS3](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS3-Compatibility)
- [Credits and sources](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Credits)
- [Features in other forks](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fork-Feature-Gaps)
- [Notes for ps2sdk](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS2SDK-Notes)
- [Project overview](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Project-Overview)

### Detailed repository references

- [Documentation index](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Documentation-Index)
- [Test builds and diagnostics](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Test-Builds)
- [Launch diagnostics by package, core and transport](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Launch-Diagnostics)
- [Learning across PS2 loader projects](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fork-Collaboration)
- [VMC creation and recovery](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/VMC-Recovery)
- [PC CARD CF implementation reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PC-CARD-CF-Reference)
- [DESR DVR implementation reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/DESR-DVR-Reference)
- [Per-game console i.LINK ID](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Console-iLINK-ID)
- [Per-game parental lock](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Parental-Lock)
- [SIO2MAN hook compatibility](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SIO2MAN-Compatibility)
- [Fresh-start defaults and saved settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fresh-Start-Defaults)
- [APA hard disk safety and code 402](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/APA-Safety)
- [Autolaunch and global settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Autolaunch)
- [Folders, parental lock and audio](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Interface-Behaviors)
- [Language maintenance](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Language-Maintenance)
- [HTTP server conformance tools](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP-Conformance)
- [APA recovery tool](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/APA-Recovery-Tool)

For documentation corrections and rebuilding this wiki, see [Wiki maintenance](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Wiki-Maintenance).
