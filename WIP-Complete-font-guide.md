[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/banner.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/banner.png)
# Before we get started...
* To judge font sharpness screenshots and gifs are provided. You should view these ***unscaled, 1:1***, without the browser's image scaling, to properly asses the quality of text. Every image is clickable and opens up the image directly, so you can view it 1:1 in a new tab.
* All performance numbers and comparisons are best-case only: on a modern workstation with compiler optimizations turned to the max. Namely -Ofast and LTO, on an AMD Ryzen 7 2700X turboing to 4.3 GHz during the font baking process.
* Certain Nuklear back ends may use native, platform specific font rendering features. This guide ***does not apply*** in those cases. This includes the Windows GDI and GDI+ back ends, though they shouldn't be used due to some issues.
<details><summary>Details and build instructions around the Windows only GDI implantations</summary>

The [demo folder](https://github.com/Immediate-Mode-UI/Nuklear/tree/master/demo) has GDI and GDI+ back ends. The upside of using GDI, is that Windows takes care of the rendering and also side steps edge cases, like [OpenGL over RDP being a possible issue](https://stackoverflow.com/questions/51705471/current-state-and-solutions-for-opengl-over-windows-remote). Most importantly this includes font rendering being taken care of by Windows' native rendering and pulling in features like [ClearType](https://docs.microsoft.com/en-us/typography/cleartype/). 

Unfortunately these _**demo**_ back ends are in an unusable state as they are. The GDI+ (gdip) implementation suffers from very slow performance, not managing even 30fps if the window is a bit larger and dropping to single digit fps when large nk_images are used, even though task manager reports the GPU being properly utilized. The GDI implementation does not suffer from this, but in its current state does not apply anti-aliasing to the drawn elements. Even conceptionally using GDI is probably a bad idea. Besides being Windows only, you get all the downsides of a non-native app, whilst not actually being a native app. Just use the DirectX11 back end if you want a Windows only app. When using DirectX11, Windows even provides a built-in fallback to software rendering if anything goes wrong.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/gdi_comparison.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/gdi_comparison.png)

If you want to try it out for yourself, download [Visual CPP build-tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/). Click install, or Modify if already installed. Under "Individual components" install `MSVC v140 - VS 2015 C++ build tools (v14.00)`. Now double clicking `build.bat` will automatically build demo.exe.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/build-tools.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/build-tools.png)
</details>

The guide is written for all back ends that make use of Nuklear's font management, like DirectX, OpenGL, OpenGL ES etc.
# The basics
By default Nuklear bakes any TrueType (.ttf) or OpenType (.otf) font file using [stb_truetype.h](https://github.com/nothings/stb/blob/master/stb_truetype.h) and draws its widgets using the resulting font atlas if [`NK_INCLUDE_FONT_BAKING`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L103) is defined. This happens *every* time you launch your program, there exists no persistent  caching algorithm. If no font file is provided and [`NK_INCLUDE_DEFAULT_FONT`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L104) is defined, then a [base85 encoded version](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L584) of [ProggyClean.ttf](https://github.com/bluescan/proggyfonts) is baked instead.
In its default configuration, Nuklear provides *no other means* of handling fonts, although the avenue of interfacing to [another font handler is open](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L103). "`If you already have font handling or do not want to use this font handler you don't have to define it.`"

Here is what a font atlas looks like. (Just the ASCII characters, to avoid cluttering the article)

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/atlas.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/atlas.png)

Mouse cursors are always baked by default as well, always with a fixed size [as defined in Nuklear's source code](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L676). This is in case you enable the additional drawing of a mouse cursors and disable the operating system's mouse cursor, or are in an environment without mouse cursor support at all. It can be considered a short coming, that cursors are baked in every atlas, even if another atlas already has them. Though a 180x27 pixel rectangle isn't a lot.

Before we jump into managing and configuring sharp fonts and icons, let's quickly go over what Nuklear is not...
## Possible future steps
The following features were often requested and discussed in the past and are *not* part of Nuklear yet. I wanted to write the font related ones down here for future reference. PRs *always* welcome! Maybe [code bounties](https://www.dragonflybsd.org/docs/developer/Code_Bounties/) could be a way forward.
### Multi-channel signed distance field text-rendering 
A [modern](https://github.com/Chlumsky/msdfgen) way of rendering text. In it's full 4-channel MTSDF variant as generated by [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen), this form of text rendering unlocks real time resizing without the need to bake multiple sizes, effects like soft shadows, hard shadows, bold fonts without the need to bake a bold variant and some more fancy text styling. Pulling in this feature set whilst staying true to what Nuklear is, is quite the challenge. Moreover, to properly support soft shadows glyphs will need to overlap, something Nuklear doesn't do.
### Font caching
Theoretically nothing stops you from saving the atlas as an image file and including it in the binary to skip the baking process. This is impossible in Nuklear's current form, as the atlas coordinates and image baking are handled in the same function [`nk_font_bake`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L281). If such an optimization is desired, [`nk_font_bake`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L1153) would need to be split to output the coordinates and skip the baking process. A suitable file format to implement such a task is the [Artery Atlas Font format](https://github.com/Chlumsky/artery-font-format).
### Real time font baking
Nuklear is fully aware of every unicode codepoint it requires. After building the command queue, but before rendering it, a call to stb_truetype could be made to bake the needed Glyphs. On the backend side this update could be pushed with glTexSubImage2D() in the case of OpenGL to update the GPU texture. This would remove the need to bake huge atlases to cover the vast character possibilities in non-western languages.
## Configuring the font
You may setup and switch between as many fonts as you wish. Different text sizes are treated as their own separate fonts.
If [`NK_INCLUDE_DEFAULT_FONT`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/HEADER#L104) is undefined, you are required to setup at least one font. Otherwise your program will hit an assert or SegFault if asserts are disabled. If you use one of the [provided back ends](https://github.com/Immediate-Mode-UI/Nuklear/tree/master/demo), configuring a font consists of:
* Creating a struct nk_font

### Always bake the question mark...
...even if your font is for non-western languages only!
[As defined in the source](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L876), the fallback character is the question mark. If the Unicode character is not present in the atlas, it will be replaced with the question mark.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/fallback.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/fallback.png)

However, if the question mark is not present, you will get an assert or SegFault if asserts are disabled. *Theoretically* there is a safeguard for this case, the [.notdef glyph](https://en.wikipedia.org/wiki/Unicode_input#Availability), aka the famous tofu block. As you can see, the icons didn't have a question mark baked and still were replaced by the tofu block. This is because the font has the .notdef character defined and subsequently baked.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/notdef.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/notdef.png)

However, stb_truetype doesn't always pick up on this. In the full Google Noto font, .notdef is present, but stb_truetype does not end up baking it. 

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/notdef_missing.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/notdef_missing.png)

As such, you will get an assert or SegFault if asserts are disabled, if you have a missing character in a font without the question mark present. So make sure to bake ?, which is code point `0x003F`, when you don't intend on baking the ASCII range. If you have a font without the question mark or an icon-only font, then redefine [`struct nk_font_config.fallback_glyph`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear.h#L3807) to another code point that is present in your font. This caution may be overkill, but it definitely beats hard to debug segfaults down the line.


[`nk_style_load_all_cursors(ctx, atlas->cursors);`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_style.c#L762)

## Oversampling
The jack-hammer solution to font sharpness issues. This is [a feature of stb_truetype](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/stb_truetype.h#L635), that increases the resolution of the glyphs in the font atlas, whilst taking into account how bilinear filtering on the GPU works. Thus the font atlas itself appears blurred when oversampling is used. [Nuklear's default font config](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L861) defines 3x horizontal oversampling to account for an issue resulting due to an interaction of sub-pixel positioning of characters and the GPU's bilinear filtering, further discussed in the Font sharpness chapter. Also it only weakly counteracts the main cause of font sharpness loss, stb_truetype baking blurry with certain font sizes, also discussed in the Font sharpness chapter.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/oversample_horizontal_only.png)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/oversample_horizontal_only.png)

The price you pay for using this is GPU memory and bake times. Using oversampling exponentially increases memory usage and should thus only be used as a last resort. Oversampling is one of the easiest ways to blow past texture size limits when using non-western language like Chinese with large font sizes. Which brings us to...
## Texture size limits
[8k Texture CJK](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/worst-case.png)
## Working with multiple fonts
Nuklear provides no abstraction higher than individually changing fonts in between defining GUI elements.
### Need multiple languages? Use `nk_begin_titled()`, not `nk_begin()`
# Font sharpness
stb_truetype causes blurriness to the text under certain circumstances. Thus Nuklear suffers from slightly blurry text in its default configuration if you are unlucky, especially when compared to the sharp and pixel perfect default ProggyClean.ttf. This is in small part because [character hinting is not used](https://github.com/nothings/stb/blob/c0c982601f40183e74d84a61237e968dca08380e/stb_truetype.h#L23), but the main cause is some (to me) unknown interaction of certain font sizes with stb_truetype's algorithm. Blurry text issues have been reported multiple times in both repos over the years. Luckily this can be fixed, without switching font handlers. Choosing the correct font size is the single biggest factor in how sharp your font is perceived, without resorting to heavy oversampling.

## Finding the correct size
Insert the baking process into your main rendering GUI loop, add a float property and connect it to the float size. Obviously only for testing and not the finished GUI, as we absolutely kill performance doing this. Using the GLFW backend, this look like this in my case:
```C
if (nk_begin_titled(ctx, "demo", "oversample h=1 v=1, pixel_snap on",
		    nk_rect(1, 1, 380, 380),
		    NK_WINDOW_BORDER|NK_WINDOW_MOVABLE|NK_WINDOW_SCALABLE|
		    NK_WINDOW_MINIMIZABLE|NK_WINDOW_TITLE)){
    nk_layout_row_dynamic(ctx, 40, 1);
    static float font_size = 27.5;
    nk_property_float(ctx, "Font size:", 0, &font_size, 100, 0.01, 0.01);

    nk_glfw3_font_stash_begin(glfw, &atlas);
    latin = nk_font_atlas_add_from_memory(
	atlas, (void *)NotoSansCJKjp_Regular_otf.pnt,
	NotoSansCJKjp_Regular_otf.size, font_size, &cfg_latin);
    nk_glfw3_font_stash_end(glfw);

    nk_layout_row_dynamic(ctx, 20, 1);
    nk_label(ctx, "ASCII only Test string... @ # ! $", NK_TEXT_LEFT);
}
nk_end(ctx);
```
[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/sharp_size.gif)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/sharp_size.gif)

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Bad-size-good-size.gif)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Bad-size-good-size.gif)

To what extent the wrong font size can make your text appear blurry is especially visible with the Japanese Kanji, which go from sharp to being a blurry mess.
## Pixel Snap
Nuklear allows you to set [`struct nk_font_config.pixel_snap = true;`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear.h#L3791).
This [rounds the float `glyph->xadvance`](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L385) to the nearest integer. `xadvance` is the amount that character's texture is horizontally incremented, when placed by Nuklear. This is a feature of *Nuklear* and doesn't change stb_truetype's baking process.  As such, the font atlas remains identical.
xadvance values go from this: 
```
10.646959, 13.322636, 12.393581, 17.949324, 18.135136, 14.939189, 16.555744, 12.040541, 11.854730, 18.841217, 12.059122, 10.479730, 11.297297, 10.535473, 8.528716, 11.037162, 10.293919, 14.121622, 9.476352, 11.724662, 11.724662, 10.331081, 11.000000, 13.136825, 11.668919, 11.260136, 11.483109, 11.520270, 9.457770, 9.532095, 9.680743, 15.236486, 9.253379, 11.501689, 10.628379, 15.552365, 15.701014, 12.356419, 13.991554, 10.182432, 9.457770, 15.310811, 10.665541
```
to this:
```
11.000000, 13.000000, 12.000000, 18.000000, 18.000000, 15.000000, 17.000000, 12.000000, 12.000000, 19.000000, 12.000000, 10.000000, 11.000000, 11.000000, 9.000000, 11.000000, 10.000000, 14.000000, 9.000000, 12.000000, 12.000000, 10.000000, 11.000000, 13.000000, 12.000000, 11.000000, 11.000000, 12.000000, 9.000000, 10.00000, 10.00000, 15.000000, 9.000000, 12.000000, 11.000000, 16.000000, 16.000000, 12.000000, 14.000000, 10.000000, 9.000000, 15.000000, 11.000000
```

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Pixelsnap_comparison.gif)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Pixelsnap_comparison.gif)

The pro of doing this, is improved sharpness by forcing all glyphs to be pixel aligned. Otherwise, when placing glyphs as defined by the sub-pixel positions of the font, the GPU's bilinear filtering interpolates the pixel values and the sharpness decreases if a glyph has a particularly unlucky sub-pixel placement in a string. The sharpness improvement is especially visible in the "lis" of the world "English" and 語. Moreover this prevents small sampling artefacts in the case of no oversampling and non-pixel aligned glyphs. Eg. the "h" in "English" and "a" in "...and J" appear to be cut off at the right side. The con of doing this, is that it changes the character spacing as defined by the font, visualized by the horizontal "jumping" you see in the gif. The icons remain unaffected, since the first character of a string is always placed on an integer coordinate and the icons are a single character.

[As mentioned by the documentation](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear.h#L3792), oversampling should be disabled if Pixel snap is enabled. (Contrary to the doc, only horizontal oversampling *needs* be this disabled. Though mixing vertical oversampling and pixel snap is a use case I don't see the upside of) If horizontal oversampling is enabled, then the GPU has actually something to sample against when doing bilinear interpolation, cutting down on the perceived sharpness loss and eliminating the cut-off artefact if no pixel snap is used. But you pay with 3x GPU memory cost. As already mentioned, [Nuklear's default font config](https://github.com/Immediate-Mode-UI/Nuklear/blob/dfec9f0e43f826ef8c337e1fc0a5900f9aa84c37/src/nuklear_font.c#L861) enables 3x horizontal oversampling, which seems to be a good sweet spot. Enabling Pixel snap together with horizontal oversampling barely changes sharpness, but still messes with Glyph positioning. It is thus discouraged as per the doc.

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Oversample_Pixelsnap_comparison.gif)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/Oversample_Pixelsnap_comparison.gif)

Carrying this to the logical conclusion: What is better, default 3x horizontal oversampling + no pixel snap or no oversampling + pixel snap?

[![](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/default_vs_pixelsnap.gif)](https://raw.githubusercontent.com/FrostKiwi/Nuklear-wiki/main/default_vs_pixelsnap.gif)

Not much of a difference in terms of sharpness. So I'd say go with PixelSnap + no oversampling for more memory headroom.

# Subsetting, compressing, appending to the binary
Font files, especially the ones covering the Chinese, Japanese and Korean Characters (commonly referred to as [CJK](https://en.wikipedia.org/wiki/CJK_characters)), like [Google's Noto in its CJK variants](https://github.com/googlefonts/noto-cjk), quickly become large in size. 20mB font files are rather common if you don't limit yourself to western languages. This clashes with Nuklear's goal of lean, statically compiled nature and the ability to target embedded platforms.
Here we have a couple of options to greatly reduce the filesize of the font.
## Packing fonts using [PyFT's](https://github.com/fonttools/fonttools) subset command

Download and install Python FontTools using pip. `pip install fonttools`. This gives you access to the pyftsubset command. If you need to subset WOFF 2.0 fonts (to later convert into ttf or otf for inclusion in Nuklear, install with `pip install fonttools[woff]`.
<details><summary>pyftsubset --help</summary>

```
pyftsubset -- OpenType font subsetter and optimizer

pyftsubset is an OpenType font subsetter and optimizer, based on fontTools.
It accepts any TT- or CFF-flavored OpenType (.otf or .ttf) or WOFF (.woff)
font file. The subsetted glyph set is based on the specified glyphs
or characters, and specified OpenType layout features.

The tool also performs some size-reducing optimizations, aimed for using
subset fonts as webfonts.  Individual optimizations can be enabled or
disabled, and are enabled by default when they are safe.

Usage: pyftsubset font-file [glyph...] [--option=value]...

At least one glyph or one of --gids, --gids-file, --glyphs, --glyphs-file,
--text, --text-file, --unicodes, or --unicodes-file, must be specified.

Args:

font-file
  The input font file.
glyph
  Specify one or more glyph identifiers to include in the subset. Must be
  PS glyph names, or the special string '*' to keep the entire glyph set.

Initial glyph set specification
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

These options populate the initial glyph set. Same option can appear
multiple times, and the results are accummulated.

--gids=<NNN>[,<NNN>...]
  Specify comma/whitespace-separated list of glyph IDs or ranges as decimal
  numbers.  For example, --gids=10-12,14 adds glyphs with numbers 10, 11,
  12, and 14.

--gids-file=<path>
  Like --gids but reads from a file. Anything after a '#' on any line is
  ignored as comments.

--glyphs=<glyphname>[,<glyphname>...]
  Specify comma/whitespace-separated PS glyph names to add to the subset.
  Note that only PS glyph names are accepted, not gidNNN, U+XXXX, etc
  that are accepted on the command line.  The special string '*' will keep
  the entire glyph set.

--glyphs-file=<path>
  Like --glyphs but reads from a file. Anything after a '#' on any line
  is ignored as comments.

--text=<text>
  Specify characters to include in the subset, as UTF-8 string.

--text-file=<path>
  Like --text but reads from a file. Newline character are not added to
  the subset.

--unicodes=<XXXX>[,<XXXX>...]
  Specify comma/whitespace-separated list of Unicode codepoints or
  ranges as hex numbers, optionally prefixed with 'U+', 'u', etc.
  For example, --unicodes=41-5a,61-7a adds ASCII letters, so does
  the more verbose --unicodes=U+0041-005A,U+0061-007A.
  The special strings '*' will choose all Unicode characters mapped
  by the font.

--unicodes-file=<path>
  Like --unicodes, but reads from a file. Anything after a '#' on any
  line in the file is ignored as comments.

--ignore-missing-glyphs
  Do not fail if some requested glyphs or gids are not available in
  the font.

--no-ignore-missing-glyphs
  Stop and fail if some requested glyphs or gids are not available
  in the font. [default]

--ignore-missing-unicodes [default]
  Do not fail if some requested Unicode characters (including those
  indirectly specified using --text or --text-file) are not available
  in the font.

--no-ignore-missing-unicodes
  Stop and fail if some requested Unicode characters are not available
  in the font.
  Note the default discrepancy between ignoring missing glyphs versus
  unicodes.  This is for historical reasons and in the future
  --no-ignore-missing-unicodes might become default.

Other options
^^^^^^^^^^^^^

For the other options listed below, to see the current value of the option,
pass a value of '?' to it, with or without a '='.

Examples::

    $ pyftsubset --glyph-names?
    Current setting for 'glyph-names' is: False
    $ ./pyftsubset --name-IDs=?
    Current setting for 'name-IDs' is: [0, 1, 2, 3, 4, 5, 6]
    $ ./pyftsubset --hinting? --no-hinting --hinting?
    Current setting for 'hinting' is: True
    Current setting for 'hinting' is: False

Output options
^^^^^^^^^^^^^^

--output-file=<path>
  The output font file. If not specified, the subsetted font
  will be saved in as font-file.subset.

--flavor=<type>
  Specify flavor of output font file. May be 'woff' or 'woff2'.
  Note that WOFF2 requires the Brotli Python extension, available
  at https://github.com/google/brotli

--with-zopfli
  Use the Google Zopfli algorithm to compress WOFF. The output is 3-8 %
  smaller than pure zlib, but the compression speed is much slower.
  The Zopfli Python bindings are available at:
  https://pypi.python.org/pypi/zopfli

Glyph set expansion
^^^^^^^^^^^^^^^^^^^

These options control how additional glyphs are added to the subset.

--retain-gids
  Retain glyph indices; just empty glyphs not needed in-place.

--notdef-glyph
  Add the '.notdef' glyph to the subset (ie, keep it). [default]

--no-notdef-glyph
  Drop the '.notdef' glyph unless specified in the glyph set. This
  saves a few bytes, but is not possible for Postscript-flavored
  fonts, as those require '.notdef'. For TrueType-flavored fonts,
  this works fine as long as no unsupported glyphs are requested
  from the font.

--notdef-outline
  Keep the outline of '.notdef' glyph. The '.notdef' glyph outline is
  used when glyphs not supported by the font are to be shown. It is not
  needed otherwise.

--no-notdef-outline
  When including a '.notdef' glyph, remove its outline. This saves
  a few bytes. [default]

--recommended-glyphs
  Add glyphs 0, 1, 2, and 3 to the subset, as recommended for
  TrueType-flavored fonts: '.notdef', 'NULL' or '.null', 'CR', 'space'.
  Some legacy software might require this, but no modern system does.

--no-recommended-glyphs
  Do not add glyphs 0, 1, 2, and 3 to the subset, unless specified in
  glyph set. [default]

--no-layout-closure
  Do not expand glyph set to add glyphs produced by OpenType layout
  features.  Instead, OpenType layout features will be subset to only
  rules that are relevant to the otherwise-specified glyph set.

--layout-features[+|-]=<feature>[,<feature>...]
  Specify (=), add to (+=) or exclude from (-=) the comma-separated
  set of OpenType layout feature tags that will be preserved.
  Glyph variants used by the preserved features are added to the
  specified subset glyph set. By default, 'calt', 'ccmp', 'clig', 'curs',
  'dnom', 'frac', 'kern', 'liga', 'locl', 'mark', 'mkmk', 'numr', 'rclt',
  'rlig', 'rvrn', and all features required for script shaping are
  preserved. To see the full list, try '--layout-features=?'.
  Use '*' to keep all features.
  Multiple --layout-features options can be provided if necessary.
  Examples:

    --layout-features+=onum,pnum,ss01
        * Keep the default set of features and 'onum', 'pnum', 'ss01'.
    --layout-features-='mark','mkmk'
        * Keep the default set of features but drop 'mark' and 'mkmk'.
    --layout-features='kern'
        * Only keep the 'kern' feature, drop all others.
    --layout-features=''
        * Drop all features.
    --layout-features='*'
        * Keep all features.
    --layout-features+=aalt --layout-features-=vrt2
        * Keep default set of features plus 'aalt', but drop 'vrt2'.

--layout-scripts[+|-]=<script>[,<script>...]
  Specify (=), add to (+=) or exclude from (-=) the comma-separated
  set of OpenType layout script tags that will be preserved. LangSys tags
  can be appended to script tag, separated by '.', for example:
  'arab.dflt,arab.URD,latn.TRK'. By default all scripts are retained ('*').

Hinting options
^^^^^^^^^^^^^^^

--hinting
  Keep hinting [default]

--no-hinting
  Drop glyph-specific hinting and font-wide hinting tables, as well
  as remove hinting-related bits and pieces from other tables (eg. GPOS).
  See --hinting-tables for list of tables that are dropped by default.
  Instructions and hints are stripped from 'glyf' and 'CFF ' tables
  respectively. This produces (sometimes up to 30%) smaller fonts that
  are suitable for extremely high-resolution systems, like high-end
  mobile devices and retina displays.

Optimization options
^^^^^^^^^^^^^^^^^^^^

--desubroutinize
  Remove CFF use of subroutinizes.  Subroutinization is a way to make CFF
  fonts smaller.  For small subsets however, desubroutinizing might make
  the font smaller.  It has even been reported that desubroutinized CFF
  fonts compress better (produce smaller output) WOFF and WOFF2 fonts.
  Also see note under --no-hinting.

--no-desubroutinize [default]
  Leave CFF subroutinizes as is, only throw away unused subroutinizes.

Font table options
^^^^^^^^^^^^^^^^^^

--drop-tables[+|-]=<table>[,<table>...]
  Specify (=), add to (+=) or exclude from (-=) the comma-separated
  set of tables that will be be dropped.
  By default, the following tables are dropped:
  'BASE', 'JSTF', 'DSIG', 'EBDT', 'EBLC', 'EBSC', 'PCLT', 'LTSH'
  and Graphite tables: 'Feat', 'Glat', 'Gloc', 'Silf', 'Sill'.
  The tool will attempt to subset the remaining tables.

  Examples:

  --drop-tables-='BASE'
      * Drop the default set of tables but keep 'BASE'.

  --drop-tables+=GSUB
      * Drop the default set of tables and 'GSUB'.

  --drop-tables=DSIG
      * Only drop the 'DSIG' table, keep all others.

  --drop-tables=
      * Keep all tables.

--no-subset-tables+=<table>[,<table>...]
  Add to the set of tables that will not be subsetted.
  By default, the following tables are included in this list, as
  they do not need subsetting (ignore the fact that 'loca' is listed
  here): 'gasp', 'head', 'hhea', 'maxp', 'vhea', 'OS/2', 'loca', 'name',
  'cvt ', 'fpgm', 'prep', 'VMDX', 'DSIG', 'CPAL', 'MVAR', 'cvar', 'STAT'.
  By default, tables that the tool does not know how to subset and are not
  specified here will be dropped from the font, unless --passthrough-tables
  option is passed.

  Example:

   --no-subset-tables+=FFTM
      * Keep 'FFTM' table in the font by preventing subsetting.

--passthrough-tables
  Do not drop tables that the tool does not know how to subset.

--no-passthrough-tables
  Tables that the tool does not know how to subset and are not specified
  in --no-subset-tables will be dropped from the font. [default]

--hinting-tables[-]=<table>[,<table>...]
  Specify (=), add to (+=) or exclude from (-=) the list of font-wide
  hinting tables that will be dropped if --no-hinting is specified.

  Examples:

  --hinting-tables-='VDMX'
      * Drop font-wide hinting tables except 'VDMX'.
  --hinting-tables=''
      * Keep all font-wide hinting tables (but strip hints from glyphs).

--legacy-kern
  Keep TrueType 'kern' table even when OpenType 'GPOS' is available.

--no-legacy-kern
  Drop TrueType 'kern' table if OpenType 'GPOS' is available. [default]

Font naming options
^^^^^^^^^^^^^^^^^^^

These options control what is retained in the 'name' table. For numerical
codes, see: http://www.microsoft.com/typography/otspec/name.htm

--name-IDs[+|-]=<nameID>[,<nameID>...]
  Specify (=), add to (+=) or exclude from (-=) the set of 'name' table
  entry nameIDs that will be preserved. By default, only nameIDs between 0
  and 6 are preserved, the rest are dropped. Use '*' to keep all entries.

  Examples:

  --name-IDs+=7,8,9
      * Also keep Trademark, Manufacturer and Designer name entries.
  --name-IDs=''
      * Drop all 'name' table entries.
  --name-IDs='*'
      * keep all 'name' table entries

--name-legacy
  Keep legacy (non-Unicode) 'name' table entries (0.x, 1.x etc.).
  XXX Note: This might be needed for some fonts that have no Unicode name
  entires for English. See: https://github.com/fonttools/fonttools/issues/146

--no-name-legacy
  Drop legacy (non-Unicode) 'name' table entries [default]

--name-languages[+|-]=<langID>[,<langID>]
  Specify (=), add to (+=) or exclude from (-=) the set of 'name' table
  langIDs that will be preserved. By default only records with langID
  0x0409 (English) are preserved. Use '*' to keep all langIDs.

--obfuscate-names
  Make the font unusable as a system font by replacing name IDs 1, 2, 3, 4,
  and 6 with dummy strings (it is still fully functional as webfont).

Glyph naming and encoding options
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

--glyph-names
  Keep PS glyph names in TT-flavored fonts. In general glyph names are
  not needed for correct use of the font. However, some PDF generators
  and PDF viewers might rely on glyph names to extract Unicode text
  from PDF documents.
--no-glyph-names
  Drop PS glyph names in TT-flavored fonts, by using 'post' table
  version 3.0. [default]
--legacy-cmap
  Keep the legacy 'cmap' subtables (0.x, 1.x, 4.x etc.).
--no-legacy-cmap
  Drop the legacy 'cmap' subtables. [default]
--symbol-cmap
  Keep the 3.0 symbol 'cmap'.
--no-symbol-cmap
  Drop the 3.0 symbol 'cmap'. [default]

Other font-specific options
^^^^^^^^^^^^^^^^^^^^^^^^^^^

--recalc-bounds
    Recalculate font bounding boxes.
--no-recalc-bounds
    Keep original font bounding boxes. This is faster and still safe
    for all practical purposes. [default]
--recalc-timestamp
    Set font 'modified' timestamp to current time.
--no-recalc-timestamp
    Do not modify font 'modified' timestamp. [default]
--canonical-order
    Order tables as recommended in the OpenType standard. This is not
    required by the standard, nor by any known implementation.
--no-canonical-order
    Keep original order of font tables. This is faster. [default]
--prune-unicode-ranges
    Update the 'OS/2 ulUnicodeRange*' bits after subsetting. The Unicode
    ranges defined in the OpenType specification v1.7 are intersected with
    the Unicode codepoints specified in the font's Unicode 'cmap' subtables:
    when no overlap is found, the bit will be switched off. However, it will
    *not* be switched on if an intersection is found.  [default]
--no-prune-unicode-ranges
    Don't change the 'OS/2 ulUnicodeRange*' bits.
--recalc-average-width
    Update the 'OS/2 xAvgCharWidth' field after subsetting.
--no-recalc-average-width
    Don't change the 'OS/2 xAvgCharWidth' field. [default]
--recalc-max-context
    Update the 'OS/2 usMaxContext' field after subsetting.
--no-recalc-max-context
    Don't change the 'OS/2 usMaxContext' field. [default]
--font-number=<number>
    Select font number for TrueType Collection (.ttc/.otc), starting from 0.
--pretty-svg
    When subsetting SVG table, use lxml pretty_print=True option to indent
    the XML output (only recommended for debugging purposes).

Application options
^^^^^^^^^^^^^^^^^^^

--verbose
    Display verbose information of the subsetting process.
--timing
    Display detailed timing information of the subsetting process.
--xml
    Display the TTX XML representation of subsetted font.

Example
^^^^^^^

Produce a subset containing the characters ' !"#$%' without performing
size-reducing optimizations::

  $ pyftsubset font.ttf --unicodes="U+0020-0025" \
    --layout-features='*' --glyph-names --symbol-cmap --legacy-cmap \
    --notdef-glyph --notdef-outline --recommended-glyphs \
    --name-IDs='*' --name-legacy --name-languages='*'
```
</details>

Now we can subset our font files and greatly drop the size of our final Nuklear program. Let's say we only need English [(ASCII U+0020-007E)](https://en.wikipedia.org/wiki/Basic_Latin_(Unicode_block)#Table_of_characters), German+Common Symbols [(U+00A0-00FF)](https://en.wikipedia.org/wiki/Latin-1_Supplement_(Unicode_block)#Character_table) and Russian [(U+0400-04FF)](https://en.wikipedia.org/wiki/Cyrillic_(Unicode_block)#Block).
```
pyftsubset NotoSansCJKjp-Regular.otf --unicodes="U+0020-007E, U+00A0-00FF, U+0400-04FF" --no-hinting
```
From 16MB to 32KB. Now that's a drop!
stb_truetype.h [does not use hinting](https://github.com/nothings/stb/blob/c0c982601f40183e74d84a61237e968dca08380e/stb_truetype.h#L23). As such we can fully strip out all hinting information with `--no-hinting`, dropping the final filesize by an additional 15%.