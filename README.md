# AI-Native Computer Vision Workshop: Manufacturing Quality Control

This repository contains materials for a comprehensive 3-4 hour workshop on probabilistic object detection using YOLO for automated manufacturing quality control.

## Business Case: TechManufacturing Inc. Challenge

**Problem**: TechManufacturing Inc. faces $500K annual inspection costs and $2M in product recalls due to manual quality control limitations.

**Solution**: Implement AI-native computer vision with probabilistic YOLO for automated defect detection on circuit boards.

**Business Impact**:
- 70% reduction in inspection costs
- 90% defect detection rate
- 300% ROI within 12 months
- Scalable solution for growing production

## Workshop Content

The workshop covers:
- **Business Case**: Real-world manufacturing quality control problem
- **Theory & Context**: Object detection mechanics and AI-native probabilistic approach with YOLO
- **Industry Applications**: Manufacturing quality control and defect detection
- **Transfer Learning**: Leveraging pre-trained YOLO architectures for custom models
- **Technical Implementation**: Step-by-step guide to data collection, fine-tuning, and probabilistic inference
- **Code Explanation**: Detailed breakdown of YOLO's probabilistic logic and confidence interpretation
- **Mini-Challenge**: Competitive optimization of defect detection with business metrics

## Key Features

- **AI-Native Approach**: Uses YOLO's unified probabilistic regression for object detection
- **Probabilistic Logic**: Emphasizes confidence scores, uncertainty quantification, and Bayesian interpretation
- **Real-time Performance**: YOLO's single-pass architecture enables real-time applications
- **Transfer Learning**: Fine-tune pre-trained models for custom classes with minimal data

## AI-Native Architecture Flow
This workshop is built around the same layered system shown in `Solution architecture.png`, where the application is centered on models, context, probabilistic decisioning, human feedback, and continuous learning.

Flow:
- Data Sources & Ingestion
- Context & Preparation
- Model Intelligence Layer
- Probabilistic Decisioning
- Applications & Human Review
- Continuous Learning Loop
- Retrained Models

The platform shifts from traditional rules/APIs to an AI-native design focused on the model as the intelligence core. It combines visual inputs, sensor data, production metadata, and historical context to make adaptive, confidence-aware decisions.

## Getting Started

1. Open the [workshop.ipynb](workshop.ipynb) notebook
2. Follow the sections in order
3. Run the code cells to experiment with probabilistic object detection
4. Participate in the mini-challenge to optimize your model

## Prerequisites

- Python 3.8+
- PyTorch 1.8+
- ultralytics (YOLOv8)
- OpenCV
- Matplotlib

## Installation

```bash
pip install ultralytics opencv-python matplotlib torch torchvision
```

## Workshop Structure

- `README.md`: Workshop overview and setup instructions
- `workshop.ipynb`: Main workshop notebook with all content and code

## YOLO Probabilistic Features

- **Confidence Scores**: Probabilistic certainty for each detection
- **Class Probabilities**: Conditional probabilities for multi-class scenarios
- **Uncertainty Quantification**: Color-coded visualizations based on confidence
- **Bayesian Interpretation**: Understanding detections as probabilistic inferences

## License

This workshop is provided for educational purposes.