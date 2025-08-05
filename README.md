


# 🤖 FaceFade: Real-Time Face Blurring with YOLOv8
BlurGuard is an advanced Python tool capable of deterministically detecting and obfuscating faces in the real-time video stream through the YOLOv8 face detection model integrated with OpenCV. It is a tool that offers enhanced security and privacy by permitting real-time face detection and safeguarding user privacy through Gaussian blurring dynamically. 

## 🔧 Фeatures
- Real-time detection of faces using `yolov8n-face-lindevs.pt`
- Selective blurring of faces using Gaussian filter
- Webcam video stream processing and real-time face detection
- Exits on `q` key press

## 📦 Requirements
- Python 3.8 and above
- OpenCV
- Ultralytics YOLO

```bash
pip install opencv-python ultralytics
```


## 🧠 How It Works
- Computer  vision based face detection using YOLOv8 model to retrieve the face bounding boxes and blurring the specific portions of the frame in real-time using cv2 blur.

## 📸 Output
Filling in a real stream while blurring faces and anonymizing users for security. Does not keep any data by default. 


- You can interchange `cv2.blur()` with `cv2.pixelate()` or `cv2.GaussianBlur()` for different outcomes.





