# Color Test Chart Image Node

The **Color Test Chart Image** node is a utility for loading reference color chart images bundled with the ComfyUI-JBNodes package. It provides a convenient way to access standardized color test charts for evaluating and calibrating film emulation workflows.

This node is particularly useful for comparing the effects of different film stocks, filters, and development processes on a known, repeatable color reference. By feeding a color chart through your pipeline, you can make objective assessments of how each node transforms color and tonal values.

![Color Test Chart Image Node](https://github.com/user-attachments/assets/d0a99363-6dd1-4ac9-a59b-e2ef0fa3c5de)

## Inputs

*   **`image`**: A dropdown menu containing all color chart images found in the `comfyui-jbnodes/images` directory. Only files whose names begin with `color_chart` and have valid image extensions (`.png`, `.jpg`, `.jpeg`, `.webp`) are listed.

## Outputs

*   **`image`**: The selected color chart image as an image tensor, ready for further processing or previewing.

## Bundled Color Charts

The following color chart images are included with the default installation:

| File | Resolution |
|---|---|
| `color_chart_512.png` | 512 x 512 |
| `color_chart_768.png` | 768 x 768 |
| `color_chart_1024.png` | 1024 x 1024 |

You can add your own color chart images to the `ComfyUI/custom_nodes/comfyui-jbnodes/images/` directory at any time. Any image file with `color_chart` in its name will automatically appear in the node's dropdown menu on the next ComfyUI restart.

## Usage Instructions

1.  Add the **Color Test Chart Image** node to your ComfyUI workflow (found under `JBNodes/Utility`).
2.  Select the desired color chart resolution from the `image` dropdown menu.
3.  Connect the `image` output to your processing pipeline (e.g., a **B&W Film Camera** node or a **Wratten Filter** node).
4.  Run the workflow. The node will display a preview of the selected chart in the ComfyUI interface.
