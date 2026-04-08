# Film Aspect Ratio Node

The **Film Aspect Ratio** node is a utility that generates an empty latent image with dimensions that perfectly match the aspect ratio of a specific photographic film format. This is ideal for starting your generation pipeline with the authentic proportions of real-world film stocks, ensuring your images have the correct physical dimensions from the very beginning.

Additionally, this node outputs a `film_format` link that can be connected to the `B&W Film Camera` node. When connected, the `B&W Film Camera` node will dynamically update its available camera and film stock options to match the selected film format.

<img width="415" height="341" alt="image" src="https://github.com/user-attachments/assets/a83b9c79-d43d-4d33-8281-7b3233fb07cd" />

## Inputs

*   **`film_format`**: A dropdown menu to select the target film format (e.g., `135`, `120 (6x4.5)`, `Large Format 4x5`). The aspect ratio of the selected format will dictate the available resolutions.
*   **`resolution`**: A dynamically populated dropdown menu that provides standard latent resolutions optimized for the selected film format's aspect ratio. 
    *   _Note that some film format resolutions are tweaked slightly to ensure the resulting latent image dimensions are divisible by 64._
*   **`swap_dimensions`**: A toggle to swap the width and height of the selected resolution. Enable this (`True`) to switch between Landscape (horizontal) and Portrait (vertical) orientations. Default is `False`.
*   **`batch_size`**: The number of latent images to generate in a single batch. 
    *   Range: `1` to `16` (Default: `1`).

## Outputs

*   **`width`**: The calculated width of the latent image in pixels.
*   **`height`**: The calculated height of the latent image in pixels.
*   **`empty_latent`**: The generated empty latent image tensor, ready to be passed into a sampling node (e.g., KSampler).
*   **`film_format`**: The selected film format data object. Connect this to the `film_format` input of the **B&W Film Camera** node to automatically synchronize the available cameras and film stocks.

## Usage Instructions

1.  Add the **Film Aspect Ratio** node to your ComfyUI workflow (found under `JBNodes/Utility`).
2.  Select your desired `film_format` from the dropdown menu.
3.  Choose a `resolution` from the dynamically updated list. These resolutions are specifically tailored to match the aspect ratio of your chosen film format.
4.  Toggle `swap_dimensions` to `True` if you want to generate a portrait-oriented image instead of a landscape one.
5.  Set your desired `batch_size` for the number of images you want to generate simultaneously.
6.  Connect the `empty_latent` output to the `latent_image` input of your **KSampler** node.
7.  *(Optional but Recommended)* Connect the `film_format` output to the `film_format` input of a **B&W Film Camera** node. This ensures your camera and film stock selections are physically accurate for the chosen aspect ratio.
8.  *(Optional)* Use the `width` and `height` outputs to drive other nodes that require explicit image dimensions, such as SDXL conditioning nodes or empty image generators.