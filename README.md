# Python Camera Security Scripts (Motion Detection)

Basic security-style camera script using Python and OpenCV.

Features:
- Captures frames from the default webcam
- Detects motion using frame differencing
- Draws bounding boxes around moving regions
- Saves snapshots of frames where motion is detected
- Designed as a simple starting point for computer-vision / security projects

## Usage

```bash
python motion_detector.py
```

- Press `q` to quit the preview window.

Snapshots of motion events are stored in the `captures` folder.

## Requirements

- Python 3.8+
- OpenCV for Python

Install dependencies:

```bash
pip install -r requirements.txt
```
