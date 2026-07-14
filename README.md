# Image-Compression
# Image Compressor Script

A simple, lightweight Python utility to compress images utilizing JPEG compression via the **Pillow** library. This script significantly reduces image file sizes while preserving optimal visual quality.

## Features
- **High-Efficiency Compression:** Leverages JPEG optimization algorithms to achieve 50%–80% file size reduction.
- **Auto-Format Handling:** Automatically converts RGBA (PNG with transparency) or Palette-based images to standard RGB for clean JPEG compliance.
- **Detailed Metrics:** Provides instant console output showing original size, compressed size, and the percentage reduction achieved.

## Prerequisites

Before running the script, make sure you have Python installed, and then install the required **Pillow** image processing library:

```bash
pip install Pillow
