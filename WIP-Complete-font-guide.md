# Complete font guide
The task of putting text on screen is deceptively simple. The devil is often in the detail.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/banner.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/banner.png)

Before we get started: this guide talks about sharpness and provides screenshots and gifs to judge that. You should view these images ***unscaled, 1:1***, without the browser's image scaling, to properly judge the quality of text. Every image is clickable and opens up the image directly, so you can view it 1:1 in a new tab.

This guide will go through
* [The basics](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
  * [Configuring the font](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
  * [Managing different font styles](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
* [Subsetting and packing font files](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
  * [Subsetting with PyFt](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
  * [Including the files in the binary](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
  * [Compressing to save extra space](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)
* [Fixing font sharpness](https://github.com/Immediate-Mode-UI/Nuklear/wiki/_new#packing-fonts-using-pyfts-subset-command)

## The basics
By default Nuklear bakes any TrueType (.ttf) or OpenType (.otf) font file using [stb_truetype.h](https://github.com/nothings/stb/blob/master/stb_truetype.h) and draws its widgets using the resulting font atlas if [`NK_INCLUDE_FONT_BAKING`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L103) is defined. If no font file is provided and [`NK_INCLUDE_DEFAULT_FONT`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L104) is defined, then a [base85 encoded version](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L584) of [ProggyClean.ttf](https://github.com/bluescan/proggyfonts) is baked instead.
In it's default configuration, Nuklear provides *no other means* of handling fonts, although the avenue of interfacing to [another font handler is open](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L103). "`If you already have font handling or do not want to use this font handler you don't have to define it.`"

Here is what a font atlas looks like. (Just the ASCII characters, to avoid cluttering the article)

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/atlas.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/atlas.png)

Mouse cursors are always baked by default as well, always with a fixed size [as defined in Nuklear's source code](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L676). This is in case you enable the additional drawing of a mouse cursors and disable the operating system's mouse cursor, or are in an environment without mouse cursor support at all. The cursors are enabled via [`nk_style_load_all_cursors(ctx, atlas->cursors);`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_style.c#L762), code example shown in the next section. It can be considered a short coming, that cursors are baked in every atlas, even if another atlas already has them.


As a side note: _Theoretically_ nothing stops you from saving the atlas as an image file and including it in the binary to skip the baking process. _In reality_ this is impossible in Nuklear's default configuration, as the atlas coordinates and image baking are handled in the same function [`nk_font_bake`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L281). If such an optimization is desired, [`nk_font_bake`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L1153) would need to be split to output the coordinates and skip the baking process. A suitable file format for such a task is the [Artery Atlas Font format](https://github.com/Chlumsky/artery-font-format).

### Configuring the font
<details><summary>List of </summary>

</details>

## Subsetting, compressing, appending to the binary
Font files, especially the ones covering the Chinese, Japanese and Korean Characters (commonly referred to as [CJK](https://en.wikipedia.org/wiki/CJK_characters)), like [Google's Noto in it's CJK variants](https://github.com/googlefonts/noto-cjk), quickly become large in size. 20mB font files are rather common if you don't limit yourself to western languages. This clashes with Nuklear's goal of lean, statically compiled nature and the ability to target embedded platforms.
Here we have a couple of options to greatly reduce filesize of the font

stb_truetype.h [does not use hinting](https://github.com/nothings/stb/blob/c0c982601f40183e74d84a61237e968dca08380e/stb_truetype.h#L23). As such we can fully strip out all hinting information. Commonly 
### Packing fonts using [PyFT's](https://github.com/fonttools/fonttools) subset command

Download and install Python FontTools using pip. 

## Font sharpness
[does not use hinting](https://github.com/nothings/stb/blob/c0c982601f40183e74d84a61237e968dca08380e/stb_truetype.h#L23)