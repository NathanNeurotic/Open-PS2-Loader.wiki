# RiptOPL documentation

Current comparison: [Fork-gap status - November 1, 2026](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FORK-GAP-STATUS-2026-11-01.md) (311 records under seven statuses; every October 29 record re-read against current code). The [October 29 full refresh](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FORK-GAP-FULL-REFRESH-2026-10-29.md) (301 provenance records; 152 stable families) is its dated evidence base. Source/branch/release evidence and console acceptance are recorded separately.

Start with [installation and first boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Installation)
and [your first game](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Getting-Started).
The [website](https://nathanneurotic.github.io/Open-PS2-Loader/) provides searchable task guides;
the [wiki](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki) offers the same guides in GitHub.
Use the references below for implementation details, exact limits and contributor workflows.

- [October 29 ecosystem fork-gap reconciliation](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FORK-GAP-ECOSYSTEM-AUDIT-2026-10-29.md) — current refs/releases, merged and pending work, and every stable record.

## Installation and troubleshooting

| Task | Reference |
| --- | --- |
| Choose a release, SDK flavour or package | [Release reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Release-Reference) |
| Test a PR artifact or collect freeze diagnostics | [Test builds](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Test-Builds) |
| Understand defaults and saved settings | [Fresh-start defaults](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fresh-Start-Defaults) |
| Diagnose setup or a failed launch | [Setup questions](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/SETUP-QUESTIONS.md) · [Troubleshooting](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Troubleshooting) |
| Separate package, core, transport and launch-stage failures | [Launch diagnostics](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Launch-Diagnostics) |
| Recover a failed VMC creation | [VMC creation and recovery](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/VMC-Recovery) |
| Copy, move or delete files, back up saves as PSU | [File Manager](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FILE_MANAGER.md) |
| Diagnose an APA disk without formatting it | [APA safety](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/APA-Safety) · [Recovery tool](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/APA-Recovery-Tool) |

## Sources and game cores

| Topic | Reference |
| --- | --- |
| Game image formats | [ISO, ZSO, CHD, CSO and server decoding](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Game-Formats-Reference) |
| USB, MX4SIO and iLink | [Device setup](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/USB-MX4SIO-and-iLink) · [MX4SIO launch notes](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MX4SIO-Reference) |
| MMCE | [MMCE setup](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/MMCE) |
| Internal HDD | [APA/exFAT guide](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Internal-HDD) · [exFAT and APA-Jail](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/EXFAT-Reference) |
| SMB / UDPFS / UDPBD | [SMB](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SMB) · [Network boot](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Network-Boot) |
| HTTP | [HTTP profile and limits](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP-Reference) · [Host conformance tools](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/HTTP-Conformance) |
| Console i.LINK ID | [Optional per-game native-core identity](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Console-iLINK-ID) |
| Neutrino | [Installation, core selection, arguments, cheats and VMC](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Neutrino-Reference) |
| PS1 | [POPSTARTER and Ember](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PS1-Reference), including POPS UDPFS and device/core restrictions |
| RetroAchievements | [RA setup and runtime limits](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/RetroAchievements-Reference); requires its separate kit |
| One device only | [RiptOPLite single-device loaders](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/RIPTOPLITE.md) |
| Experimental hardware | [PC CARD CF](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PC-CARD-CF-Reference) · [PSX DESR DVR](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/DESR-DVR-Reference) |

## Settings and customization

- [Controls](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Controls-Reference), [in-game reset](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/IGR-Reference), [GSM video](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/GSM-Reference) and [PADEMU](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/PADEMU-Reference).
- [Interface, folders and audio](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Interface-Behaviors), [theme authoring](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Theme-Engine-Reference), [languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Language-Maintenance) and [Unicode game titles](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Unicode-Titles-Reference).
- [Game library](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Game-Library-Reference): All Games, Recent, Sort Games, Random Game, Hide Game, Delete and JPG art.
- [Per-game parental locks](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Parental-Lock) and [autolaunch/global settings](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Autolaunch).
- [SIO2MAN compatibility](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/SIO2MAN-Compatibility) for contributors investigating VMC/pad hooks.
- [Notes for ps2sdk](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/PS2SDK-NOTES.md): the ps2sdk defects behind every SDK module the fork builds or
  patches itself, and whether ps2sdk master still has them.

## Documentation maintenance and history

[Maintenance](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/MAINTAINING-DOCS.md) explains which source owns each surface, how to validate
changes, and how to regenerate search and wiki content. The [October audit](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/DOCUMENTATION-AUDIT-2026-10.md)
records the reviewed revisions, corrections, link evidence and remaining validation limits.

[Fork collaboration](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Fork-Collaboration) explains candidate triage and evidence boundaries;
the [October 25 audit](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/DOCUMENTATION-AUDIT-2026-10-25.md) records the last full refresh.
[Fork-gap status: 2026-11-01](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FORK-GAP-STATUS-2026-11-01.md) is the current summary: every tracked
fork record against current code, what merged in both editions since October 29, and the open hardware
checks; the [October 28 status](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/FORK-GAP-STATUS-2026-10-28.md) keeps the RIPPS2 audit and port plan as dated history.

Integration plans, dated audits, community-report handoffs and `docs/superpowers/` are engineering
history. Their old DONE/pending states, branches and package names describe that baseline;
they are not current installation instructions. Start with the current reference above.
Historical records remain available for provenance: [gap ledger](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/DOCUMENTATION-GAPS.md),
[community reports](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/COMMUNITY_REPORTS_HANDOFF_2026-10-02.md), [contributor roadmap](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/TECH_CONTRIBUTOR_ROADMAP_2026-10-03.md),
[VMC audit](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/VMC-AUDIT-2026-10-08.md), [Ember plan](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/EMBER-INTEGRATION-PLAN.md),
[HTTP plan](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/HTTP-INTEGRATION-PLAN.md), [RA plan](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/RETROACHIEVEMENTS-INTEGRATION-PLAN.md) and
[legacy changelog](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/OLD_DETAILED_CHANGELOG).

---

Source: [docs/README.md @ 201419803113](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/2014198031138acb699453eced8fcf5050018d98/docs/README.md).
