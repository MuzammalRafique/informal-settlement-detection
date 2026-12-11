# Informal Settlement Classification Using Satellite Imagery

### Deep Learning | Computer Vision | ResNet-18 | PyTorch | Gradio

## Project Overview

Informal settlements are often difficult to identify and analyze using traditional approaches. This project explores the use of **deep learning and satellite imagery** to classify different land-cover categories, including informal settlements.

Developed as part of the **SPOK Learn Lab – Team 2 project**, it uses a ResNet-18 convolutional neural network (CNN) to classify satellite images into six categories. An interactive Gradio application allows users to upload images and view model predictions.

## Project Objectives

- Explore satellite imagery for informal settlement analysis.
- Develop an image classification model using transfer learning.
- Combine EuroSAT imagery with a custom informal-settlement image collection.
- Evaluate model performance using classification metrics.
- Build an interactive interface for image predictions.

## Technology Stack

| Technology   | Purpose                        |
| ------------ | ------------------------------ |
| Python       | Programming language           |
| PyTorch      | Deep learning framework        |
| ResNet-18    | Image classification model     |
| EuroSAT      | Satellite image dataset        |
| Google Colab | Model development and training |
| Gradio       | Interactive web application    |
| Matplotlib   | Evaluation visualizations      |

## Classification Categories

The model supports six classes:

1. Forest
2. HerbaceousVegetation
3. Highway
4. Industrial
5. InformalSettlements
6. Residential

## Project Workflow

**Define → Ideate → Research → Data Collection → Preprocessing → Model Training → Evaluation → Gradio Application**

1. **Define:** Identify the problem, objectives, and project scope.
2. **Ideate:** Explore possible approaches and select a deep learning solution.
3. **Research:** Review satellite imagery datasets, related research, and ResNet-18.
4. **Data Collection:** Use selected EuroSAT categories and a separate informal-settlement image collection.
5. **Preprocessing:** Prepare and organize images for model training.
6. **Model Training:** Adapt a ResNet-18 model for six-class image classification.
7. **Evaluation:** Assess performance using accuracy, precision, recall, F1-score, and a confusion matrix.
8. **Application:** Develop a Gradio interface for interactive image classification.

## Model Results

\<details> \<summary>\<strong>Reported model performance\</strong>\</summary>

The project presentation reports:

- **Overall test accuracy: 98.73%**
- InformalSettlements precision: 1.00
- InformalSettlements recall: 1.00
- InformalSettlements test support: 11 samples

**Important:** The informal-settlement test sample count is limited, and the dataset has class imbalance. These results should therefore be interpreted cautiously. Further testing with a larger and more diverse dataset is needed to assess generalization.


## Gradio Web Application

The project includes an interactive application where users can:

- Upload a satellite image.
- Receive a predicted land-cover category.
- View confidence scores for all six classes.

The application uses the trained ResNet-18 checkpoint for inference.

## Limitations and Future Improvements

- Expand the informal-settlement image collection.
- Address class imbalance.
- Test the model on independent geographic regions.
- Improve model robustness and generalization.
- Extend evaluation using larger and more diverse datasets.

## Team Project

**Project:** SPOK Learn Lab – Team 2
**Focus:** Deep Learning for Informal Settlement Classification
**Approach:** Satellite Image Classification using ResNet-18

This project demonstrates an end-to-end workflow combining research, dataset preparation, deep learning, model evaluation, and an interactive application.

---

*Developed for academic and research purposes.*
