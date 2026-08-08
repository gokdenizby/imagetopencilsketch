# Image to Pencil Sketch Converter

A Python script that converts standard RGB images into realistic pencil sketches using the OpenCV library. The application processes the image through grayscaling, inversion, Gaussian blurring, and pixel division to achieve a hand-drawn pencil effect.

## Features

- **Grayscale Conversion**: Converts color images to single-channel grayscale.
- **Image Inversion**: Reverses pixel values to create negative images for edge detection.
- **Gaussian Blur**: Smooths the inverted image using a $21 \times 21$ kernel to adjust line sharpness.
- **Color Dodge Effect**: Utilizes `cv2.divide` to combine the grayscale image with the inverted blurred image.
- **Image Export**: Automatically saves the converted image as `output.jpg` and displays a real-time preview.

## Requirements

- Python 3
- OpenCV

You can install OpenCV using pip:

```bash
pip install opencv-python
