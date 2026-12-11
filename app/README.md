## Gradio Web Application

The project includes an interactive web application built with **Gradio** that allows users to upload satellite images and receive predictions from the trained ResNet-18 classification model.

### Features

- Upload satellite images through a simple web interface.
- Classify images into six land-cover categories.
- Display prediction confidence scores for each category.
- Use the trained ResNet-18 model for inference.
- Automatically use GPU when CUDA is available; otherwise, use CPU.

### Supported Classes

1. Forest
2. HerbaceousVegetation
3. Highway
4. Industrial
5. InformalSettlements
6. Residential

### Requirements

Install the required Python packages:

```bash
pip install gradio torch torchvision pillow numpy
```

### Model Setup

The application expects the trained model checkpoint:

```text
model_v2.pth
```

The current Google Colab implementation loads the checkpoint from:

```text
/content/drive/MyDrive/model_v2.pth
```

Make sure the model file is available at this location and Google Drive is mounted before running the application.

### Run the Application in Google Colab

1. Open the Gradio application notebook in Google Colab.
2. Install Gradio and the required dependencies.
3. Mount Google Drive.
4. Ensure `model_v2.pth` is available in your Google Drive.
5. Run the application cells.
6. Open the generated Gradio public link.
7. Upload a satellite image to view its predicted class and confidence scores.

### Testing the Application

Use satellite images representing the six supported categories to test the application.

| Test | Input image | Expected output |
|---|---|---|
| 1 | Forest satellite image | Forest |
| 2 | Herbaceous vegetation image | HerbaceousVegetation |
| 3 | Highway satellite image | Highway |
| 4 | Industrial area image | Industrial |
| 5 | Informal settlement image | InformalSettlements |
| 6 | Residential area image | Residential |

**Note:** These are expected categories for test examples, not guaranteed predictions. Actual results depend on image quality and model performance.

### Important Notes

- Upload clear RGB satellite images for best results.
- The application uses the same resizing, cropping, and normalization transformations as the training pipeline.
- Prediction confidence scores represent the model's softmax outputs; they are not guaranteed probabilities of correctness.
- The current implementation uses `share=True`, which creates a publicly accessible Gradio link. Avoid uploading private or sensitive images.
- The model checkpoint is not included in the repository. Provide it separately according to the project's data and model-sharing permissions.
