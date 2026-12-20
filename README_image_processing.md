# Basic Image Processing using OpenCV

Loads a colour image and performs basic image processing with **OpenCV**: grayscale conversion, Gaussian blur and Canny edge detection. The results are shown side by side with Matplotlib. Built in Python for Google Colab.

## What it does

```
Colour image --> Grayscale --> Gaussian Blur --> Canny Edge Detection
```

1. Upload a colour image (jpg or png).
2. Convert it to grayscale.
3. Apply Gaussian blur to remove noise.
4. Detect edges with the Canny algorithm.
5. Show the four images and save the results.

## Run on Google Colab

1. Open [colab.research.google.com](https://colab.research.google.com) and create a new notebook.
2. Paste the full content of `image_processing.py` into a cell and run it.
3. Click **Choose Files** and upload a colour image.
4. The four results appear, and `result.png` is downloaded.

OpenCV, Matplotlib and NumPy are already available in Colab.

## Run on your computer

```bash
pip install opencv-python matplotlib
```

The code uses `google.colab` for upload and download. To run it locally, make these changes in `image_processing.py`:

- Delete the line `from google.colab import files`.
- Replace the upload lines with `file_name = "your_image.jpg"`.
- Delete the `files.download(...)` line.

## Settings you can change

| Setting | Where | Effect |
|---|---|---|
| `(5, 5)` | `cv2.GaussianBlur` | Bigger odd numbers such as `(9, 9)` give more blur |
| `50, 150` | `cv2.Canny` | Higher values such as `100, 200` give fewer edges |

## Output

| File | Description |
|---|---|
| `gray.jpg` | Grayscale image |
| `blur.jpg` | Blurred image |
| `edges.jpg` | Edge detection result |
| `result.png` | All four images together |

## Project files

| File | Description |
|---|---|
| `image_processing.py` | Main program |
| `README.md` | This file |
| `Image_Processing_Project_Report.pdf` | Project report |

## Limitations

- Canny thresholds may need changing for different images.
- It finds edges but does not recognise objects.
- Processes one image at a time.

## Future scope

Sliders for settings, more operations (resize, rotate, thresholding), face detection, webcam video.

## Author

Kalaiyarasu, B.Tech AI & Data Science (First Year), KIT, Coimbatore.
