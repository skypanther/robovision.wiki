Robovision's core provides functions for image acquisition, adjustment, and overlays.

## Basics

### Acquisition

`rv.get_video_stream` &mdash; returns a VideoStream instance that you can use to access live streaming video from a web cam, IP camera, Raspberry Pi camera, or Jetson development board embedded camera.

### Resizing

`rv.resize` &mdash; Resize an image proportionally (preserves aspect ratio).

`rv.resize_raw` &mdash; Resize an image without regard to aspect ratio.

### Adjustment

`rv.adjust_brightness` &mdash; Increase/decrease image brightness.

`rv.adjust_contrast` &mdash; Increase/decrease image Increase/decrease image brightness.

`rv.adjust_brightness_contrast` &mdash; Increase/decrease both image brightness and contrast.

`rv.equalize` &mdash; Performs the CLAHE equalization function on an image to adjust/improve contrast.

### Analysis

`rv.detect_edges` &mdash; Create an edge-detected version of an image using the Canny algorithm.

### Flattening

`rv.load_camera_params` &mdash; Loads camera/lens parameters (determined by auto_calibrate.py) for use for flatten() operations.

`rv.flatten` &mdash; Removes camera/lens distortions based on the parameters determined with auto_calibrate.py.


## Overlays

`rv.draw_arrow` &mdash; Draw an arrow pointing in any of the four cardinal directions.

`rv.draw_border` &mdash; Draw a colored border around the outside edges of the image.

`rv.draw_crosshairs` &mdash; Draw crosshairs centered on the image.

`rv.draw_text` &mdash; Draw short bits of text on the image.



