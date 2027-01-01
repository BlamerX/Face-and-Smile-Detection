# Face and Smile Detector

A Python and OpenCV learning project that uses Haar cascades to detect faces, smiles and eyes in images and webcam frames.

![Face detection illustration](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQXl9EqF0Dbu9oxIz9d_Fe1EAjyo1_bePQC1A&usqp=CAU)

## Examples

- [face_Detector.py](face_Detector.py): detect faces in `Data/face2.jpg`.
- [video_face_detection.py](video_face_detection.py): detect faces from a webcam.
- [smile_detection.py](smile_detection.py): detect faces and smiles from a webcam.
- [eyes_detection.py](eyes_detection.py): detect faces, smiles and eyes from a webcam.

The [Data](Data) directory contains sample images and pretrained face, smile and eye cascade XML files. The scripts convert frames to grayscale and draw rectangles around detections.

## Run locally

Requires Python and a desktop environment for OpenCV windows. The webcam examples also require a camera.

```bash
git clone https://github.com/BlamerX/Face-and-Smile-Detection.git
cd Face-and-Smile-Detection
python -m pip install opencv-python scikit-learn
```

Run a script from the repository root so its relative `Data/` paths resolve:

```bash
python face_Detector.py
# Or choose a webcam example:
python video_face_detection.py
python smile_detection.py
python eyes_detection.py
```

The still-image example waits for a key press; the webcam face example exits with Q. Detection quality depends on the input and classifiers. These scripts are experiments, not production-grade recognition.

OpenCV's pretrained classifiers: [Haar cascades](https://github.com/opencv/opencv/tree/master/data/haarcascades).
