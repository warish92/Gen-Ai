# 🌿 Agri-YOLO: Real-Time Crop Diagnostics & Explainable AI

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/Ultralytics-YOLOv8%20|%20YOLOv10%20|%20YOLO11-orange)
![Gradio](https://img.shields.io/badge/UI-Gradio-lightgrey)

## 📌 Project Overview
**Agri-YOLO** is a comprehensive deep learning project designed to automate the detection of crop diseases and pest infestations using edge-friendly object detection models. 

This repository contains a comparative study of four different YOLO architectures (**YOLOv8n, YOLOv8s, YOLOv10n, and YOLO11n**) trained on the CADI (Cashew Disease Identification) dataset. We successfully solved the "Scale Variance" problem in agriculture (e.g., a tiny insect vs. a large disease patch) and integrated **Explainable AI (Grad-CAM)** to ensure diagnostic trustworthiness.

## ✨ Key Features
* 📊 **Multi-Architecture Comparison:** Evaluated 4 YOLO models for the best Speed vs. Accuracy trade-off.
* 🏆 **Optimized for Edge:** The winning model (**YOLOv8s**) achieves **54.11% mAP** with an ultra-fast inference time of just **8.2 ms**.
* 🧠 **Explainable AI (XAI):** Integrated Grad-CAM heatmaps to visually validate that the model focuses on actual biological anomalies (necrotic spots) rather than background noise.
* 💻 **Interactive Web UI:** A complete end-to-end Gradio application providing Detection → Diagnosis → Treatment recommendations in real-time.

---

## 📂 Dataset
The models were trained on the **CADI-AI Dataset**, which consists of 9,500 high-resolution annotated images divided into three primary classes:
1. `Abiotic Stress` (Nutrient deficiency/Environmental damage)
2. `Disease` (Fungal/Bacterial infections)
3. `Insect` (Pest infestations)
* **Split:** 70% Training | 20% Validation | 10% Testing
* **Augmentations Used:** Mosaic, MixUp, HSV Scaling.

---

## 📈 Results & Performance

| Architecture | mAP@50 | Precision | Recall | Inference Time |
| :--- | :--- | :--- | :--- | :--- |
| **YOLOv8s (WINNER) 🏆** | **54.11%** | **61.56%** | **40.82%** | **8.2 ms** |
| YOLOv8n (Baseline) | 50.38% | 58.20% | 38.50% | 2.1 ms |
| YOLO11n | 47.75% | 56.10% | 37.10% | 2.8 ms |
| YOLOv10n | 41.41% | 54.20% | 35.80% | 2.5 ms |

> **Why YOLOv8s?** Deeper feature maps and Spatial Pyramid Pooling (SPPF) allowed YOLOv8s to retain enough spatial information to overcome challenging conditions like overlapping leaves (occlusion) and tiny insects.

---

## 🚀 How to Run the Project Locally

### 1. Clone the Repository

pip install -r requirements.txt
# OR install manually:
pip install gradio ultralytics opencv-python-headless numpy 

python app.py
```bash
git clone [https://github.com/YOUR_USERNAME/Agri-YOLO.git](https://github.com/YOUR_USERNAME/Agri-YOLO.git)
cd Agri-YOLO
