# 📝 Handwritten Digits Recognition using KNN

A simple and effective **handwritten digit recognition** system built using the K-Nearest Neighbour (KNN) algorithm with OpenCV.
The project uses OpenCV’s classic digits.png dataset containing 2500 handwritten digits (0–9).

## 🚀 Features

  - Recognizes handwritten digits using KNN
  - Uses OpenCV's built-in digits.png dataset
  - Simple and easy-to-follow code
  - No deep learning required
  - Can test custom digits (same size required)

## 📦 Requirements

Install required libraries:
```bash
pip install numpy
pip install opencv-python
```
## 📁 Dataset

This project uses:
```bash
digits.png → 2500 handwritten digits (50 × 50 grid)

test_digits.png → Digits to test (must match size)
```
Note: Test digit images must match the training size.

## 🧠 KNN Model Workflow

  Load digits.png
  Split into 2500 digits
  Flatten each digit
  Assign labels (0–9)
  Train KNN model
  Preprocess test_digits.png
  Predict using knn.findNearest()

## 📝 Notes

  - Use odd K values (3, 5, 7)
  - Test_digits.png must contain 50 rows
  - Flattened test digit size = training digit size
  - Predictions printed in terminal
