**🌾 Rice Leaf Disease Classification Using Deep Learning**

**📌 Project Overview**

This project focuses on detecting and classifying rice leaf diseases using Deep Learning and Convolutional Neural Networks (CNN). The main objective is to identify diseases from rice leaf images and support early disease detection to improve agricultural productivity.

The project uses image processing, data augmentation, CNN, and MobileNetV2 transfer learning to classify rice leaves into three disease categories.

**🎯 Objectives**

Perform Exploratory Data Analysis (EDA) on the rice leaf dataset.

Preprocess and visualize rice leaf images.

Apply data augmentation techniques.

Build and train a CNN classification model.

Implement MobileNetV2 using transfer learning.

Compare model performance and evaluate classification results.

Predict diseases from new rice leaf images.

**📂 Dataset Information**

The dataset contains 120 JPG images of diseased rice leaves, divided into three classes with 40 images per class.

**Disease Categories:**

Leaf Smut

Brown Spot

Bacterial Leaf Blight

**Dataset Link:** [Download Rice Leaf Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1001-RiceLeaf.zip)

**🛠️ Technologies Used**

Python

Google Colab

TensorFlow

Keras

NumPy

Pandas

Matplotlib

Seaborn

Scikit-learn

PIL (Pillow)

**⚙️ Project Workflow**

Data Collection and Loading

Exploratory Data Analysis (EDA)

Image Preprocessing and Resizing

Training, Validation, and Testing Split (60:20:20)

Data Augmentation

CNN Model Development

CNN Model Training

MobileNetV2 Transfer Learning

Model Comparison and Evaluation

Disease Prediction on Sample Images

Saving the Best Trained Model

**🧠 Models Implemented**

**Basic CNN:** A custom convolutional neural network for image classification.

**CNN with Data Augmentation:** Improves training image diversity using random transformations.

**MobileNetV2:** Uses transfer learning with pre-trained ImageNet weights.

The models are compared using validation accuracy, and the best-performing model is evaluated on the test dataset.

**📊 Evaluation Metrics**

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

Classification Report

**⭐ Conclusion**

This project demonstrates the application of Deep Learning, CNN, and transfer learning techniques for automated rice leaf disease classification. It aims to support early disease identification and contribute to smarter agricultural practices.
