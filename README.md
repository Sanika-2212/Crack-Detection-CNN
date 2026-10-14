\# Crack Detection Using Convolutional Neural Networks (CNN)



\## Overview



This project implements a Convolutional Neural Network (CNN) using Python and TensorFlow/Keras to classify surface images into two categories: \*\*Crack\*\* and \*\*No Crack\*\*.



The project demonstrates the application of deep learning and computer vision techniques to automated surface crack detection.



\## Objectives



\- Classify surface images into crack and no-crack categories.

\- Build and train a CNN for binary image classification.

\- Apply image preprocessing and data augmentation.

\- Evaluate model performance using test data and classification metrics.

\- Generate predictions for individual images.



\## Tech Stack



\- \*\*Language:\*\* Python

\- \*\*Deep Learning:\*\* TensorFlow, Keras

\- \*\*Numerical Computing:\*\* NumPy

\- \*\*Visualization:\*\* Matplotlib

\- \*\*Model Evaluation:\*\* scikit-learn



\## Project Structure



```text

Crack-Detection-CNN/

├── CrackDataset/

│   ├── Positive/

│   └── Negative/

├── Marvellous\_CNN\_Surface\_Crack\_Detection.py

├── requirements.txt

├── .gitignore

└── README.md

```



The original dataset is not included in this repository. Obtain it separately and organize it according to the structure described below.



\## Dataset Preparation



Place the original images in the following directories:



\- `CrackDataset/Positive/` — images containing cracks.

\- `CrackDataset/Negative/` — images without cracks.



The script creates a processed dataset with training, validation, and testing subsets using an approximate 70:15:15 split.



\*\*Note:\*\* Ensure that the dataset is appropriate for your use case and that you have permission to use and redistribute it where applicable.



\## CNN Architecture



The model includes:



\- Four convolutional layers with 32, 64, 128, and 256 filters.

\- Batch normalization and max pooling.

\- A flattening layer.

\- Fully connected layers with dropout.

\- A sigmoid output layer for binary classification.



Input images are resized to 128 × 128 pixels and normalized before being supplied to the model.



\## Features



\- Image preprocessing and normalization.

\- Training-time image augmentation.

\- Early stopping.

\- Model checkpointing.

\- Learning-rate reduction on a validation-loss plateau.

\- Training and validation accuracy/loss plots.

\- Test-set evaluation.

\- Confusion matrix and classification report.

\- Single-image prediction.



\## Installation



Clone the repository:



```bash

git clone https://github.com/Sanika-2212/Crack-Detection-CNN.git

cd Crack-Detection-CNN

```



Create a virtual environment:



```bash

python -m venv .venv

```



Activate it on Windows PowerShell:



```powershell

.\\.venv\\Scripts\\Activate.ps1

```



Install the required dependencies:



```bash

python -m pip install -r requirements.txt

```



Use a Python and dependency configuration compatible with the versions specified in `requirements.txt`.



\## Usage



1\. Download or obtain the dataset.

2\. Arrange the images in the required `Positive` and `Negative` directories.

3\. Ensure the dataset paths in the script match your folder structure.

4\. Run the Python program:



```bash

python Marvellous\_CNN\_Surface\_Crack\_Detection.py

```



The program prepares the dataset, trains the CNN, plots training metrics, evaluates the model, saves model files, and performs a sample single-image prediction.



Training time depends on the dataset, hardware, and software environment.



\## Model Evaluation



The script evaluates the trained model using:



\- Test loss

\- Test accuracy

\- Confusion matrix

\- Precision, recall, and F1-score through a classification report



Actual evaluation results should be recorded here after successfully running the model.



\## Future Improvements



\- Compare alternative CNN architectures.

\- Evaluate performance on independent datasets.

\- Improve inference efficiency.

\- Develop a simple interface for uploading images and viewing predictions.

\- Explore deployment for practical surface-inspection applications.



\## Author



\*\*Sanika Misal\*\*



GitHub: \[Sanika-2212](https://github.com/Sanika-2212)



\## Disclaimer



This project is intended for educational and experimental purposes. Predictions should not be treated as a substitute for professional structural inspection or safety assessments.

