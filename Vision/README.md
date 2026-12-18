# vision-centroid-lib

A small library for:

- detecting objects with Ultralytics YOLO,
- finding a white contour inside each detected bounding box,
- returning centroid coordinates in millimeters.

## Features

The library provides two main interfaces:

- Functional API: `configure_detector(...)`, `has_objects(frame)`, `get_centroids_mm(frame)`
- Object-oriented API: `WhiteObjectCentroidDetector(...).has_objects(frame)` and `WhiteObjectCentroidDetector(...).get_centroids_mm(frame)`

Use `process_frame(frame)` if you also need an annotated frame.

## Project structure

```text
vision_centroid_lib/
├── vision_centroid_lib/
│   ├── __init__.py
│   └── detector.py
├── example_camera.py
├── requirements.txt
├── requirements-headless.txt
├── pyproject.toml
├── Dockerfile
└── README.md
```

## Installation without Docker

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt
pip install -e .
```

### Linux / macOS

```bash
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
pip install -e .
```

## Using the library in your code

```python
import cv2
from vision_centroid_lib import configure_detector, get_centroids_mm, has_objects

configure_detector(
    model_path="best.pt",
    camera_calibration_path="camera_calibration.npz",
    homography_path="calibration_4pt_homography.npz",
    conf_threshold=0.5,
    crop=(40, 430, 0, 640),
)

cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if not ret:
    raise RuntimeError("Failed to capture a frame")

flag = has_objects(frame)
centroids = get_centroids_mm(frame)

print(int(flag))
print(centroids)
```

## Function behavior

### 1. Checking for objects

```python
flag = detector.has_objects(frame)
print(int(flag))
```

- `0` — no objects found
- `1` — at least one object found with a computed centroid

### 2. Getting centroid coordinates

```python
centroids = detector.get_centroids_mm(frame)
```

Example result:

```python
[(123.45, 87.11), (200.02, 54.88)]
```

If no objects are found, the function returns an empty list:

```python
[]
```

## Frame caching

The library caches the most recently processed frame. If you call `has_objects(frame)` and then `get_centroids_mm(frame)` on the same `frame` object, YOLO is not run again for that frame.

For explicit control over frame processing, use:

```python
result = detector.process_frame(frame)
flag = result.found_objects
centroids = result.centroids_mm
```

This processes the frame once.

## Docker

Docker provides a reproducible environment. However, when using a standard webcam and `cv2.imshow()` on another computer, a regular `venv` with `requirements.txt` is often easier to set up.

For headless operation without a GUI, build the container:

```bash
docker build -t vision-centroid-lib .
```

Run it with:

```bash
docker run --rm -it vision-centroid-lib
```

The container uses `opencv-python-headless` for server operation without display windows.
