# PhotoKano PSP: English Fan Translation

An unofficial, AI-assisted English fan translation of the original **PhotoKano** for PlayStation Portable.

**[Download the latest release](https://github.com/daneekaexe/photokano-psp-fan-translation/releases)** · Xdelta patch only. No game files included.

## Project status

**Version 1.0 Pre-release** marks the completion of the translation and proofreading phase. The final text audit covered all 99,998 mapped dialogue and choice entries, 342 dynamic text commands and 84 hints, with no untranslated Japanese found in these text layers. Further gameplay testing is ongoing.

## Translation notes

The translation follows an old-school anime fansub style. Dialogue stays close to the Japanese, preserving character-specific phrasing, nicknames such as *Nii-yan*, honorifics and recurring expressions where they carry meaning. Menus and help text prioritize readability.

The original Japanese voice acting, music and movies remain unchanged.

## Technical changes

- English text throughout the scenario scripts, executable, in-game help and graphical interface.
- Translated Free Photo Session, Event Replay, music gallery and save data interfaces.
- Dialogue boxes support up to four lines instead of three, using 75% of the original font scale and tighter spacing. Text is fitted within the existing memory and archive limits.
- Name entry defaults to the ABC/123 keyboard, with the original input options still available.
- On the PSP home screen, the game is listed as **フォトカノ - PhotoKano**.

## Installation

| | Requirement |
|---|---|
| Source | Clean Japanese PSP ISO, **ULJS-00378, v1.03** |
| Patch | `PhotoKano-PSP-1.0-PreRelease.xdelta` |
| Reference SHA-1 | [`af4a5624ef467328866b8998bdc968c50ac2e574`](https://titlescreen.org/release/rw21df03/photokano) |

Download the xdelta file from [Releases](../../releases). In your xdelta patcher, select the clean ISO as the **source** and save the result as a **new ISO**. Alternatively, use `xdelta3`:

```sh
xdelta3 -d -s "PhotoKano (Japan).iso" "PhotoKano-PSP-1.0-PreRelease.xdelta" "PhotoKano-English.iso"
```

Open the patched ISO in **PPSSPP** or on a **PSP** set up to run your own dumps.

## Testing and known issues

The 1.0 pre-release patch has been applied to a clean ISO and verified to reproduce the final release candidate byte for byte. The project has been playtested in PPSSPP and on PSP hardware, although not every route has been tested to completion.

- The backlog highlight may not cover all four lines of a longer entry. This does not affect the dialogue itself.

To report an issue, [open a GitHub issue](../../issues) with the scene, route (if known), your platform and a screenshot if possible.

## Credits

The graphical UI work builds on the [PhotoKano PSP Chinese translation](https://git.mitgai.net/julescules/photokano-psp-chs/blob/master/README.md) by julescules and contributors. Thanks to [miraspectum](https://github.com/miraspectum/PhotoKano-Kiss) for the earlier Vita translation and to the [PPSSPP](https://github.com/hrydgard/ppsspp) and libkirk contributors.
