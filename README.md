# quarto-typst-nametag <picture><source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png"><img src="assets/logo.png" alt="NBIS and SciLifeLab" height="28" align="right"></picture>

[![deploy](https://github.com/royfrancis/quarto-typst-nametag/actions/workflows/main.yml/badge.svg)](https://github.com/royfrancis/quarto-typst-nametag/actions/workflows/main.yml)

A quarto extension that uses typst to create nametags. See the [documentation](https://royfrancis.github.io/quarto-typst-nametag/) for all details and examples.

<img src="preview.webp" width="400px">

## Installation

:warning: Requires quarto 1.7 or later.

```
# to install extension and sample template
quarto use template royfrancis/quarto-typst-nametag

# to install only the extension
# quarto add royfrancis/quarto-typst-nametag
```

## Render

```
quarto render template.qmd
```

`quarto use template` names the sample after the new folder, so use that name instead of `template.qmd`.

## Settings

The content is set in the metadata of the sample. All settings are optional.

| Setting | Content | Default |
|---|---|---|
| `info` | List of nametags, each with `line1` to `line5` and an `icon`. `text-color`, `bg-image`, `logo-left` and `logo-right` can also be set for a single nametag | |
| `logo-left`, `logo-right` | Path to the logos | |
| `logo-left-height`, `logo-right-height` | Height of the logos, at most half the nametag | `5.5mm` |
| `bg-image` | Path to the background image of the nametags | |
| `title` | Title of the PDF document. It is not shown on the nametags | |
| `lang` | Language code of the text, for example `sv` or `en-GB` | `en` |
| `font` | Name of a font from [Google Fonts](https://fonts.google.com) or an installed font, or a list of fonts | `"Lato"` |
| `font-size` | Base font size. Line 1 is 1.2x and lines 3, 4 and 5 are 0.9x | `16pt` |
| `leading` | Space between lines | `0.5em` |
| `paper-width`, `paper-height` | Size of the paper | `210mm`, `297mm` (A4) |
| `nametag-width`, `nametag-height` | Size of a nametag | `90mm`, `55mm` |
| `trim-color` | Color of the dashed trim lines. Use `none` to hide them | `"#aeb6bf"` |
| `text-color` | Color of all text | `"#2e4053"` |
| `text-pos-x`, `text-pos-y` | Moves the text right and down, or left and up if negative | `0mm` |
| `inset` | Distance between the content and the edges of the nametag | `0.3em` |
| `icon-size` | Height of the icon | `4.5mm` |
| `fold` | Adds a back side to each nametag, for folding: `mirrored` for the same content upside down, or `blank` | `none` |

- Sizes must include a unit, for example `5mm`, `16pt` or `0.5em`.
- Colors must be quoted, for example `"#2e4053"`.
- Text below the metadata is ignored.
- Add `brand: false` if the project has a brand file (`_brand.yml`), to turn off all of its styles.
- Fonts are read from the `fonts` folder next to the document and from the fonts installed on the system. Other fonts are downloaded from Google Fonts. If Lato is not found, an installed font is used.

---

2027 • Roy Francis
