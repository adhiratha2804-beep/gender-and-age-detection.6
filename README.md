# gender-and-age-detection.6

Age and Gender Detection using OpenCV (DNN)

This project performs real-time face detection, age estimation, and gender classification using a webcam and pre-trained deep learning models with OpenCV’s DNN module.

📸 Demo

The application captures video from your webcam, detects faces, and displays the predicted gender and age range on each detected face.

🚀 Features

Real-time face detection

Gender classification (Male / Female)

Age range estimation

Webcam-based live inference

Uses OpenCV DNN (no deep learning framework required at runtime)

🧠 Models Used

Face Detection: ResNet SSD (Caffe model)

Age Prediction: Pre-trained Caffe age model

Gender Prediction: Pre-trained Caffe gender model

📁 Project Structure
.
├── age_deploy.prototxt
├── age_net.caffemodel
├── gender_deploy.prototxt
├── gender_net.caffemodel
├── deploy.prototxt
├── res10_300x300_ssd_iter_140000.caffemodel
├── main.py
└── README.md

🛠️ Requirements

Python 3.7+

OpenCV

NumPy

Install dependencies:

pip install opencv-python numpy
