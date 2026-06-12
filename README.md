# Bone Age Prediction using CNN

## Overview
This project predicts pediatric bone age from hand X-ray images using a custom Convolutional Neural Network (CNN).

## Dataset
RSNA Pediatric Bone Age Dataset

- Total dataset size: 12,611 X-ray images
- Training subset used: 5,000 images
- Image size: 224 × 224 grayscale

## Model
Custom CNN architecture with:

- Convolution Layers
- Batch Normalization
- Max Pooling
- Dropout
- Global Average Pooling
- Dense Layers

Gender metadata was incorporated as an additional input feature.

## Results

- MAE: 13.53 months
- RMSE: 18.69 months
- MAPE: 13.56%
- R² Score: 0.786

## Technologies

- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Future Improvements

- Transfer Learning (ResNet/EfficientNet)
- Grad-CAM Explainability
- Ensemble Models
