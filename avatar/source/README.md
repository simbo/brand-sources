# Sources of the Avatar

The avatar of Simbo is made in a pipeline. Each numbered step is made from the
step before it, so the numbers give the order in which to make the files again.

The finished files are built in the workspace
[`packages/brand`](https://github.com/simbo/packages/tree/main/packages/brand)
of `simbo/packages`, from copies of the exports that the build needs; its
[build](https://github.com/simbo/packages/blob/main/packages/brand/avatar/source/README.md)
says which and how. The guide for using the avatar is
[`docs/avatar.md`](https://github.com/simbo/packages/blob/main/packages/brand/docs/avatar.md).

```mermaid
flowchart LR
  O[01_original] --> S[02_svg] --> R[03_svg-rendered] --> P[04_pixelmator]
  P --> E[05_png-exports] --> A[avatar files and icons]
```

## Steps

| Folder                                | Contents                                              | Made from                                                                                                                                        |
| ------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`01_original`](01_original/)         | The original drawing, as PNG and SVG                  | Made by Simon Lepel, based on photos of himself and the previous avatar                                                                          |
| [`02_svg`](02_svg/)                   | Vector masters, transparent and on C44 (`c44`)        | `01_original`, traced as close to the pixels as possible                                                                                         |
| [`03_svg-rendered`](03_svg-rendered/) | Renders from 32 to 8192px, transparent and `c44`      | `02_svg`                                                                                                                                         |
| [`04_pixelmator`](04_pixelmator/)     | One Pixelmator project per target size (32 to 4096px) | A render from `03_svg-rendered`: scaled, set in black and white, the black of the shirt extended so it fills the bottom of the frame, and masked |
| [`05_png-exports`](05_png-exports/)   | Square and round PNG exports per size                 | `04_pixelmator`, with the optional circle mask off or on                                                                                         |

The previous avatar is kept in [`avatar/archive/`](../archive/). Simon Lepel
made it from a photo of himself; its Photoshop source is lost.

## Why One Project per Size

Smaller renders draw some lines stronger and darker. Each size therefore uses
the render that holds up best at that size instead of scaling one master down.
The 512px version has the best balance of line strength and detail for the usual
avatar sizes and is the standard. Below about 64px, the drawing loses
legibility; the symbol is meant for those sizes.

## Exporting

The exports are made by hand in Pixelmator. Open a project in `04_pixelmator`
and export it square and round to `05_png-exports`, as PNG with full color depth
in sRGB and without metadata. A square export has its C44 ground as a separate
fill that reaches past the canvas. A round export keeps 1 to 2px of transparent
space around the circle, so its smoothed outline is not cut off. The round
export of 32px may fill its canvas; a margin of 1px would cost more of the
circle than the smoothed edge gains.

Then copy the exports that the build needs to the workspace and build the files
there. The avatar stays as it is; a new export needs the owner's consent.
