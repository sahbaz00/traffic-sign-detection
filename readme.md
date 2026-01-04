🚦 Traffic Sign & Light Detection System
📖 Project Overview
Traffic signs convey vital information to drivers, ensuring safety and order on the roads. However, their effectiveness is often compromised by real-world variables. This project leverages Deep Learning and Computer Vision to build an object detection model capable of identifying and locating specific traffic signals under varying conditions.

The Challenge
Traffic sign visibility is often hindered by:
Lighting Conditions: Low light, glare, or shadows.
Obstructions: Foliage, other vehicles, or weather elements.
Angles: Non-standard viewing angles affecting recognition.

The Solution
By training an object detection model, we aim to teach the system to classify and locate signs (specifically Stop Signs and Traffic Lights) in images. This improves the robustness and reliability required for real-world applications such as Autonomous Driving assistance.

📊 Dataset
This project utilizes a focused dataset designed to test detection capabilities across different environments. The data includes images taken from various angles and lighting conditions to challenge the model.

Total Images: 12
Classes:
🛑 Stop Signs: 6 Images
🚥 Traffic Lights: 6 Images
Note: While small, this dataset serves as a proof-of-concept for the mechanics of training object detection networks on custom data.

🛠️ Technologies Used
Python: The core programming language.
Computer Vision: (e.g., OpenCV, PIL) for image processing.
Deep Learning Framework: (e.g., PyTorch, TensorFlow, or a specific library like ultralytics for YOLO - Edit based on your specific code).
Data Visualization: Matplotlib/Seaborn for visualizing detection results.

🚀 Key Features
Object Classification: Distinguishes between Stop Signs and Traffic Lights.
Localization: Draws bounding boxes around the detected objects.
Robustness Testing: Evaluates performance on images with varying lighting and angles.