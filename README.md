AI-ML Assignment 8: Handwritten Digit Recognition using Artificial Neural Networks (ANN)

 Objective
A postal service organization wants to automate the recognition of handwritten digits on postal codes. This project develops an Artificial Neural Network (ANN) to classify handwritten digits (0–9) using the MNIST dataset.

 Dataset
MNIST Handwritten Digits Dataset
Source: Kaggle - MNIST in CSV
Records: 70,000 images (60,000 training + 10,000 testing)
Image Size: 28 × 28 pixels (grayscale)
Classes: 10 digits (0-9)
Pixel Values: 0 to 255
Note: The dataset is loaded directly via TensorFlow Keras (tf.keras.datasets.mnist). No need to download separately.
 Libraries Used
 
Table
Library	Purpose
tensorflow	Deep learning framework (ANN model)
pandas	Data manipulation
numpy	Numerical computations
matplotlib	Data visualization
seaborn	Statistical visualization (heatmap)
scikit-learn	Train-test split, metrics

 Methodology
1. Data Understanding
Loaded MNIST dataset using tf.keras.datasets.mnist.load_data()
Dataset: 60,000 training images + 10,000 test images (28×28 pixels)
Identified 784 input features (flattened pixels) and 1 target variable (digit label 0-9)
Displayed sample handwritten digits for each class (0-9)

3. Data Preprocessing
Missing Values: None found
Feature-Target Separation: Flattened 28×28 images to 784-dimensional vectors
Normalization: Scaled pixel values from [0, 255] to [0, 1] using division by 255
Train-Validation Split: 80% training (48,000) + 20% validation (12,000) from original training set
One-Hot Encoding: Converted labels to categorical format (10-class vectors)

5. Model Development
ANN Architecture
plain
Input Layer:        784 neurons (flattened 28x28 image)
Hidden Layer 1:     128 neurons (ReLU activation)
Hidden Layer 2:     64 neurons (ReLU activation)
Output Layer:       10 neurons (Softmax activation)
Compilation
Optimizer: Adam
Loss Function: Categorical Crossentropy
Metric: Accuracy
Training
Epochs: 10
Batch Size: 128
Training Accuracy (Epoch 10): 99.40%
Validation Accuracy (Epoch 10): 97.37%

 Results
Test Performance
Table
Metric	Value
Test Accuracy	97.38%
Test Loss	0.0961
Per-Class Performance

Table
Digit	Precision	Recall	F1-Score	Support
0	0.9797	0.9867	0.9832	980
1	0.9903	0.9921	0.9912	1135
2	0.9756	0.9700	0.9728	1032
3	0.9326	0.9871	0.9591	1010
4	0.9757	0.9817	0.9787	982
5	0.9700	0.9787	0.9743	892
6	0.9782	0.9823	0.9802	958
7	0.9823	0.9698	0.9760	1028
8	0.9804	0.9261	0.9525	974
9	0.9739	0.9613	0.9676	1009

Key Observations
High Overall Accuracy: The ANN achieved 97.38% test accuracy, demonstrating excellent performance on handwritten digit recognition.
Steady Training Improvement: Training accuracy increased from 89.77% (Epoch 1) to 99.40% (Epoch 10), while validation accuracy stabilized around 97.4%, indicating good generalization.
Most Confused Digits: Digit 8 had the lowest recall (92.61%) with common misclassifications as 3 (33 cases) and 5 (8 cases). Digit 3 also showed some confusion with 8 (3 cases).
Best Performing Digits: Digits 0 and 1 achieved near-perfect classification with F1-scores above 0.98, likely due to their distinct shapes.

 Conclusion
This project successfully developed an Artificial Neural Network (ANN) to classify handwritten digits (0-9) from the MNIST dataset, achieving an impressive test accuracy of 97.38%. The model architecture with two hidden layers (128 and 64 neurons with ReLU activation) and an output layer with softmax activation proved highly effective. The training process showed steady improvement across 10 epochs, with training accuracy reaching 99.4% and validation accuracy stabilizing at 97.4%, indicating good generalization without severe overfitting.

Importance of Hidden Layers in ANN
The hidden layers play a crucial role in ANN by learning hierarchical feature representations. The first hidden layer (128 neurons) captures low-level features like edges and strokes from the raw pixel inputs, while the second hidden layer (64 neurons) combines these into higher-level patterns like loops and curves that distinguish different digits. Without hidden layers, the model would be limited to linear decision boundaries and could not achieve such high accuracy.

Advantage of Deep Learning over Traditional ML
One key advantage of Deep Learning over traditional Machine Learning is automatic feature extraction. Unlike methods like SVM or Random Forest that require manual feature engineering, neural networks learn relevant features directly from raw pixel data, making them more scalable and effective for complex visual recognition tasks.

Limitation of ANN
One limitation of ANN is its tendency to overfit when the network is too deep or the dataset is small. Additionally, ANNs are computationally expensive to train and require large amounts of data to perform well compared to simpler algorithms.

 How to Run
bash
# Clone the repository
git clone <your-repo-url>
cd <your-repo-name>

# Install required libraries
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn

# Run the script
python Assignment-8.py
 Repository Structure
plain
.
├── Assignment-8.py              # Main Python script
├── README.md                      # This file
├── mnist_samples.png              # Sample handwritten digits
├── accuracy_loss_curves.png       # Training/Validation accuracy & loss plots
├── confusion_matrix.png           # Confusion matrix heatmap
└── sample_predictions.png         # Correct vs Incorrect predictions 

 References
MNIST Dataset - Kaggle
TensorFlow Documentation - Keras Sequential Model
TensorFlow Documentation - MNIST Classification

 Author
Name: Pratham Dholi 
Registration Number: 23BAI11220 
Batch Number: 2B 
Assignment: AI-ML Assignment 8
Date: 30 July 2026 
