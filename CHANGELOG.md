---
title: Versions
---

## v0.0.7

- 2026-12-29
- Requires Quarto 1.7 or later
- The extension is renamed from `nametag` to `nbis-nametag`. Use `format: nbis-nametag-typst` instead of `nametag-typst`, and remove the old `_extensions/nametag` folder
- Nametags
    - `text-color`, `bg-image`, `logo-left` and `logo-right` can be set for a single nametag
    - `icon` can be used without `line5`
    - `fold` to add a mirrored or blank back side to each nametag
    - Text that does not fit the nametag is reduced in size, and content outside the nametag is cut off
    - Logos are limited to half the width and height of the nametag
    - `text-pos-x` and `text-pos-y` move the text by the given distance. Earlier versions moved it by half
- Text and fonts
    - `font` to set the font, or a list of fonts. Fonts that are not installed are downloaded from Google Fonts
    - Fonts are read from the `fonts` folder without setting `font-paths`. An installed font is used if Lato is not found
    - Math, citations, footnotes and HTML tags are printed as written
    - `lang` to set the language of the text
- Images and colors
    - Images can be written as a path, or as `path` with alternative text in `alt`
    - `none` removes an image or hides the trim lines
    - Trim lines of neighbouring nametags no longer overlap
- Messages
    - Errors for sizes without a supported unit, invalid colors, and nametags larger than the paper
    - Warnings for unknown keys, misspelled settings, ignored settings and characters that are not in the font
- Assets
    - Backgrounds are now in `assets/background`, with new images. `abstract.png` and `abstract-dark.png` are now `.jpg` files, and `bg.png` is now `flowers.jpg`
- Other
    - PDF title metadata
    - A brand file does not change the font, the logo, or the colors of the page, text, headings and links
    - Only the regular, semibold and bold weights of Lato are included
    - Added a documentation website. The sample is now `template.qmd` instead of `index.qmd`
