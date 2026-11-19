# Photoshop Add Solid Color Border

**Add Border** is a Photoshop script that adds a solid black or white border around a photo. The border is sized for the print size you intend to use, not for the file's resolution setting, so a 0.5 inch border is 0.5 inches when the photo is printed at the size you entered.

To get started, see [[Installation]].

## What it does

1. **Asks for your settings in one dialog**
   - Units: inches or centimeters
   - Final photo size: width × height (the border is added *outside* this size)
   - Border width
   - Border color: black or white
2. **Reads the photo** – its current width and height in pixels, and its resolution setting.
3. **Works out the conversion rate** – the number of pixels per inch (or centimeter) for the width and for the height, by dividing the photo's pixels by the size you entered.
4. **Checks that the proportions match** – if the width and height rates differ by more than 0.2%, the photo's shape doesn't match the size you entered. The script stops and asks whether to:
   - use the **width** as the determining size,
   - use the **height** as the determining size, or
   - **quit** without changing anything.

   The message shows how far off the other side will be in each case.
5. **Converts the border to pixels** using the chosen rate.
6. **Expands the canvas** by the border width on all four sides.
7. **Adds a new layer named "Border"** at the top of the layer stack and fills only the new outer ring with the chosen color. The area over the original photo stays transparent.
8. **Shows a summary** – the rate used, the border in pixels, the new canvas size, and the photo's actual printed width and height compared with what you asked for.

## Example

A photo that is 4000 × 5000 pixels, with a final size of 8 × 10 inches and a 0.5 inch white border:

- Width rate: 4000 ÷ 8 = 500 px/in. Height rate: 5000 ÷ 10 = 500 px/in. They match.
- Border: 0.5 in × 500 px/in = 250 px.
- New canvas: 4500 × 5500 px, which prints at 9 × 11 inches (8 × 10 photo plus the border).

## What it changes, and what it doesn't

The script only:

- expands the canvas to make room for the border, and
- adds the "Border" layer.

It does **not** resample, crop or edit the photo, change the document's resolution setting, or touch any other layer. If width or height is used as the determining size, the border stays a fixed width and the other side of the photo simply comes out slightly larger or smaller than requested. The summary reports by how much.

All changes are recorded as a single history step named **Add Border**, so one **Edit › Undo** removes them.

Because the resolution setting is left as it was, print the result at the overall size shown in the summary (photo plus border), or use your print dialog's scale-to-fit, to get the border at its intended size.

## Requirements

- Adobe Photoshop for Windows or macOS with script support (**File › Scripts**).
- An open document in RGB, CMYK, Grayscale or Lab mode. Bitmap, Indexed Color, Duotone and Multichannel documents aren't supported.

## Adjusting the tolerance

The 0.2% limit for width and height to count as matching is set near the top of `Add Border.jsx`:

```javascript
var MAX_RELATIVE_ERROR = 0.002; // 0.2%
```

Increase it if the script asks about mismatches too often, or decrease it to be stricter.
