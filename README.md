# PhotoKano PSP: Fan Translation Project
An unofficial, AI-assisted English fan translation of the original **PhotoKano** for PlayStation Portable.

**[Download Public Beta 2](https://github.com/daneekaexe/photokano-psp-fan-translation/releases/tag/v0.1.0-beta.2)** · Xdelta patch only. No game files included.

## Translation notes

The translation follows an old-school anime fansub style. Dialogue stays close to the Japanese, keeping character-specific phrasing, nicknames such as *Nii-yan*, and honorifics where they carry meaning. Menus and help text prioritize readability. The original Japanese voice acting is unchanged.

## Technical changes

- English text in the scenario scripts, executable, and in-game help, with translated lettering in the graphical interface.
- Dialogue boxes support up to four lines instead of three, using 75% of the original font scale and tighter spacing. Text is fitted within the existing memory and archive limits.
- On the PSP home screen, the game is listed as **フォトカノ - PhotoKano**.

## Installation

| | Requirement |
|---|---|
| Source | Clean Japanese PSP ISO, **ULJS-00378, v1.03** |
| Patch | `PhotoKano-PSP-Fansub-Edition-Beta1.xdelta` |
| Reference SHA-1 | [`af4a5624ef467328866b8998bdc968c50ac2e574`](https://titlescreen.org/release/rw21df03/photokano) |

Download the xdelta file from [Releases](../../releases). In your xdelta patcher, select the clean ISO as the **source** and save the result as a **new ISO**. Alternatively, use `xdelta3`:

```sh
xdelta3 -d -s "PhotoKano (Japan).iso" "PhotoKano-PSP-Fansub-Edition-Beta1.xdelta" "PhotoKano-English.iso"
```

Open the patched ISO in **PPSSPP** or on a **PSP** set up to run your own dumps.

## Testing and known issues

The released xdelta was applied to a clean ISO. The result matched the intended Beta 1 build byte for byte. The translation has been playtested in PPSSPP and on PSP hardware, but not every route has been tested to completion.

- The backlog highlight may not cover all four lines of a longer entry.
- Some system messages may still appear in Japanese.

To report an issue, [open a GitHub issue](../../issues) with the scene, your platform, and a screenshot if possible.

## Credits

The graphical UI work builds on the [PhotoKano PSP Chinese translation](https://git.mitgai.net/julescules/photokano-psp-chs/blob/master/README.md) by julescules and contributors. Thanks to [miraspectum](https://github.com/miraspectum/PhotoKano-Kiss) for the earlier Vita translation and to the [PPSSPP](https://github.com/hrydgard/ppsspp) and libkirk contributors.
