# Japanese \& Unicode Game Titles

RiptOPL supports displaying Japanese and other Unicode game names encoded in UTF-8 without switching from English menus. Install an optional CJK fallback font in your settings folder, then restart.

**Supported in RiptOPL builds with CJK fallback**

The interface or theme font stays in place. RiptOPL only uses a separate Unicode font for missing characters. This feature was introduced in [PR #917](https://github.com/NathanNeurotic/Open-PS2-Loader/pull/917). No custom font is shipped in the ELF and there is no settings toggle.

<a name="activate"></a>

## How to activate it

1. Use a RiptOPL build containing [Unicode fallback support](https://github.com/NathanNeurotic/Open-PS2-Loader/pull/917); an older ELF will not load the optional font.
2. Obtain a properly licensed Japanese/CJK-capable **TTF or OTF** font. Prefer a compact font subset to avoid exhausting PS2 RAM.
3. Name it `font_CJK.ttf` (recommended), `font_CJK.otf`, `font_Japanese.ttf`, or `font_Japanese.otf`. The names are tried in this order.
4. Place it **directly beside your active `settings_riptopl.cfg`**, *not just in `LNG/`*. If you cannot find the settings file, save RiptOPL settings first.
5. Fully exit and restart RiptOPL. Loading is automatic at startup; no language or font toggle is required.
6. Ensure game filenames actually contain valid **UTF-8** text. Unicode fallback does not convert legacy Shift-JIS encoding.

<a name="example"></a>

### Example files

```
mc0:/APPS/APP_RIPTOPL/
  RIPTOPL.ELF
  settings_riptopl.cfg
  font_CJK.ttf
```

The folder above is an example only. Your active settings home may be elsewhere, including the other memory card, USB, or HDD. Always use the directory where `settings_riptopl.cfg` is saved for that installation.

<a name="language-font"></a>

## Two different Japanese font paths

| Font | Purpose |
| --- | --- |
| `<settings home>/font_CJK.ttf` | Unicode glyph fallback in game names with English or other menus (also works with custom themes). |
| `LNG/font_Japanese.ttf` beside `LNG/lang_Japanese.lng` | Japanese *interface language* font, used when Japanese is selected in Settings → Interface → Language. |

If you have a suitable Japanese font in the [language pack](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages), you can copy it into the settings directory under the name `font_CJK.ttf` if the font's license permits. Leave the original language font in `LNG/`.

<a name="capabilities"></a>

## What is supported, and what is not

- Mixed Latin and Japanese characters in game titles, and missing glyphs that your own theme font does not provide.
- The game's startup ID, filename, Favorites identity, VMC, artwork mapping, storage-driver path and launch behavior remain unchanged.
- Automatic translation and Shift-JIS filename conversion are **not** included.
- Per-game `CFG/<game-id>.cfg` `Title` metadata is available to themed info screens, but **does not yet override the game-list row**. The display-only override is tracked in [issue #918](https://github.com/NathanNeurotic/Open-PS2-Loader/issues/918); do not overwrite `#Name` to force a translation.

<a name="artifact"></a>

## Compatible build / test artifact

Download [**OPL-OFFICIALROLLING** from the PR #917 Actions run](https://github.com/NathanNeurotic/Open-PS2-Loader/actions/runs/38251591567/artifacts/11747219931) (GitHub sign-in may be required). This is a compiled ELF ZIP with a build manifest, **not a CJK-font bundle**. Artifacts expire. You can also check [Releases](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Releases) for builds containing the merged implementation. Hardware verification remains separate from successful CI. Back up your known-good ELF, settings and saves before updating.

<a name="troubleshoot"></a>

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Japanese text displays as blank boxes | Verify font glyph coverage, the exact filename, its location beside the active settings file, and a complete restart. |
| Japanese menus work but English menus still show boxes in games | The font in `LNG/` belongs to the Japanese translation. A second font copy belongs in the settings home. |
| Characters are garbled | The filename may be Shift-JIS or another encoding; font fallback requires valid UTF-8 input. |
| Only some Kanji display | Check the font's supported character set and the finite glyph texture atlas. |
| Game-list name ignores a per-game CFG Title field | Tracked in [issue #918](https://github.com/NathanNeurotic/Open-PS2-Loader/issues/918); not the same feature. |

**PS2 memory / performance**

The PS2 has 32 MiB of EE RAM. Full Japanese/CJK fonts can consume many megabytes. Use smaller appropriately licensed subsets where possible. The font renderer has four 256×256 glyph atlas pages per font; very large collections of distinct visible glyphs can exceed that budget. The font is loaded only once at startup, not during list scrolling.

Source reference: [full documentation](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Unicode-Titles-Reference) · [wiki-ready page](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/0e0e9c37381cef6383f504530f6918c8e2674e4e/docs/wiki/Unicode-Game-Titles.md) · [interface languages](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Languages).

**Detailed reference:** [Unicode game titles reference](https://github.com/NathanNeurotic/Open-PS2-Loader/wiki/Unicode-Titles-Reference).

---

Source: [unicode-titles.html @ 9427006bf8cd](https://github.com/NathanNeurotic/Open-PS2-Loader/blob/9427006bf8cd3aa16d9a0354f168c225aaba43ca/unicode-titles.html).
[Read on the documentation website](https://nathanneurotic.github.io/Open-PS2-Loader/unicode-titles.html).
