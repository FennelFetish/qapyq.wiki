# Basics

Use the toolbar at the top of the Main Window to select tools and toggle windows.


## Main Window
- Burger menu in top left corner of Main Window:
  - Shows available keyboard shortcuts.
  - Use the Model Settings to configure your models.
- Load image by drag and dropping files or folders into the Main Window.
  - Hold SHIFT while dropping to append files.


## Image Viewer
- Zoom in and out with the mouse wheel.
- Pan the image by dragging with the mouse.

These controls are available in all Tools, but some Tools may replace them with optimized behavior.<br/>
For example, the Crop Tool uses the mouse wheel for adjusting the crop region instead of zooming.

In these cases, you can hold `CTRL` to switch back to zooming and panning.


# Tools

## Measure Tool
1. Right click starts and freezes the measurement.
2. Status bar at the bottom of the Main Window displays the values.

- Useful for estimating:
  - Mask grow/shrink amount
  - Blur radius/kernel size
  - ...


## Compare Tool
Load a second image
- by dropping it onto the right side of the Main Window,
- or by right-clicking on an image in the gallery.


## Crop Tool
1. Load a bunch of images.
2. Set export path.
    - A preview of the destination path is shown at the bottom.
3. Use the mouse to select the crop region.
4. Press the left mouse button **twice**.
    - The first click fixes the selection, the second click confirms it.
    - To reset the selection, right click anywhere or left click outside of the selected region.
    - A green flash effect confirms that the export has started.


Adjust the selection size with the mouse wheel:
  - Hold `SHIFT` to adjust in 1px steps.
  - Hold `CTRL` to pan and zoom.

Target size presets can be edited in the Batch Window under the Batch Crop tab (Target Size Buckets).<br/>
Currently, the application needs to be restarted for the updated size presets to appear in the Crop Tool.


## Scale Tool
Right click onto the image saves it at the defined destination.

The different scaling modes define the target size based on the original image size:
- Fixed
  - Scale to exactly this size. May change aspect ratio.
- Fixed Width/Height
  - Scale to a fixed width/heigh and calculate the other side based on aspect ratio.
- Fixed Smaller/Larger Side
  - The shorter/longer side is set to the specified length. The other side is calculated based on the aspect ratio.
- Factor
  - Multiply both, width and height, by this factor.
- Pixel Count
  - Scale to a total number of pixels while preserving the aspect ratio.
- Quantized
  - Scale both sides by a factor and make them a multiple of Q. This may change the aspect ratio.
  - Closest/Wider/Taller defines in which way the size is rounded.


## Mask Tool
Edit Masks.

TBD

# Image Export
## Path Settings
When saving images, the destination path can be set in two ways:
1. Path
    - Use the template to define a dynamic path.
    - When overwriting is disabled, an increasing counter (`_001`) is appended to the filename.
    - When overwriting is enabled and the file already exists, the preview will show the path in red.
        - In this case, **files are overwritten! It will not ask for further confirmation!**
2. Dialog
    - Ask for the save location each time.

## Image Quality
Scaling and rotating are performed in a single transformation to minimize quality loss. Interpolation is only applied once.

### Interpolation
- The interpolation mode "Area" is preferred for downscaling.
- "Lanczos" is great for upscaling, but it has a slight sharpening effect. If that's undesired, you can choose "Cubic" instead.

### Formats
- PNG is a lossless format. It still supports a compression parameter, which is set to the maximum (slower saving but smaller files).
- WEBP export is done using lossless compression with maximum quality.
- JPEG is a lossy format. Quality is set to maximum and chroma subsampling is disabled.

PNG and WEBP support transparency (alpha channel).