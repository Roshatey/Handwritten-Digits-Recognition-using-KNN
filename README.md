Handwritten Digits Recognition using KNN

This project demonstrates a simple and effective approach to recognize handwritten digits using the K-Nearest Neighbour (KNN) algorithm with OpenCV.

The system is trained using the classic digits.png dataset provided by OpenCV, which contains 2500 handwritten digits (0–9).
Each digit is processed, flattened, and then passed to the KNN classifier for training and testing.

🚀 Features

Recognizes handwritten digits using KNN

Uses OpenCV's built-in digits.png dataset

Simple and easy to follow code

No deep learning required

Works in real-time for testing custom digits (with same image size)

📦 Requirements

Install the required Python packages:

pip install numpy
pip install opencv-python

📁 Dataset

This project uses two images:

digits.png → Contains 2500 handwritten digits (50 rows × 50 columns)

test_digits.png → Contains digits to be tested (must be same size)

Note:
The test digit images must match the size of training digits.

🧠 KNN Model Workflow

Load the digits image (digits.png)

Split the dataset into 2500 individual digits

Flatten each digit into a single vector

Assign labels (0–9) using np.repeat

Train KNN classifier using cv2.ml.KNearest_create()


📝 Notes

K value should be an odd number (e.g., 3, 5, 7)

test_digits.png should have 50 rows (same as training rows)

Flattened input size must match training input size

Test on test_digits.png

Print predicted results
