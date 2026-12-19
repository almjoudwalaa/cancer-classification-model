# Lung and Colon Cancer Classification Using Deep Learning

## Project Overview

This project implements a deep learning model for the multi-class classification of lung and colon histopathological images using the ResNet50 architecture.

The objective is to explore the application of artificial intelligence and computer vision in medical image classification by distinguishing between benign tissues and different types of cancer.

## Dataset

The project uses the LC25000 Lung and Colon Cancer Histopathological Image Dataset, available on Kaggle.

The dataset contains 25,000 images distributed across five classes:

- Colon Adenocarcinoma
- Colon Benign Tissue
- Lung Adenocarcinoma
- Lung Benign Tissue
- Lung Squamous Cell Carcinoma

## Technologies and Libraries

- Python
- TensorFlow
- Keras
- ResNet50
- Scikit-learn
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Project Workflow

1. Data collection and exploration
2. Image preprocessing
3. Training, validation, and test dataset preparation
4. ResNet50-based model development
5. Model training over 30 epochs
6. Model evaluation and performance visualization

## Model Performance

The model achieved approximately **99% accuracy** on an independent test split containing 5,005 images.

| Metric | Score |
|---|---:|
| Accuracy | 99% |
| Weighted Precision | 99% |
| Weighted Recall | 99% |
| Weighted F1-Score | 99% |

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Colon Adenocarcinoma | 0.99 | 1.00 | 0.99 | 1002 |
| Colon Benign Tissue | 1.00 | 0.99 | 1.00 | 1000 |
| Lung Adenocarcinoma | 0.99 | 0.98 | 0.99 | 1002 |
| Lung Benign Tissue | 1.00 | 1.00 | 1.00 | 1000 |
| Lung Squamous Cell Carcinoma | 0.98 | 0.99 | 0.99 | 1001 |

## Repository Structure

- `cancer-classification-model.ipynb` — Data preprocessing, model development, training, and evaluation.
- `README.md` — Project documentation.

## Future Improvements

- Evaluate the model on external medical imaging datasets.
- Investigate potential data leakage between augmented images.
- Apply Grad-CAM for model interpretability.
- Explore alternative deep learning architectures.
- Develop an interactive prediction interface.

## Disclaimer

This project is intended for educational and research purposes only. The reported performance is specific to the experimental dataset and does not establish clinical reliability. The model is not intended for medical diagnosis.

## Author

**almjoudwalaa**

Computer Science Graduate | Artificial Intelligence | Deep Learning | Computer Vision
