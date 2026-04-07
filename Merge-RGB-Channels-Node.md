# Merge RGB Channels Node

The **Merge RGB Channels** node is a utility for combining three separate channel images into a single full-color RGB image. It does this by using the red image as the red channel, the green image as the green channel, and the blue image as the blue channel, then stacking them. 

<img width="1024" height="572" alt="recombine" src="https://github.com/user-attachments/assets/ad86106b-f2f6-4db2-a0e3-b9d8416a4327" />

This node is particularly useful for workflows involving trichromy (creating color images from three black-and-white exposures taken through red, green, and blue filters), color reconstruction, or creative channel swapping and manipulation.

<img width="357" height="208" alt="image" src="https://github.com/user-attachments/assets/a53b91de-ac9c-4393-950c-bd1d31b60432" />

## Inputs

*   **`red`**: The input image that will supply the **Red** channel for the final merged image.
*   **`green`**: The input image that will supply the **Green** channel for the final merged image.
*   **`blue`**: The input image that will supply the **Blue** channel for the final merged image.
*   **`normalize`**: A toggle to normalize the resulting merged image. When set to `True`, the node scales the pixel values so that the brightest pixel in the image becomes pure white (1.0). This is useful for correcting dark or underexposed composites. Default is `False`.

## Outputs

*   **`image`**: The final, merged RGB image tensor, ready for further processing, previewing, or saving.

## Usage Instructions

1.  Add the **Merge RGB Channels** node to your ComfyUI workflow (found under `JBNodes/Utility`).
2.  Connect your source image for the red channel to the `red` input. *(Note: Even if the input is a grayscale image, the node will extract its first channel to use as the red data).*
3.  Connect your source image for the green channel to the `green` input.
4.  Connect your source image for the blue channel to the `blue` input.
5.  *(Optional)* If your resulting image appears too dark and you want to stretch the contrast to its maximum, set the `normalize` toggle to `True`.
6.  Connect the `image` output to a **Save Image** or **Preview Image** node to view your reconstructed color composite.