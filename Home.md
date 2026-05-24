# Welcome to the ComfyUI-JBNodes Wiki

## Introduction
_**ComfyUI-JBNodes**_ is a comprehensive suite of ComfyUI nodes for simulating analog black-and-white film photography and darkroom printing processes. These nodes provide physically accurate emulations of film stocks, spectral responses, filters, darkroom enlargers, film grain, and camera characteristics.

> _**Documentation is in the works; please be patient, as it takes considerable time to create high-quality documentation and examples.**_

## Features

*   **Accurate Film Emulation:** Simulates the spectral sensitivity and characteristic curves (H&D curves) of various classic black and white film stocks.
*   **Spectral Processing:** Calculates the interaction between light sources, camera lenses, optical filters, and film emulsion using spectral data.
*   **Darkroom Printing:** Emulates the process of printing a film negative onto photographic paper using a darkroom enlarger, supporting both graded and multigrade papers.
*   **Optical Filters:** Includes a wide range of standard Wratten filters for modifying contrast and tonal response.
*   **Film Grain:** Adds realistic, customizable film grain using GLSL shaders.
*   **Camera & Aspect Ratios:** Emulates camera transmission characteristics and provides tools for cropping to standard film formats (e.g., 35mm, 6x6, 4x5).

## Node Usage and Tips

### Photography Nodes

*   B&W Film Camera:
*   Film Development:
*   Darkroom
    *   Multigrade Paper Enlarger:
    *   Graded Paper Enlarger:
    *   Split Grading Enlarger:

### Specialty Nodes:

*   [Wratten Filter](https://github.com/AlbertJBurton/comfyui-jbnodes/wiki/Wratten-Filter-Node): This standalone node provides a physically accurate simulation of classic optical glass filters. Use this node to apply filters to an image that are not listed in the B&W Film Camera filter set.
*   Film Grain:

### Utility Nodes

*   [Color Test Chart Image](https://github.com/AlbertJBurton/comfyui-jbnodes/wiki/Color-Test-Chart-Image-Node):  A utility for loading reference color chart images that provides a convenient way to access standardized color test charts for evaluating and calibrating.
*   [Merge RGB Channels](https://github.com/AlbertJBurton/comfyui-jbnodes/wiki/Merge-RGB-Channels-Node): A utility for combining three separate channel images into a single full-color RGB image. 
*   [Crop Film Aspect Ratio](https://github.com/AlbertJBurton/comfyui-jbnodes/wiki/Crop-Film-Aspect-Ratio-Node): A utility for cropping an input image to perfectly match the aspect ratio of a specific photographic film format.
*   [Film Aspect Ratio](https://github.com/AlbertJBurton/comfyui-jbnodes/wiki/Film-Aspect-Ratio-Node): A utility that generates an empty latent image with dimensions that perfectly match the aspect ratio of a specific photographic film format.
*   Grayscale Image: