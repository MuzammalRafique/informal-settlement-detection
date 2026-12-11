# Project overview

## Research question
Can satellite imagery and deep neural networks support classification of aerial images of informal settlements?

## Project pathway
1. Review CubeSat applications and related literature.
2. Define the informal-settlement image-classification problem.
3. Prepare selected EuroSAT categories and a custom informal-settlement class.
4. Adapt pretrained ResNet-18 for six-class classification.
5. Train and evaluate the model.
6. Present image classification through a Gradio interface (app source still to be added).

## Dataset configuration from the team presentation
- EuroSAT original dataset: 27,500 RGB satellite images.
- Five selected classes: Forest, HerbaceousVegetation, Highway, Industrial, Residential.
- Added class: InformalSettlements.
- Reported split: 80% training / 20% testing.

## Evaluation and limitations
The presentation reports 98.73% test accuracy and identifies class imbalance / limited informal-settlement samples as a major limitation. It recommends collecting more samples, data augmentation, and class weighting.

The uploaded script specifies 5 epochs, while the presentation describes 30 epochs. Confirm the exact final experiment before claiming reproducibility.
