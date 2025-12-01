YOLOv8 Object Detection with Gradio Deployment

This project implements a real-time Object Detection System using Ultralytics YOLOv8 and deploys it through a clean and interactive Gradio Web Interface.
Users can upload images and instantly receive annotated results with detected objects and bounding boxes.

📌 Features

🔥 Object detection using YOLOv8n (fast & lightweight)

🖼️ Upload any image and get real-time detection

📦 End-to-end pipeline: preprocessing → inference → annotation

🌐 Web deployment using Gradio

⚡ GPU/CPU compatible

🎯 Uses OpenCV, NumPy, and PIL for efficient image processing

🧠 Tech Stack

Python

Ultralytics YOLOv8

Gradio

OpenCV

NumPy

PIL

📂 Project Structure
├── object_detection.py
├── requirements.txt (optional)
├── README.md
└── sample_images/

🔧 Installation

Clone the repository:

git clone https://github.com/YourUsername/Object-Detection-YOLOv8.git
cd Object-Detection-YOLOv8


Install dependencies:

pip install ultralytics gradio opencv-python pillow numpy

🚀 How to Run the Project
1️⃣ Run YOLO detection (Colab / Local)
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
results = model("your_image.jpg")
results[0].show()

2️⃣ Launch the Gradio Web App
python object_detection.py


Gradio will generate a local URL:
👉 http://127.0.0.1:7860

Optional:
Use

interface.launch(share=True)


to get a public URL accessible for sharing.

📸 Output Example

Annotated image with:

Bounding boxes

Class labels

Confidence score

🧩 Code Explanation

Your core function:

def detect_objects_gradio(input_image):
    results = model(input_image)
    for r in results:
        annotated_frame = r.plot()
    return Image.fromarray(annotated_frame)


Accepts uploaded image

Runs YOLOv8 inference

Draws bounding boxes

Returns annotated image using PIL

🎯 Use Cases

Real-time object detection

Rapid prototyping

Image analysis

Demo apps for ML portfolios

Computer Vision learning

📘 Requirements

Python 3.8+

Ultralytics YOLOv8

OpenCV

Gradio

NumPy

PIL

Create a requirements.txt file:

ultralytics
gradio
opencv-python
pillow
numpy

👨‍💻 Author

Shipun Meher
Top 5% Kaggle Competitor | Data Scientist | ML & Deep Learning | Generative AI
