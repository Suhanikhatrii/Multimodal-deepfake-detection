# Multimodal Deepfake Detection using Deep Learning and Explainable AI

## Overview

This project presents a multimodal deepfake detection system that analyzes visual and audio information to identify manipulated video content. The system combines deep learning-based visual and audio features and uses Explainable AI techniques to improve the interpretability of the predictions.

## Objectives

- Detect manipulated/deepfake video content.
- Extract meaningful visual features from video frames.
- Extract audio features using Mel-Frequency Cepstral Coefficients (MFCC).
- Combine visual and audio information using multimodal fusion.
- Provide interpretable predictions using Explainable AI.

## Methodology

### Visual Pipeline

Video frames are extracted and processed using a ResNet-18 based deep learning model to obtain spatial features.

### Audio Pipeline

Audio is extracted from the video and MFCC features are generated. A 1D Convolutional Neural Network (CNN) is used for audio feature learning.

### Multimodal Fusion

Visual and audio features are combined to perform the final deepfake classification.

### Explainable AI

Grad-CAM and audio saliency techniques are used to understand which parts of the input contribute to the model's prediction.

## Technologies Used

- Python
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Scikit-learn
- Librosa
- CNN
- ResNet-18
- MFCC
- Grad-CAM

## Dataset

The project uses the Celeb-DF v2 deepfake dataset.

> Dataset files are not included in this repository due to their size and licensing considerations.

## Performance

The developed system achieved approximately 83% classification accuracy during evaluation.

## Project Structure

```text
Multimodal-Deepfake-Detection/
│
├── multimodal_deepfake_detection.ipynb
├── README.md
└── requirements.txt
```
