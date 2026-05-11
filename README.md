# Facial Emotion Recognition for Autism Support
### Machine Learning Project using CNN and Computer Vision

## Overview
A deep learning model for real-time facial emotion classification, designed to assist individuals with Autism Spectrum Disorder (ASD) in social interaction by providing automated emotion recognition.

## Key Features
- Real-time facial emotion detection using webcam input
- CNN-based deep learning architecture
- Classifies 7 core emotions: Happy, Sad, Angry, Surprised, Fearful, Disgusted, Neutral
- Designed with ASD support use-case in mind

## Technologies Used
`Python` `TensorFlow` `Keras` `OpenCV` `CNN` `Computer Vision` `NumPy` `Matplotlib`

## Model Architecture
- Input: 48x48 grayscale face images
- Convolutional layers with ReLU activation
- MaxPooling and Dropout layers for regularisation
- Fully connected output layer (7 classes, Softmax)

## How to Run
```bash
git clone https://github.com/yourusername/facial-emotion-recognition
cd facial-emotion-recognition
pip install -r requirements.txt
python src/predict.py --webcam
```

## Results
The model achieved strong classification accuracy on the FER-2013 dataset. See the full evaluation in the notebooks/ folder.
--- End of README ---

