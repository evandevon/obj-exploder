# obj-exploder

Turn a Tinkercad design into an animated exploded view in the browser. Nothing to install, and nothing is uploaded: the model is read on your own computer.

**Live site:** https://evandevon.github.io/obj-exploder/

## How to use it

1. In Tinkercad, select your design and choose **Export → .OBJ**. You get a zip.
2. Open the site and drop the zip onto the 3D stage (or use **Load another model…**). You can also drop the `.obj` and `.mtl` files together.
3. Press **Play animation**, or drag the **Spread** slider to scrub through it.
4. Turn up **Distance** to send the parts right out of the scene, and tick **Fade parts out** if they should vanish as they go.

Each Tinkercad shape becomes a separate part. Shapes you grouped in Tinkercad stay together as one part, so ungroup anything that should come apart before exporting.

Use OBJ rather than STL or GLB. Tinkercad's OBJ export keeps each shape as its own object with its colour; the STL and GLB exports merge everything into one mesh.

## Styles

| Style | What the parts do |
|---|---|
| Layers + outward | Lift by height layer and spread out from the centre |
| Radial from centre | Move straight out from the middle of the model |
| Stacked layers | Lift straight up, one height layer above the next |
| Slice along length | Spread along the model's longest side |
| Split sideways | Spread across the model's shorter side |
| Spiral out | Swirl outward around the centre while lifting |
| Tumble apart | Fly outward and spin |
| Fly off | Rise out of view; play it in reverse to show a build |

**Order** sets the timing: top layer first, one part at a time, or all at once.

## Background

Behind the model you can have the page colour, a solid colour, a transparent background, or your own image (cropped to fill the frame). The floor grid can be switched off.

## Saving a video

The **Save as video** panel renders the animation at a fixed 30 frames per second and downloads it.

- **Clip:** explode then reassemble, explode only, or assemble only.
- **Size:** 1280 × 720, 1920 × 1080, square, portrait, or the stage's own size.
- **Format:** WebM, MP4 (in browsers that can record it), or PNG frames in a zip.

For a transparent video, choose a Transparent background and PNG frames. Every frame keeps its transparency, and editors that take image sequences (Premiere, After Effects, DaVinci Resolve) import them as one clip. WebM keeps transparency in Chrome and Edge, but many editors ignore it. MP4 can't be transparent.

## Example

`examples/bridge-tinkercad-obj.zip` is a Tinkercad arch bridge (23 parts) you can drop on the page. The same bridge loads by default.

## How it works

A single `index.html` with [three.js](https://threejs.org/) r128 and [JSZip](https://stuk.github.io/jszip/) from cdnjs. It reads the OBJ's objects and MTL colours, groups parts into layers by the height of their base, and works out each part's direction from the model's centre.
