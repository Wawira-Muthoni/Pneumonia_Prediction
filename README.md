🩺 Pneumonia Detection from Chest X-Rays
📘 Overview

This project applies deep learning (CNN) to classify chest X-ray images as Pneumonia or Normal.
The goal is to assist medical professionals in early and accurate detection of pneumonia from radiographic scans using automated image analysis.

🎯 Objectives

Build a Convolutional Neural Network (CNN) for binary image classification.

Apply data preprocessing and augmentation to enhance model generalization.

Evaluate model performance using metrics like accuracy, precision, recall, and F1-score.

Visualize model predictions and performance through confusion matrix and learning curves.

🧠 Dataset

The dataset used is the Chest X-Ray Images (Pneumonia) dataset available on Kaggle
.
It contains:

Train Set: 5,216 images

Test Set: 624 images

Classes: Pneumonia and Normal

⚙️ Technologies Used

Python

TensorFlow / Keras

NumPy, Pandas

Matplotlib, Seaborn

OpenCV (for image processing)

🧩 Model Architecture

Convolutional Layers for feature extraction

MaxPooling Layers to reduce spatial dimensions

Dropout Layers to prevent overfitting

Dense Layers for classification

Sigmoid Activation for binary output

📈 Results

Training Accuracy: ~58%

Validation Accuracy: ~66%

Test Accuracy: ~64%

The model successfully distinguishes between pneumonia-affected and normal chest X-rays with high accuracy.

📊 Evaluation Metrics
Metric	Description
Accuracy	Overall correctness of predictions
Precision	Ratio of true pneumonia predictions among all pneumonia predictions
Recall (Sensitivity)	Ratio of correctly predicted pneumonia cases among all actual pneumonia cases
F1-Score	Harmonic mean of precision and recall
🧩 Visualizations

Training vs Validation Accuracy/Loss curves

Confusion Matrix

Sample Predictions with True Labels

🚀 How to Run

Clone the repository:

git clone https://github.com/Wawira-Muthoni/Pneumonia-Prediction.git
cd Pneumonia-Pretection


Install dependencies:

pip install -r requirements.txt


Run the notebook:

jupyter notebook Pneumonia_Detection.ipynb


To train the model:

Upload the dataset to the specified directory.

Run all cells in order.

💡 Future Improvements

Deploy as a web-based diagnostic app using Flask or Streamlit.

Integrate Grad-CAM visualization to explain model decisions.

Experiment with transfer learning (VGG16, ResNet) for improved performance.

👩‍💻 Author

Christine Wawira
📧 christineewawira@gmail.com

🔗 LinkedIn
 | GitHub
