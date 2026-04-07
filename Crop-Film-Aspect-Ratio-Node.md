# Crop Film Aspect Ratio Node

The **Crop Film Aspect Ratio** node is a utility for cropping an input image to perfectly match the aspect ratio of a specific photographic film format. This is particularly useful for ensuring your generated images have the authentic dimensions of real-world film stocks before passing them through the film emulation pipeline.

Additionally, this node outputs a `FILMFORMAT` object that can be connected to the `B&W Film Camera` node. When connected, the `B&W Film Camera` node will dynamically update its available camera and film stock options to match the selected film format.

<img width="417" height="246" alt="crop_film_aspect_ratio" src="https://github.com/user-attachments/assets/7efee5d9-b6a5-41e1-a90f-83ea3396cc49" />

## Inputs

*   **`image`**: The input image tensor that you want to crop.
*   **`film_format`**: A dropdown menu to select the target film format (e.g., `135`, `120 (6x4.5)`, `Large Format 4x5`). The aspect ratio of the selected format will dictate the crop dimensions.
*   **`orientation`**: Determines how the aspect ratio is applied to the image.
    *   `Auto`: Automatically matches the orientation (landscape or portrait) of the input image.
    *   `Landscape`: Forces a landscape (horizontal) aspect ratio.
    *   `Portrait`: Forces a portrait (vertical) aspect ratio.
*   **`shift`**: Adjusts the position of the crop window if the aspect ratios do not match. 
    *   Range: `-1.00` to `1.00` (Default: `0.00`).
    *   `0.00`: Centers the crop.
    *   Positive values (`> 0.00` to `1.00`): Shifts the crop window to the **Left** (for landscape crops) or **Top** (for portrait crops).
    *   Negative values (`-1.00` to `< 0.00`): Shifts the crop window to the **Right** (for landscape crops) or **Bottom** (for portrait crops).

## Outputs

*   **`image`**: The resulting cropped image tensor, ready for further processing or saving.
*   **`film_format`**: The selected film format data object. Connect this to the `film_format` input of the **B&W Film Camera** node to automatically synchronize the available cameras and film stocks.

## Usage Instructions

1.  Add the **Crop Film Aspect Ratio** node to your ComfyUI workflow (found under `JBNodes/Utility`).
2.  Connect your source image (e.g., from a `Load Image` or `KSampler` node) to the `image` input.
3.  Select your desired `film_format` from the dropdown menu.
4.  Choose the `orientation` (leaving it on `Auto` is recommended for most use cases).
5.  If the automatic center crop cuts off important parts of your image, adjust the `shift` slider to reframe the crop window.
6.  *(Optional but Recommended)* Connect the `film_format` output to the `film_format` input of a **B&W Film Camera** node. This ensures your camera and film stock selections are physically accurate for the chosen aspect ratio.
7.  Connect the `image` output to your next processing node (e.g., **B&W Film Camera** or **Save Image**).