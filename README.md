# 🍊 Orange Post-Harvest Quality & Spoilage Detection Pipeline

An end-to-end, dual-stage computer vision system engineered for edge-AI deployment and automated post-harvest citrus quality assessment. Built with a focus on first-principles reasoning, this repository combines a lightweight classical baseline for ultra-low-power microcontrollers with a fine-tuned MobileNetV3-Small deep learning model achieving high defect recall, complemented by a custom relative intensity segmentation engine for precise spoilage surface-area quantification.

---

## 🌟 Key Highlights & Architecture


┌──> Approach 1: Classical CV (HSV + Random Forest) ──> Ultra-fast Edge Inference
Input Image ──> Preprocessing ─┤
└──> Approach 2: MobileNetV3-Small (Fine-Tuned)    ──> High-Recall Defect Classifier
│
└──> Task 4: Custom Relative Intensity Segmentation Engine


* **Dual-Stage Architecture:**
  * **Approach 1 (Classical Baseline):** HSV Color Histograms extracted and classified via Random Forest for resource-constrained microcontrollers.
  * **Approach 2 (Deep Learning):** Fine-tuned **MobileNetV3-Small** architecture targeting 100% recall on defective classes to eliminate post-harvest decay false-negatives.
* **Custom Relative Intensity Segmentation Engine:**
  * Overcomes global Otsu thresholding artifacts on curved citrus geometry by applying adaptive thresholding ($\mu_{\text{brightness}} - 1.2 \cdot \sigma$).
  * Accurately isolates infected fruit regions and computes exact surface spoilage percentage ($Ratio_{spoilage} = \frac{Pixels_{defective}}{Pixels_{fruit}} \times 100$).

---

## 📊 Performance Summary

| Approach | Architecture / Algorithm | Primary Metric | Focus | Target Deployment |
| :--- | :--- | :--- | :--- | :--- |
| **Approach 1** | HSV Histograms + Random Forest | Accuracy & Speed | Lightweight Baseline | Microcontrollers (e.g., ESP32 / Raspberry Pi Pico) |
| **Approach 2** | Fine-Tuned MobileNetV3-Small | High Recall (Defects) | Quality Assurance | Edge Devices (e.g., Jetson Nano / Raspberry Pi 4) |

---

## 🖼️ Visual Results & Segmentation Output

### Segmentation & Surface Spoilage Quantification Engine
The custom segmentation engine quantifies surface decay across different citrus defect types:

| Defect Class | Qualitative & Quantitative Output |
| :--- | :--- |
| **Fresh Orange** | ![Fresh Orange](assets/spoilage_result_fresh_orange.png) |
| **Black Spotted** | ![Black Spotted Orange](assets/spoilage_result_blackspotted_orange.png) |
| **Cankered** | ![Cankered Orange](assets/spoilage_result_cankered_orange.png) |
| **Green Defect** | ![Green Orange](assets/spoilage_result_green_orange.png) |
| **Rotten** | ![Rotten Orange](assets/spoilage_result_rotten_orange.png) |

---

## 📁 Repository Structure

```text
orange-spoilage-detection/
├── assets/                                  # Pipeline visualizations and segmentation outputs
│   ├── spoilage_result_fresh_orange.png
│   ├── spoilage_result_blackspotted_orange.png
│   ├── spoilage_result_cankered_orange.png
│   ├── spoilage_result_green_orange.png
│   ├── spoilage_result_rotten_orange.png
│   ├── approach1_confusion_matrix.png
│   └── approach2_confusion_matrix.png
├── models/                                  # Trained PyTorch model weights
│   └── mobilenetv3_orange_model.pth
├── notebooks/                               # End-to-end processing and training notebook
│   └── Orange_Quality_Assessment_Pipeline.ipynb
├── README.md                                # Project documentation
└── requirements.txt                         # System dependencies