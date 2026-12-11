# Informal Settlement Classification Using Satellite Imagery

**SPOK Learn Lab Project — Summer 2026 | Team project, IT:U**

## Overview
This project explored whether satellite imagery and deep neural networks could support classification of aerial images of informal settlements.

The team used a six-class image-classification setup: Forest, HerbaceousVegetation, Highway, Industrial, Residential, and a custom InformalSettlements class. The presentation describes a pretrained **ResNet-18** model adapted for six output classes.

## Technical stack
- Python, PyTorch, Torchvision
- ResNet-18 with pretrained ImageNet weights
- EuroSAT RGB imagery plus custom informal-settlement imagery
- Google Colab
- Matplotlib and scikit-learn for evaluation
- Gradio interface 

## Reported results and limitations
The team presentation reports **98.73% overall test accuracy** and precision/recall of 1.00 for the InformalSettlements class on a test support of 11 samples. It also identifies class imbalance and the limited number of informal-settlement examples as important limitations.


## My contributions
My contributions covered a combination of dataset preparation and preprocessing, model training/evaluation activities, working with metrics and visualizations, contributing to the Gradio interface, and research/documentation/presentation. This was collaborative team work; distinguish individual contributions from shared team outputs.

## Structure
```text
├── README.md
├── requirements.txt
├── .gitignore
├── src/
│   └── original_colab_training_script.py
├── app/
├── data/
├── results/
├── notebooks/
├── images/application_screenshots/
└── docs/
    ├── PROJECT_OVERVIEW.md
    └── SPOK_Team_2_Project_Presentation.pptx
```

## Getting started
The supplied script was written for Google Colab and expects dataset archives in the Colab/Google Drive environment. It is preserved as supplied, not yet converted into a portable local training package.

1. Obtain EuroSAT from its official source and review its usage terms.
2. Add only custom imagery that the team is authorized to redistribute.
3. Review and adapt paths in `src/original_colab_training_script.py`.
4. Confirm the final training configuration and evaluation split.
5. Add the final Gradio source to `app/`, then document and test its launch instructions.


## Acknowledgements
A collaborative SPOK Learn Lab Team 2 project. Retain appropriate team, supervisor, and institutional acknowledgements when publishing approved materials.
