# Medical Image Enhancement using Deep Learning Project

This repository contains a notebook-based workflow for image contrast enhancement and super-resolution experiments using OpenCV, NumPy, Matplotlib, TensorFlow, and TensorFlow Hub.

## Project Overview

The project demonstrates two image-processing tasks:

1. Contrast enhancement using CLAHE (Contrast Limited Adaptive Histogram Equalization)
2. Super-resolution using ESRGAN via TensorFlow Hub

These techniques are applied to medical-style X-ray images to improve visual quality and inspect enhancement effects.

## Files Included

- `Contrast_&_Resolution.ipynb` – main notebook containing:
  - CLAHE-based contrast enhancement
  - histogram comparison
  - super-resolution inference with ESRGAN
  - low-resolution and high-resolution image visualization

## Requirements

Install the following dependencies before running the notebook:

```bash
pip install opencv-python matplotlib numpy tensorflow tensorflow-hub pillow requests
```

## Notebook Setup

1. Open the notebook in Jupyter or VS Code with Python support.
2. Ensure the image file is available at the expected path:
   - `/content/xray6.jpg`
3. Run the cells in order.

## Notes

- The notebook uses Google Colab-style paths such as `/content/...`.
- If you are running locally, replace those paths with your local image paths.
- TensorFlow Hub models may require internet access for downloading the ESRGAN model.

## Usage

The notebook performs the following operations:

- Loads a grayscale image
- Applies CLAHE to enhance local contrast
- Displays the original and enhanced image side by side
- Plots image histograms
- Loads an ESRGAN model from TensorFlow Hub
- Generates a super-resolution version of the input image
- Computes PSNR for evaluation

## Expected Output

You can expect:

- A contrast-enhanced image
- Histogram plots for comparison
- A higher-resolution reconstruction of the original image
- A PSNR value printed in the notebook output

## License

This project is intended for educational and experimental use.
