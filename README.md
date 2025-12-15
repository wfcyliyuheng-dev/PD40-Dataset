# PD40 Dataset: A Large-Scale Plant Disease Object Detection Benchmark

## 📖 Introduction
**PD40** is a large-scale, diverse plant disease object detection dataset constructed to advance research in precision agriculture. It comprises **80,369 high-quality images** with bounding box annotations, covering **40 disease categories** across **8 major crops**.

The dataset captures diverse imaging conditions, including varying illumination, scale variations, and complex field backgrounds, making it a robust benchmark for evaluating detection models. This dataset was proposed in our paper: *Towards Smart Agriculture: A Hybrid Mamba-Transformer Vision Framework for Plant Disease Detection*.

## 📥 Download
The dataset is hosted on Baidu Netdisk.

- **File Name:** `PD40.zip`
- **Download Link:** [Baidu Netdisk (百度网盘)](https://pan.baidu.com/s/1RV46h-x4Zk2Qx8dakwlX7g?pwd=jn56)
- **Password (提取码):** `jn56`

## 📊 Dataset Statistics
The dataset is split into training, validation, and testing sets with a ratio of **70:15:15**.

| Feature | Details |
| :--- | :--- |
| **Total Images** | 80,369 |
| **Categories** | 40 Disease Classes |
| **Crops** | Strawberry, Tomato, Peanut, Rice, Potato, Rubber Tree, Wheat, Corn |
| **Annotation** | Bounding Box (Object Detection) |

### 🌾 Category Details
The dataset covers the following crops and diseases:

| Crop | Image Count | Disease Categories |
| :--- | :--- | :--- |
| **Tomato** | 20,534 | Early Blight, Septoria Spot, Bacterial Spot, Late Blight, Mold, Mosaic Virus, Spider Mites, Target Spot, Yellow Virus, Healthy |
| **Rice** | 13,253 | Blast, Blight, Brown Spot |
| **Corn** | 10,000 | Common Rust, Gray Leaf Spot, Northern Leaf Blight, Healthy |
| **Rubber Tree** | 9,765 | Yellow Spot, Powdery Mildew |
| **Peanut** | 7,363 | Early Leaf Spot, Early Rust, Late Leaf Spot, Nutrition Deficiency, Rust, Healthy |
| **Wheat** | 7,356 | Brown Rust, Smut, Yellow Rust, Stem Rust, Healthy |
| **Potato** | 7,172 | Early Blight, Late Blight, Healthy |
| **Strawberry** | 4,926 | Angular Leafspot, Anthracnose Fruit Rot, Blossom Blight, Gray Mold, Leaf Spot, Powdery Mildew (Fruit/Leaf) |

## 📁 Directory Structure
The dataset follows a standard object detection format. After unzipping, the structure is organized as follows:

```text
PD40/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── classes.txt  # Contains the 40 disease category names
