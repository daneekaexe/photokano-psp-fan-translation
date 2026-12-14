# PhotoKano PSP: Fansub Edition

An unofficial, AI-assisted English patch for the original PSP game, in an old-school anime fansub style.

**[Download Public Beta 1](https://github.com/daneekaexe/photokano-psp-fansub-edition/releases/tag/v0.1.0-beta.1)** · Xdelta patch only. No game files included.

## What’s translated

Story dialogue and choices, menus, graphical UI, and hints. The original Japanese voices are unchanged.


## Translation style

The dialogue takes its cues from old-school anime fansubs. Kanon still calls her brother Nii-yan, and characters keep honorifics like -sensei. The English stays close to the Japanese, including the pauses and odd turns of phrase that give each character their voice.
The dialogue box uses a smaller font and tighter spacing to fit up to four lines instead of the original three, so longer exchanges have room without having to cut the wording just to fit.


## How to patch

Use a clean Japanese PSP ISO: **ULJS-00378, v1.03**.  
[Reference SHA‑1](https://titlescreen.org/release/rw21df03/photokano): `af4a5624ef467328866b8998bdc968c50ac2e574`

In your xdelta patcher, select the clean ISO as the **source** and save the result as a new ISO. Or use `xdelta3`:

```sh
xdelta3 -d -s "PhotoKano (Japan).iso" "PhotoKano-PSP-Fansub-Edition-Beta1.xdelta" "PhotoKano-English.iso"
```

Open the new ISO in PPSSPP or on a PSP set up to run your own dumps.

## Beta notes

Not all routes have been playtested. The highlight on four-line backlog entries may not cover the full entry, but the text is still selectable. If you hit a problem, [open an issue](https://github.com/daneekaexe/photokano-psp-fansub-edition/issues) with the scene, platform, and a screenshot if possible.

**Credits:** [miraspectum](https://github.com/miraspectum/PhotoKano-Kiss), [julescules](https://git.mitgai.net/julescules/photokano-psp-chs/blob/master/README.md), and the [PPSSPP](https://github.com/hrydgard/ppsspp)/libkirk contributors.
