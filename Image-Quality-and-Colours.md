# Image quality and colours

> **In one sentence:** e-paper shows colours much *darker* than the numbers say, so the frame mixes its six inks using the **measured** colours of the panel - and photos keep their depth instead of looking washed out.

## What the panel can show

A 6-colour panel has exactly six inks: **black, white, red, yellow, blue, green**. Every other colour is made by **dithering**: tiny dots of two or three inks next to each other that your eye blends (like newspaper print). A 16-grey-level panel has sixteen greys instead.

## The problem: the numbers lie

On paper the inks are `(0,0,0)`, `(255,255,255)`, `(255,0,0)` ... On the real panel, measured with a camera under consistent light:

| Ink | "Theory" | Really shown | What it means |
|---|---|---|---|
| Black | 0, 0, 0 | 2, 2, 2 | fine |
| **White** | 255, 255, 255 | **179, 182, 171** | white is a **light grey** (about 30 % darker) |
| Red | 255, 0, 0 | 117, 10, 0 | about half as bright |
| Yellow | 255, 255, 0 | 201, 184, 0 | a little darker |
| Blue | 0, 0, 255 | 0, 47, 107 | much darker |
| Green | 0, 255, 0 | 33, 69, 40 | very dark |

A program that uses the *theoretical* numbers believes a light grey is "close to white", picks white - and the panel shows something much darker. The result: **washed-out, flat pictures**.

## What this firmware does differently

1. **Measured palette.** The dithering decides with the colours the panel *really* shows, so what it plans is what you see.
2. **Floyd-Steinberg dithering** with that palette: the error of every pixel is passed on to its neighbours, which gives natural transitions.
3. **S-curve tone mapping.** The panel's range from its "white" to its "black" is smaller than a screen's. A gentle S-curve fits the photo into that range, keeping the contrast.
4. **Automatic calibration.** In the *Palette* tab you can measure **your** panel (every panel is a little different): the frame shows each colour, you photograph it, the page reads the numbers and the new palette is used at once.

| Original | Stock algorithm (on a computer) | Stock algorithm (on the device) | This firmware (on the device) |
|---|---|---|---|
| <img src="images/palette-0-original.jpg" width="200"> | <img src="images/palette-1-stock-computer.png" width="200"> | <img src="images/palette-2-stock-device.png" width="200"> | <img src="images/palette-3-measured-device.png" width="200"> |
| the source photo | looks fine on a screen ... | ... but washed out on the panel | accurate colours on the panel |

There is also an **[interactive demo](https://t3stier.github.io/esp32-photoframe-rebuild/)**: drag a slider to compare the algorithms on your own picture.

## What you can adjust

*Settings → Processing* (and the preview in the upload dialog):

| Setting | What it does |
|---|---|
| **Preset** | *Balanced (default)*, *Dynamic*, *Vivid*, *Soft*, *Grayscale*, *Custom* |
| **Cover / Fit / Custom** | How the photo is cropped to the screen |
| **Exposure, Saturation, Contrast** | The usual sliders |
| **Tone mapping** | *Contrast* or another curve, with a live tone-curve graph |
| **Compress Dynamic Range** | Maps the photo's brightness to the panel's real white point |
| **Dithering algorithm / colour matching** | Floyd-Steinberg by default |

<details>
<summary><b>Where does the conversion happen?</b></summary>

- In the **web page** when you upload: the photo is converted in your browser with the same algorithm, so the preview matches the panel and the frame stores a ready file.
- On the **frame** for pictures that arrive in other ways (Telegram, a web address).
- On a **computer** with the command-line tool `process-cli` (batch convert, upload, or serve pictures to the frame over HTTP).

Ready-made files use the **EPDGZ** format (a compressed, panel-ready picture); PNG and JPG are accepted as well.

</details>

<details>
<summary><b>Overlays on photos (weather bar, headlines, low-battery badge)</b></summary>

With the `overlays` option the frame can draw a **weather and headline bar** on a photo and a **low-battery badge**. The overlay is drawn onto a throw-away copy right before the single panel refresh - the album file is never changed. It is not available in URL rotation mode (that mode streams pixels straight to the panel). See the project's overlay document for details.

</details>

<details>
<summary><b>Colours in calendar pages</b></summary>

Pages use the **six exact inks** wherever they can, because an in-between colour would be dithered into visual noise. The colour profile editor warns when you pick a colour that is not one of the six. See [Colour profiles and the editor](Colour-Profiles-and-Editor).

</details>

<details>
<summary><b>More</b></summary>

The project's deep-dive on measured palettes: `docs/MEASURED_PALETTE.md` in the repository (how the colours were measured, the dual palette, the S-curve in detail).

</details>

---

**Next:** [The Calendar view in depth](Calendar-and-Agenda-in-Depth) · [How it works](How-It-Works)
