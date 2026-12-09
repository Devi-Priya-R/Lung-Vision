🫁 LungVision AI – Lung Cancer Detection with CNN and Transfer Learning

An AI based medical image classification project using Convolutional Neural Networks (CNN) and Transfer Learning to classify lung CT scan images into three classes: Normal, Benign and Malignant.
The project also includes Grad-CAM to visualize regions influencing the model predictions and an interactive interface using Gradio.

📌 Project Summary

An example of using deep learning for medical image analysis is LungVision AI. It takes the images of lung CT scan and predicts the corresponding category using different CNN architectures and pretrained models.
The system is designed to allow the inspection of model predictions through visual explanations and an interactive web interface.

🎯 Goals

*Develop a deep learning model to classify lung CT images.
*Classify images into Normal, Benign and Malignant.
*Develop and test custom CNN and transfer learning models.
*Use standard classification metrics to evaluate model performance.
*Visual Grad-CAM for model predictions.
*Create an interactive app using Gradio.

📊 Data set

Dataset: IQ-OTH/NCCD Lung Cancer Imaging Dataset
Source: Kaggle (via KaggleHub)
The data set includes approximately 2,000 CT scan images and is divided into three classes:
*Normal
*Benign
*Malignant 
Preprocessing of images:
*The image is resized to 224 × 224 pixels.
*The images are converted into three channels.
*Pixel values are normalized to the range 0-1 .
*We use SHA-256 hashing to detect duplicate images.
*The data is split into training, validation and testing sets using stratified split.

🧠 Models Used 

The project studies the following deep-learning architectures:
*Custom CNN 
*MobileNet V2
*EfficientNetB0
*ResNet 50
*Densnet121
*Xception 

We employ transfer learning to exploit the pretrained image features, and add a custom classification head for the three target classes.

🔍 Explainable AI – Grad-CAM 

We have implemented Grad-CAM (Gradient-weighted Class Activation Mapping) which generates heat maps of regions of an image that have influenced the model’s prediction.
This gives a visual explanation of a model's behavior, and makes its predictions easier to look at.

⚙️ Technologies Used

*Python
*TensorFlow
*Keras
*NumPy
*Pandas
*Matplotlib
*Scikit-learn
*Gradio
*Grad-CAM
*Google Colab

📈 Model Performance

Model Type: ResNet50

Test Accuracy       90.75%
Macro F1 score      0.8007
Normal Recall       0.9180
Benign Recall       0.4375
Malignant Recall    0.9878

🖥️ Application Features

*Upload lung CT scans.
*Pick a Deep Learning model.
*Generate a prediction for an uploaded lung CT scan.
*Display the output class probabilities.
*Display Grad-CAM heatmaps.
*Interactively analyse predictions using Gradio.
