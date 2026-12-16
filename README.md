---
title: "ImgaViewer - MSX, Amiga & C64 Image Viewer and Converter"
description: "Free Windows image viewer and retro graphics converter for MSX (Screen 1/2/5/7/12, V9990), Amiga (OCS, ECS, AGA, HAM8), and C64."
---

# ImgaViewer – MSX, Amiga & C64 Image Viewer and Converter

started out as an image viewer for sorting my photographs, with big thumbnails to see details like closed eyes. However, it ended up displaying all registered WMI videos, as well as a lot of MSX formats in every screen mode (including V9000), a C64 viewer, and an Amiga viewer. The name? Well, that was a typo, but I kept it anyway.

In the meantime, a converter for MSX (1/2/2+ and V9000), C64, and Amiga has been added, where you can define your own routing. Sometimes it is not possible to create a good replica due to color limitations, especially on MSX screen 2 and the C64. Because of this, I took a different approach. Since I usually ended up editing images and pictures in Clip Studio Paint first using filters, I replicated my most used filters to apply before conversion. For example, "multiply" can help a lot with light pastel colors, but some "color dodge" might also be needed. 

Is this perfect? No. There are other very good converters out there, and some tend to perform better for certain images than others.

Remember, MSX 1 and C64 always need some fiddling. Sometimes a more artistic approach is better on these machines because of their limitations. "Multiply" and some "color dodge" can help with skin and subtle tones in anime-like images. Also, try "serial" in the routing. The image type can also help, since "refine" and "dither" are adjusted for each setting.

Note: the example images were generated with ComfyUI.

See documentation below.

[Download ImgaViewer](https://github.com/mbruines/ImgaViewer/releases/latest)

## Some screen 2 examples.
<img src="Screenshots/screen2.png" width="400">
<img src="Screenshots/screen 2 v3.png" width="400">

## A C64 example 
<img src="Screenshots/C64.png" width="400">

## Some MSX-2 examples (screen 4/5/7)
<img src="Screenshots/Screen 5.png" width="400">
<img src="Screenshots/Screen 7.png" width="400">

## Screen 4
<img src="Screenshots/screen 4.png" width="400">


## A MSX-2+ example (screen 12)
<img src="Screenshots/Screen12.png" width="400">

## V9000 examples (P2 and B3)
<img src="Screenshots/V9990 P2.png" width="400">
<img src="Screenshots/V9990 B3.png" width="400">

## Amiga OCS/ECS (standard lores and EHB)
<img src="Screenshots/OCS.png" width="400">
<img src="Screenshots/EHB.png" width="400">

## Amiga AGA (8bit indexed and HAM8)
<img src="Screenshots/AGA 8Bit.png" width="400">
<img src="Screenshots/AGA HAM8.png" width="400">


## Requirements:

Windows 10/11.
DirectX 11.
.NET runtime 4.7.2 or up.

Full-HD monitor (or better) is recommended.

# Main window

<img src="Screenshots/main-window.png" alt="ImgaViewer main window" width="800">

## Menu

**File.** Open folder (Ctrl+O) opens the folder picker. Manage sort folders edits the destinations available when moving a thumbnail. Show filenames toggles thumbnail labels. Save thumbs enables or disables saved previews for the current folder. Refresh thumbs rebuilds them.

**View.** Select display chooses a monitor for the maximised or fullscreen viewer. Display mode offers Window, Fullsize window and Fullscreen. Refresh (Ctrl+F5 or F5) reloads the current folder.

**Language.** When available, choose the application language from the Language menu.

**Help.** About shows application information.

## Toolbar

**Open folder.** Choose the folder whose pictures and videos you want to browse.

**Manage sort folders.** Set the move destinations shown in the thumbnail context menu.

**Thumbnail size.** Choose the thumbnail size in pixels. Ctrl+mouse wheel also changes the size in the thumbnail pane.

**Show filenames.** Show or hide filenames below the thumbnails.

**Save thumbs.** Use a saved thumbnail cache for the current folder. Refresh thumbs rebuilds the cache with the current thumbnail size and filename setting.

**Viewer mode and monitor.** Cycle through Window, Fullsize window and Fullscreen. Use the monitor selector for a fullsize or fullscreen viewer.

**Video frame.** Choose the time used for video thumbnails, from 0:00 to 3:00 in 15-second steps.

**Viewer scaling filter.** Choose Bilinear, Bicubic, Lanczos or Nearest Neighbour for display scaling. Nearest Neighbour keeps hard pixel edges visible.

**Video enhancements.** Toggle Denoise, Deblock or Sharpen for video playback. Use the arrow beside each button to adjust its strength.

## Folders

**Folder tree.** Expand a folder to see available subfolders. Select a folder to show its supported files in the thumbnail pane.

**Folder path.** Type or paste a local or network folder path and press Enter. Press Esc to restore the current path. The folder icon opens the folder picker.

**Batch Convert Image Type.** Right-click a folder and choose this command to open the converter for a batch. Use the source file type setting to limit the input files.

**Batch Convert File Format (lossless).** The folder context menu lists compatible file-format conversions when available. Choose a target to convert the eligible files in the folder.

**Status bar.** Shows feedback about browsing, thumbnail generation, moving files and conversion.

## Thumbnails

**Select and open.** Click a thumbnail to select it. Double-click or press Enter to open it in the viewer. If a viewer is already open, selecting a thumbnail updates it.

**Keyboard navigation.** Use the arrow keys to move through thumbnails. Home and End go to the first and last item. Page Up and Page Down move by a page.

**Preview on hover.** Move the pointer over a thumbnail to see its preview details. A video can play a thumbnail preview while you hover over it. Click once on the thumbnail preview and it will keep previewing until one click again.

**Convert Image Type.** Right-click a supported image thumbnail to open the converter for that file.

**Convert File Format (lossless).** Compatible retro images can be converted directly to one of the formats offered in the context menu.

**Convert Current Frame.** Open the image converter for the current frame of a video from its thumbnail menu.

**Export video frame sequence.** Open the options for exporting a sequence of frames from the selected video.

**Move to a sort folder.** Right-click a thumbnail and choose one of the configured sort folders. This moves the file to the selected destination.

# Player

When playing a video or displaying an image, you can zoom in and out by using Ctrl + scroll wheel. Panning is done by clicking and holding the mouse button, and then moving your mouse.

Scrollwheel and page-up/down selects the previews or next image or video.

When playing a video, you can use the left arrow key to go back 10 seconds and the right arrow key to skip ahead 10 seconds. Pressing the down arrow key takes you to the middle of the video, and the up arrow key goes back to the start of the video.

When displaying images, the previous and the 5 images ahead will be preloaded in videoram when available.

# Conversion controls

The output mode and image type determine which controls are available. In an open section, unavailable sliders remain visible but disabled. Double-click a slider to restore its default. You can also use the mouse wheel, drag the slider or type a value.

<img src="Screenshots/conversion-controls.png" alt="ImgaViewer conversion controls" width="800">

## Top bar

**System.** Selects the target platform and determines which screen modes and settings are available.

**Screen mode.** For MSX, choose a SCREEN mode or a V9990 mode. Formats without a screen mode appear separately at the bottom. For Amiga, choose OCS, ECS, AGA or RTG, then choose a compatible screen mode if one is needed.

**Output format.** Shows the formats available for the selected mode. For PC, PNG is the default and FLI/FLC are available for multi-frame animation.

**Source / output file name.** With multiple images, choose the source shown in both previews. With one image, edit the output file name in this field. The selected output format supplies the extension.

**Output folder.** Shows or sets the destination folder for the converted files.

**Preset.** Applies a previously loaded set of conversion settings.

**Load.** Reads a saved settings preset from an XML file and applies it to the dialog.

**Save.** Writes the current conversion settings to an XML preset file.

**Reset adjustments.** Restores the converter’s adjustment values and brightness ranges to their defaults. The Conversion Flow layout and Refine reference keep their current settings.

**Conversion Flow.** Opens the flow editor alongside the converter, with a live preview. The block order, effect routing and Refine reference are kept while ImgaViewer is open and stay out of preset files.

## Effects

Expand Effects to access source adjustments. Parallel gives every colour effect the same input. Serial passes each effect’s result to the next. Change the order and routing in Conversion Flow. Contour Detection supplies a separate layer for Image Preparation.

### Colour effects

**Multiply.** Darkens RGB channels. Light colours are affected less than mid-tones.

**Color Burn.** Darkens colours and increases contrast, especially in shadows.

**Color Dodge.** Brightens colours and can push highlights towards white.

**Linear Burn.** Darkens colours by subtracting the inverse of the source channel value.

**Exclusion.** Blends each RGB channel with A + B − 2 × A × B / 255. This gives a lower-contrast result than Difference.

**Vivid Light.** Deepens dark tones and brightens light tones to increase contrast.

**Hard Mix.** Per RGB channel, a sum below 255 gives 0 and a sum of 255 or higher gives 255 at full strength and opacity.

**Original Opacity (%).** Blends the image entering the effect chain back in at the position of the Original block. 0% leaves the mix unchanged. At 100%, the input image is restored at that point. Later effects still apply. The slider works in Parallel and Serial.

### Colour effect settings

**Strength (%).** Sets the strength of each internal layer from 0 to 100%. At 0%, the effect is skipped and its other controls are disabled. They retain their values.

**Factor.** Sets the number of internal layers or passes, from 1 to 16. Each pass uses the original image as its blend source.

**Opacity (%).** Sets the coverage of each completed colour effect from 0 to 100%. The default is 100%. At 0%, the layer is invisible. An upper effect layer at 100% covers the layers below it.

**Start / End.** Limit an effect to source brightness values from 0 (black) to 255 (white). A range of 0–255 applies the effect throughout the image.

### Contour Trace

**Contour Enhancement (%).** Sets the opacity of the black Contour Trace layer from 0 to 100%. At 100%, line pixels are black before colour reduction. Areas outside the detected lines remain transparent.

**Line Thinning (%).** Thins the contour layer. At 0%, the original line width is preserved. At 100%, Zhang-Suen thinning runs to completion, reducing strokes to one pixel where possible. Contour opacity is controlled separately.

**Panel state.** Effects, Before conversion, Color channels and After conversion remember their expanded or collapsed state while ImgaViewer is running, including when you reopen the conversion dialog. This state is kept in memory only.

## Before conversion

### Crop and aspect ratio

**Area selection.** Lets you draw or adjust the source crop. Conversion uses the selected image area.

**Lock aspect ratio.** Keeps the crop’s width-to-height ratio fixed while you resize the selection.

**Clear selection.** Clears the crop so the whole image is used again.

### Image profile and palette

**Image type.** Selects General / Default, Anime / Illustration, Photo or Pixel Art. The profile influences detail, colour and scaling. Existing Photo 2 presets appear as Photo. If the preset contains no slider values, Base color and Refine algorithm are set to 25.

**Colour** **mode.** Selects colour, grayscale or monochrome processing where supported. Monochrome can use selected palette colours.

**Palette and** **colour** **selection.** Uses the full palette or limits the conversion to the selected colours. Select all and clear all change the available selection together.

### Tone correction

**Base color.** Sets the initial colour selection from 0 to 25 for MSX SCREEN 2 and C64 Multicolor (Koala and Blazing Paddles). At 0 the profile uses its base colour selection.

**Exposure (EV).** Multiplies exposure in the tone correction. +1 EV doubles the exposure multiplier and −1 EV halves it.

**Brightness.** Raises or lowers the brightness in the tone correction. This is separate from changing the source before that correction.

**Contrast.** Increases or decreases the separation between lighter and darker tones in the tone correction.

**Gamma.** Changes the midtone curve. Above 1.00 it lightens midtones, below 1.00 it darkens them, and 1.00 is neutral.

**Tone saturation.** Adjusts the strength of the colours during tone correction, after source correction and target resizing in the retro conversion path. Positive values intensify colour. Negative values reduce it.

**Black point.** Sets the input level mapped to black. Raising it makes more of the darkest input tones black.

**White point.** Sets the input level mapped to white. Lowering it makes more of the brightest input tones white.

**Shadows.** Raises or lowers the dark areas in the tone correction, with the strongest effect in the shadows.

**Highlights.** Raises or lowers the brightest areas in the tone correction, with the strongest effect in the highlights.

### Detail and local contrast

**Sharpen.** Increases local edge contrast so contours and fine detail stand out more.

**Local contrast.** Increases contrast between nearby image areas, so local light and dark differences become more pronounced.

**Adaptive Tone Mapping (%).** Adjusts tones according to local brightness to recover detail in shadows and highlights.

### Source colour and filters

**Source hue.** Rotates the source hue in degrees before the main tone correction. It changes which colour a pixel has, for example from red toward orange.

**Source brightness.** Brightens or darkens the source in the early source correction stage.

**Source contrast.** Changes the difference between light and dark in the early source correction stage.

**Source saturation.** Changes source colour intensity before the main tone correction. Positive values intensify colour. Negative values move colours toward gray.

**Colour** **flattening.** Reduces small colour variations so areas with related colours become more uniform before palette conversion.

**Kuwahara Strength (%).** Smooths neighbouring colours while preserving edges. Higher values simplify areas of colour.

**Kuwahara Radius.** Sets the size of the neighbourhood examined by the Kuwahara filter.

### Posterisation and colour enhancement

**Posterize Luminance (%).** Reduces the number of brightness levels.

**Posterize RGB (%).** Reduces the number of values available to each RGB channel.

**Pastel enhancement.** Adds colour intensity especially to light, muted colours before palette selection.

**Lightness enhancement.** Increases local lightness contrast mainly in shadows and bright areas and can temper the lightness of tinted highlights.

**Colour** **separation.** Increases the separation between colours so similar areas are more distinguishable after palette conversion.

## Colour channels

**Colour** **group.** Selects the hue group edited by the channel sliders, such as red. The group follows image hues, with smooth transitions between neighbouring groups.

**Hue shift.** Moves the selected colour group around the hue circle. Other groups keep their own settings.

**Saturation.** Changes the colour intensity of the selected group. Positive values strengthen the colour and negative values mute it.

**Preservation.** Increases the preference for retaining the original hue of the selected group when mapping pixels to the output palette.

**Warm preservation.** Protects muted warm colours, such as skin tones or soft browns, from hue shifts during palette conversion. This control applies across colour groups.

**Brightness.** Changes how light or dark the selected colour group appears while leaving the other groups’ brightness settings intact.

## After conversion

### Dither adjustment

**Dither strength.** Sets the amount of the selected dithering effect. At 0% the dither contribution is disabled.

**Dark threshold.** Sets the brightness below which shadow dither reduction applies. Raising it extends the effect into lighter areas.

**Shadow dither reduction.** Reduces dithering in pixels below the dark threshold. A higher setting suppresses more of the dither in those dark areas.

**Local structure.** Makes the dither strength depend more on local image detail, reducing dither in smooth areas.

**Block boundary.** Reduces how much error diffusion crosses a SCREEN 2 or 4 colour-attribute boundary. At 100% the error is blocked at that boundary.

### Tile colour and structure

**Neutral protection.** Gives suitable neutral palette colours more weight for near-gray parts, which helps avoid a coloured cast.

**Colour** **accuracy.** Weights hue and chroma error when the encoder chooses the colours for each tile segment. Higher values favour closer colour matches.

**Brightness accuracy.** Weights errors in lightness independently from hue and chroma. Higher values favour colours with a closer brightness match.

**Saturation bias.** Changes which equally plausible palette colours are preferred. Positive values favour more saturated colours and negative values favour more muted ones.

**Scanline strength.** Sets the contribution of the scanline effect in the contour-aware SCREEN 2 method when dithering is active.

**Edge preservation.** Gives contours more weight when the perceptual tile method selects colours and patterns.

**Region consistency.** Increases the preference for consistent colours or patterns across nearby parts of the same region.

**Block luminance detail / detail reduction.** In the classic method, gives local brightness differences more influence when choosing a block’s colour pair. In perceptual modes, a higher setting smooths fine texture in similarly coloured areas before choosing the pattern.

### Refine

**Refine algorithm.** Selects the refinement strategy from 0 to 25. For Photo, 0 uses Photo 1 and 25 uses Photo 2, which evaluates a wider pixel neighbourhood. At 0, Anime and Pixel Art use their original refinement. The slider can be set with zero passes in supported modes. It is disabled at 15-bit colour and above.

**Refine reference.** Refine starts from the first palette conversion. Use Conversion Flow to choose the reference with Early refine or Late refine. Late refine is the default.

**Refine passes.** Sets the maximum number of optimisation passes after colour reduction and dithering. Range 0–8. Default 0 disables Refine. The search stops earlier when a pass finds no improvement.

**Refine strength.** Controls how readily Refine accepts changes. Lower values penalise larger colour changes more. Range 0–100%. Default 75%. At 0% Refine is skipped.

**Refine detail.** Controls how strongly Refine protects contours and flat areas while reducing perceptual colour error. Higher values give individual pixels more weight in those areas. Range 0–100%. Default 75%.

**Refine radius.** Sets the spatial reach of the local error calculation. A larger radius lets surrounding pixels influence the evaluation over a wider area. Range 0.5–3.0. Default 1.0.

### Quantisation

**Structural Quantization (%).** Gives local structure more weight when mapping the image to the target palette.

**Edge-aware Quantization (%).** Gives detected edges more weight in palette colour selection.

## Conversion and preview

### Conversion settings

**Dithering.** Selects the method that distributes colour approximation across pixels. None turns off this step.

**Image fit.** Chooses whether to fit the image with borders, fill the target with cropping or stretch it to the output dimensions.

**Reduction.** Selects the colour reduction or palette generation method for the current output.

**Palette size.** Limits the number of colours the selected method can allocate, subject to the target’s hardware or format limit.

**Iterations.** Controls how many iterations an iterative palette method may use to improve its result. More iterations may take longer.

### Comparison and export

**Compare B.** Shows a second preview for alternative settings. Use B’s dithering, reduction or settings editor to compare with the export result A.

**Edit result B / Edit result A.** Switches which result’s settings you are editing. Returning to A restores A’s controls.

**Optimize.** Searches candidate settings for supported modes and applies the resulting settings to the current conversion. The preview then updates.

**Convert.** Starts the export with the settings of result A.

**Cancel.** Closes the conversion dialog without starting a new export.

**Original and result previews.** Show the source and converted image. The animation in the result header means a preview calculation is in progress. Use the wheel to zoom, drag to pan and double-click for full screen. In crop mode, hold Space while dragging to pan. Ctrl+0 resets the zoom.

## Format-specific options

### Source and PC

**Source file type.** Filters the input list by file extension when processing a folder or batch.

**Processing system.** Selects the retro target used when a retro conversion is applied before saving a PC image.

**PC width and height.** Width and Height initially show the source pixel dimensions. Enter new values to resize the output.

**PC bit depth.** Selects the number of bits per pixel from the options supported by the file format.

**Enlarge / reduce filter.** Select the resampling filters. Both default to Bicubic.

**FLI / FLC palette.** For multi-frame animation, choose a fixed palette for the whole animation or recalculate it for each frame. Fixed is the default.

### MSX

**Separate PAL file.** Writes the supported MSX palette to a separate file beside the image.

**RLE.** Uses run-length encoding for supported exports to store repeated bytes more compactly.

**SCREEN 2 method and quality.** Select the classic or perceptual method where available and set the search quality for the perceptual method.

**Shape width and height.** Set the raster dimensions for supported shape formats.

**Interlace.** Selects interlaced output for supported modes. The result uses interleaved image fields.

### C64

**C64 background.** Sets the shared background colour for applicable C64 modes. Auto lets the encoder choose the colour.

### V9990

**V9990 screen mode.** B0 to B7, P1 and P2 appear after the MSX SCREEN modes. P1 uses the full 256 × 212 raster and P2 the full 512 × 212 raster.

**V9990 output formats.** Output Format offers G9B for B modes and G9P for P modes. B1 and B3 also offer their native VRAM dumps.

**G9B** **colours****.** Selects the V9990 colour encoding, such as indexed colour, RGB, YJK or YUV where supported.

**G9B and G9P compression.** Choose Uncompressed or Compressed (BitBuster) directly in Output Format.

### Amiga

**Amiga chipset.** The first Amiga list offers OCS, ECS, AGA and RTG.

**Amiga mode.** Selects the colour encoding, such as indexed, EHB, HAM or dual playfield where supported.

**Amiga screen mode.** The next list offers the display modes supported by the selected chipset. Laced entries include interlace. RTG uses Depth, Width and Height.

**Amiga RTG depth.** Sets the bits per pixel for an RTG export.

**Amiga** **bitplanes****.** Sets the number of bitplanes for applicable indexed modes, controlling how many colour indices can be represented.

**Amiga width and height.** Set the raster dimensions within the limits of the selected Amiga mode.

**Amiga output format.** Amiga ILBM is uncompressed by default. Amiga ILBM Compressed uses ByteRun1.

# Conversion Flow

Open Conversion Flow from the converter’s top bar. The blocks show which adjustments belong together. The sliders listed here are in the converter. Keep both windows open to adjust the values and the order while checking the preview.


<img src="Screenshots/conversion-flow.png" alt="ImgaViewer Conversion Flow" width="800">


**Live preview.** Dropping a block, changing an option or clicking Reset starts a new preview calculation. Use Alt+Tab or the taskbar icon to switch between windows.

**Apply, Cancel, Reset.** Apply keeps the current layout and leaves the window open. Cancel and the window’s close button restore the last applied layout. Reset restores the standard flow, including Late refine. Reset adjustments in the converter resets adjustment values and brightness ranges. The flow is retained in memory when the converter closes and until you exit ImgaViewer.

## Source and Effects

**Source Image / Crop.** Uses the selected source and crop. The source feeds both the effects path and contour detection.

**Early Source Correction.** Hue (°), Brightness (%), Contrast (%) and Source saturation (%). Before Effects places these four source sliders before the effect chain. After Effects is the standard position. The block can also be dragged to either position.

**Parallel / Serial.** Parallel gives every effect the same input and stacks the results in the displayed order. Serial passes each effect’s result to the next effect. The standard mode is Parallel.

**Multiply, Color Burn, Color Dodge, Linear Burn, Exclusion, Vivid Light, Hard Mix.** Each of these seven blocks has Strength (%), Factor, Opacity (%), Start and End sliders. Strength sets the effect per layer, Factor sets the layer count, and Opacity blends the result. Start and End set the source brightness range. Drag the blocks to change their order.

**Original.** Drag this block to choose where to blend the effect chain’s input back in. It starts after Hard Mix and has one slider, Original Opacity (%), with a default of 0%. If Early Source Correction is before the effects, the input already includes that correction.

**Effect Composite.** Combines the effect results in Parallel, or takes the result of the last effect in Serial.

**Contour Detection.** Finds contours in the source and sends a separate contour layer to Apply Contour Layer. The contour sliders are listed under that block.

## Image Preparation

Drag the blocks to change their processing order. The order below is the standard one.

**Scale to Target Raster.** Uses Image fit, the target dimensions and the applicable scaling filter to size the image.

**Apply Contour Layer.** Applies the layer from Contour Detection. Contour Enhancement (%) controls its contribution, Line Thinning (%) controls its width, and Start and End limit it by source brightness.

**Tone Curve and Saturation.** Exposure (EV), Brightness (%), Contrast (%), Gamma, Tone saturation (%), Black point (%), White point (%), Shadows (%) and Highlights (%).

**Detail and Posterisation.** Local contrast (%), Adaptive Tone Mapping (%), Sharpening (%), Posterize Luminance (%) and Posterize RGB (%).

**Regional Filters.** Color Flattening, Kuwahara Strength (%) and Kuwahara Radius.

**Colour Channels.** Hue Shift, Saturation, Preserve and Brightness (%) apply to the selected source colour group. Warm applies across groups.

**Colour Enhancement.** Pastel (%), Lightness (%) and Separation (%). Move this block above Detail and Posterisation to apply Pastel before Local contrast.

**Output Preparation.** The fixed last block. Prepares the processed image for colour selection and provides the prepared reference for Refine where the mode supports it.

## Colour Selection and Output

The blocks in this section have a fixed order. The available controls depend on the output mode and colour depth.

**Palette and Initial Colour Selection.** Uses Color Mode, Palette and Reduction. Base color controls the initial colour selection where available. Palette size and Iterations apply to methods that expose them.

**Dithering and Pixel Assignment.** Uses Dithering, Strength (%), Shadow Thr. (%), Shadows (%), Structure (%) and Boundary (%), where available, to control dithering and pixel assignment.

**Initial Converted Image.** The first conversion result. This is the starting image for Refine when enabled.

**Refine.** Refine algorithm, Refine Passes, Refine Strength (%), Refine Detail (%) and Refine Radius. Refine starts from Initial Converted Image. Use the buttons directly below the Refine block to choose its reference. The arrow and live preview update when you switch.

**Early refine.** Uses the result of Source and Effects (block 1), scaled to the target raster.

**Late refine.** Uses the result after Image Preparation (block 2). This is the default.

**Final Colour Distribution.** Applies the target’s colour constraints. Depending on the mode, colour and pattern choices use Neutral Protect (%), Color Accuracy (%), Brightness (%), Saturation Bias (%), Scanline Strength (%), Edges (%), Consistency (%), block luminance detail, Structural Quantization (%) and Edge-aware Quantization (%). These mode-dependent settings can also influence the initial colour assignment.

**Preview.** Shows the converted image.

**Export.** Convert writes the result in the selected output format.
