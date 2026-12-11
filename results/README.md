# Model Results and Evaluation

This directory contains the evaluation results of the ResNet-18 satellite image classification model developed for the SPOK informal settlement classification project.

The model classifies satellite images into six categories:

1. Forest
2. HerbaceousVegetation
3. Highway
4. Industrial
5. InformalSettlements
6. Residential

## 1. Overall Model Performance

The project presentation reports an overall test accuracy of **98.73%**.

This result indicates strong classification performance on the evaluated test dataset. However, accuracy alone does not provide a complete picture of model performance, particularly when the dataset contains an uneven number of samples across classes.

### Important considerations

- The dataset combines selected EuroSAT categories with a separately collected informal-settlement image class.
- The number of informal-settlement samples is limited compared with some of the other categories.
- Class imbalance can influence overall accuracy and may cause the model to perform differently across individual classes.
- The presentation reports precision and recall of 1.00 for the InformalSettlements class, based on a test support of only 11 samples.
- A small test-set support means this result should be interpreted cautiously and does not establish reliable generalization to all informal settlements.

**Interpretation:** The reported 98.73% test accuracy is an encouraging result for this project, but further testing with a larger and more balanced informal-settlement dataset is necessary to evaluate generalization reliably.

## 2. Evaluation Metrics

The following metrics should be included in the evaluation:

| Metric | Description |
|---|---|
| Accuracy | Percentage of correctly classified test images |
| Precision | Percentage of predicted class samples that are correct |
| Recall | Percentage of actual class samples correctly identified |
| F1-score | Harmonic mean of precision and recall |
| Support | Number of actual test samples belonging to each class |

Per-class metrics are important because a high overall accuracy can hide weaker performance in classes with fewer samples.


## 9. Limitations and Future Improvements

The current evaluation has several limitations:

1. Limited informal-settlement samples may not represent the diversity of settlement patterns.
2. Class imbalance may affect the reliability of overall performance comparisons.
3. Results from a small test subset may not generalize to different geographic regions, image resolutions, or satellite sources.
4. Additional independent test data is needed to evaluate robustness.

### Recommended future improvements

- Collect more diverse informal-settlement satellite images.
- Improve class balance through additional data collection and carefully applied augmentation.
- Evaluate performance using independent geographic test samples.
- Monitor per-class precision, recall, and F1-score.
- Repeat evaluation across multiple data splits or random seeds.
