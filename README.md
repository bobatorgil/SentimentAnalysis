# Image Classification Pipeline (PyTorch)

## Overview
This project provides a reproducible and configurable pipeline for image classification tasks using PyTorch.  
The goal is to build a flexible training framework that allows easy experimentation with different models, datasets, and training configurations.

---

## Task Definition
- Task: Image Classification  
- Input: Image data  
- Output: Class label  

---

## Dataset

Supports multiple formats:

### Folder Structure
```
dataset/
├── class1/
│   ├── img1.jpg
│   ├── img2.jpg
├── class2/
│   ├── img3.jpg
```

### CSV Format
- image path
- label

---

## Key Features
- Config-based training (YAML)
- Multiple model support (timm)
- Modular design
- TensorBoard logging
- Reproducible experiments

---

## Model
- ResNet
- EfficientNet
- Vision Transformer

---

## Project Structure
archs/        # models  
data/         # dataloaders  
losses/       # loss functions  
metrics/      # evaluation  
models/       # training logic  
options/      # configs  
utils/        # helpers  

---

## Installation
```
pip install -r requirements.txt
```

---

## How to Run
```
python train_imgcls.py -opt options/train/xxx.yml
```

---


