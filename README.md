# COVID-19 Detection from Chest X-rays using CNN and Transfer Learning

## Overview

This project explores automated classification of chest X-ray images using Deep Learning and Computer Vision. A pretrained ResNet18 architecture is adapted using Transfer Learning to classify X-ray images into three categories:

- COVID-19
- Viral Pneumonia
- Normal

The implementation uses PyTorch and torchvision for model development, image preprocessing, and training.

## Technologies Used

- Python
- PyTorch
- Torchvision
- CNN (Convolutional Neural Networks)
- ResNet18
- Transfer Learning
- Matplotlib
- NumPy

## Model Architecture

The project uses a pretrained ResNet18 model as its feature extraction backbone.

The final fully connected layer is modified to support three output classes. The model is trained for multi-class classification using Cross Entropy Loss and the Adam optimizer.

## Image Preprocessing

The image preprocessing pipeline includes:

- Resizing images to 224 × 224 pixels.
- Image normalization.
- Horizontal flipping for data augmentation.
- Conversion of images into PyTorch tensors.

## Project Structure

```text
COVID-19-Chest-XRay-Classification/
│
├── notebooks/
│   └── Detecting_COVID19.ipynb
│
├── README.md
└── requirements.txt
```

## Dataset

The project uses a chest X-ray image dataset organized into three categories: COVID-19, Viral Pneumonia, and Normal.

The dataset is not included in this repository. Please arrange the dataset according to the directory paths expected by the notebook before execution.

## Running the Project

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd COVID-19-Chest-XRay-Classification
   ```

2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Update the dataset paths in the notebook and execute the cells.

## Disclaimer

This project is developed for educational and experimental purposes. It is not intended for clinical diagnosis or medical decision-making.
<img width="1144" height="193" alt="output" src="https://github.com/user-attachments/assets/539becf0-08dd-44b9-8983-ae47a76f7519" />

