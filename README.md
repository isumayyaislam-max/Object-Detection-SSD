# Object-Detection-SSD
### Real-Time Multi-Source Object Detection System

This project is a high-performance computer vision application that implements real-time object detection across multi-source visual streams. Leveraging a pre-trained SSD (Single Shot MultiBox Detector) MobileNet V3 framework integrated with OpenCV, the system is optimized to track, identify, and draw boundary metrics around pedestrians, vehicles, and custom objects with minimal latency.

---

##  Key Features

* **Multi-Source Inputs:** Seamlessly processes and switches between real-time webcams, static imagery pipelines, and recorded video files.
* **SSD MobileNet V3 Framework:** Integrates deep learning architectures optimized for high-speed tracking and reliable inference detection.
* **Optimized Data Streams:** Developed clean data ingestion pipelines to feed visual frames smoothly into the machine learning layer.
* **Real-Time Visual Overlays:** Utilizes OpenCV architectures to calculate bounding boxes, apply target classifications, and render live visual tracking indicators.

---

##  Tech Stack

* **Core Language:** Python (ES6+ Data Structures)
* **Computer Vision Frameworks:** OpenCV, Single Shot MultiBox Detector (SSD) MobileNet V3
* **Data & Models:** Pre-trained COCO Weights (`frozen_inference_graph.pb`), Object Label Datasets (`labels.txt`)
* **Environment:** Jupyter Notebooks (`.ipynb`)

---

##  Project Structure & Setup

```bash
# 1. Clone the repository
git clone [https://github.com/isumayyaislam-max/Object-Detection-SSD.git](https://github.com/isumayyaislam-max/Object-Detection-SSD.git)

# 2. Navigate to the project directory
cd Object-Detection-SSD

# 3. Open the workspace in Jupyter Notebook
jupyter notebook
