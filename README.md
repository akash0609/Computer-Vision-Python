# Computer Vision with OpenCV

A short script covering three OpenCV basics:
1. Load, resize and display an image
2. Detect faces with a Haar cascade and draw boxes around them
3. Show a grayscale webcam feed

## Files
| File | Purpose |
|---|---|
| `OpenCV_Implementation.py` | All three examples, exported from a notebook |

## Setup
```bash
pip install opencv-python
```
You also need your own `galaxy.jpg` and `IMG_A.jpg`, and `haarcascade_frontalface_default.xml` (shipped with OpenCV in the folder given by `cv2.data.haarcascades`). A webcam is needed for the last part.

## Usage
Change the two hard-coded `os.chdir` paths, then:
```bash
python OpenCV_Implementation.py
```
Press a key to close the face detection window. Press `q` to stop the webcam feed (it checks every 2 seconds).
