# Weeks 1–3 Image Lab

## Important image note

The current `images/original.jpg` in this working copy is a **generated test image** used to verify the Python pipeline. The assignment requires a new photograph taken by the student. Before submission, replace this file with your own unchanged photograph containing:

- Everyday objects with visible colors, shapes, and edges.
- A handwritten card reading **“HCCGI Image Lab”** and your initials.
- No people or sensitive information.
- The photograph saved unchanged as `images/original.jpg`.

Do not submit the generated test image as your own photograph.

## Task 1 — Image data

The current test image is `1448 × 1086` pixels.

- Width: **1448**
- Height: **1086**
- Channels: **3**
- NumPy shape when loaded with OpenCV: **[1086, 1448, 3]**
- Pixel count: **1,572,528**
- Estimated data size at 8 bits per channel: **4,717,584 bytes**
- Loaded color order: **BGR**

### Dimension explanation

The width is the number of horizontal pixels and the height is the number of vertical pixels. Because this is a 3-channel color image, the NumPy shape is `[height, width, channels]`. OpenCV's `cv2.imread()` loads color images in BGR order rather than RGB.

The estimated data size is calculated as:

`width × height × 3 channels × 1 byte per channel`

This is the raw 8-bit pixel data estimate and does not represent the compressed JPEG file size.

## Task 2 — Color and resolution

`outputs/pixel_views.png` contains:

1. Original image
2. Red channel
3. Green channel
4. Blue channel
5. Grayscale image
6. Half-resolution image

The half-resolution dimensions are:

- Original: **1448 × 1086**
- Downsampled: **724 × 543**

### Observations

One detail lost during downsampling is fine texture/small features because fewer pixels are available to represent the scene.

The channel images differ because each channel records the intensity of only one color component. For example, objects containing strong red contribute brighter values in the red-channel image, while objects with less red appear darker.

## Task 3 — Adjustments

`outputs/adjustments.png` contains grayscale, brighter, higher-contrast, and thresholded results.

Settings:

- Brightness delta: **+40**
- Contrast factor: **1.5**
- Threshold: **127**

Brightness is applied by adding 40 to grayscale pixels and clipping the result to `[0, 255]`.

Contrast is applied by multiplying grayscale pixel values by 1.5 and clipping the result to `[0, 255]`.

For thresholding, pixels **greater than 127** become white (`255`). Pixels **less than or equal to 127** become black (`0`).

## Task 4 — Blur and Sobel edges

`outputs/blur_and_edges.png` contains:

1. Original grayscale
2. Mean-blurred grayscale
3. Sobel edges from original grayscale
4. Sobel edges from blurred grayscale

Mean-blur kernel:

- **5 × 5**

The blur averages neighboring pixels, reducing fine detail and small variations. A visible strong boundary, such as the edge of the handwritten card, book, mug, or Rubik's cube, produces a strong Sobel response. After blurring, weaker/finer edges become less distinct while larger boundaries remain visible.

## Setup

Use Python 3.10+.

Create and activate a virtual environment if desired:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Exact run command

From the repository root:

```bash
python3 weeks01-03_image_lab.py
```

The script does not open a GUI. It reads:

```text
images/original.jpg
```

and creates:

```text
outputs/pixel_views.png
outputs/adjustments.png
outputs/blur_and_edges.png
```

## Repository structure

```text
.
├── images/
│   └── original.jpg
├── outputs/
│   ├── pixel_views.png
│   ├── adjustments.png
│   └── blur_and_edges.png
├── weeks01-03_image_lab.py
├── requirements.txt
└── README.md
```

## Reproducibility and observations

The pipeline uses only Python, OpenCV, NumPy, and Matplotlib. No pretrained models or online image-processing services are used.

The main visual observations are that color channels isolate different color information, downsampling removes fine spatial detail, brightness shifts intensity while clipping extreme values, contrast expands pixel differences, thresholding converts the grayscale image into a binary representation, and mean blur suppresses fine detail before edge detection.

## External sources

- OpenCV Python documentation: https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html
- NumPy documentation: https://numpy.org/doc/
- Matplotlib documentation: https://matplotlib.org/stable/
