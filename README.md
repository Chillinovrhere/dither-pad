# Dither Pad

A small browser tool that turns any photo into dithered pixel art in colours you choose.

**[Try it live at ditherpad.vercel.app](https://ditherpad.vercel.app)**

![A marble head before and after dithering in Dither Pad](docs/hero.png)

<sub>Marble head of a Ptolemaic queen, about 270 to 250 BC (The Met). Atkinson, pixel size 5, default ink and paper.</sub>

![The Dither Pad editor](docs/screenshot.png)

## Colour, your way

Every version below came out of Dither Pad's own colour tools. Same photo, same settings, only the colours change.

![Six colour versions of the same marble head](docs/palettes.png)

| | Palette | How it was made |
|---|---|---|
| Top left | Ink and paper | The default |
| Top middle | Riso blue | Typed two hex codes |
| Top right | Oxblood | Typed two hex codes |
| Bottom left | Warm stone | Three of the colours Dither Pad pulled from the photo |
| Bottom middle | Navy, magenta, blush | Clicked the strip to add a middle colour, then dragged it on the pad |
| Bottom right | Indigo and cyan | One press of "Surprise me" |

<img src="docs/colour-panel.png" alt="The Colours panel: colour pad, colours from your photo, the shadows to highlights strip, Swap and Surprise me" width="300" align="right">

**The Colours panel**

- **Colour pad.** Drag a dot to move a colour. It works in OKLCH, so steps between colours look even.
- **Colours from your photo.** Eight colours picked out of your image. Tap one to use it.
- **The strip.** Shows where each colour lands, shadows to highlights. Click to add a colour (up to five), slide a handle to give it more or less of the picture.
- **Strength, hex, Swap, Surprise me.** Fine control when you want it, a random good palette when you don't.

<br clear="right">

## Before and after

![The Great Wave before and after](docs/examples/great-wave-pair.png)

<sub>The Great Wave off Kanagawa, Katsushika Hokusai (The Met). Atkinson, pixel size 4, riso blue.</sub>

![Earthrise before and after](docs/examples/earthrise-pair.png)

<sub>Earthrise, Apollo 8, 1968 (NASA). Atkinson, pixel size 3, ink and paper.</sub>

## What it does

- Eleven dithering styles: Floyd-Steinberg, Atkinson (the default), Jarvis-Judice-Ninke, Stucki and Sierra Lite for organic grain, Bayer 2×2, 4×4 and 8×8 and horizontal lines for pattern grids, plus random noise and a hard threshold.
- Pixel size from 1 to 12, so each dot can be a chunky block or a single pixel.
- Fine tune: threshold, brightness, contrast, grain spread and invert.
- Two to five colours, set with the tools above.
- Live preview with zoom (wheel, pinch, double click, buttons or keys) and pan.
- Save as PNG, JPG or SVG. SVG is real vector, one path per colour.
- Crop to Full, Square, 4:5, 9:16 or 16:9 by dragging a box over the picture.
- Export at the original size, 2x, 4x, or a width you type. Dots always stay perfect squares, so it picks the closest whole number.
- Optional see-through background for PNG and SVG (the lightest colour becomes empty).
- Copy the image to the clipboard, or share it from the browser's share sheet where the device supports that.
- On an iPhone, or inside an app's own browser like Instagram's, Save shows the finished picture to press and hold, so it lands in Photos.
- Big photos are handled in a background worker, with a lighter draft while you drag a slider.

<img src="docs/screenshot-mobile.png" alt="Dither Pad on a phone" width="260" align="right">

**Works on phones.** The photo pins to the top of the screen, so you can watch it change while you move the sliders below.

<br clear="right">

## How to use

1. Open an image, drop one on the page, or paste one from your clipboard.
2. Pick a style and a pixel size. Open "Fine tune" if you want to push it further.
3. Set your colours on the pad, or tap one of the colours taken from your photo.
4. Hit Save, choose a shape, size and file type, then save, copy or share.

![The save sheet](docs/screenshot-save.png)

Keyboard: with the picture focused, arrow keys pan, plus and minus zoom, and 0 fits it to the screen. The colour dots, strip handles and crop box also move with the arrow keys.

## Privacy

Your image never leaves your device. The page makes no network calls of its own (no `fetch`, no XHR), everything is drawn and encoded in the browser, and the Content-Security-Policy in `vercel.json` sets `connect-src 'none'`, so it can't phone home even by accident.

The one outside request is the Space Mono font, which the browser loads from Google Fonts. No image data is involved.

## Run it locally

It's one HTML file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

If you deploy to Vercel, `vercel.json` carries the security headers (CSP, `nosniff`, no referrer, camera, microphone and location switched off). Any static host works too, you'd just add your own headers.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no frameworks and no build step. Type is Space Mono from Google Fonts.

## Credits

Example images are public domain: the marble head of a Ptolemaic queen and The Great Wave from [The Met's Open Access](https://www.metmuseum.org/about-the-met/policies-and-documents/open-access) collection, and Earthrise from [NASA](https://images.nasa.gov/details/as08-14-2383). The originals are in `docs/` so you can try the same settings yourself.

## License

MIT, see [LICENSE](LICENSE).
