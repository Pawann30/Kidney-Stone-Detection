# Kidney Stone Detection

A deep learning project that finds kidney stones in medical scan images and draws a box around each one. It was built for the Tech Nirvana event, and the repository compares three different neural network designs on the same dataset.

> **Disclaimer:** this is an academic project. It is not a medical device and must not be used for diagnosis.

---

## Table of contents

1. [The problem](#the-problem)
2. [Approach](#approach)
3. [Dataset](#dataset)
4. [The three models](#the-three-models)
5. [How prediction works](#how-prediction-works)
6. [Repository contents](#repository-contents)
7. [How to run](#how-to-run)
8. [Results and observations](#results-and-observations)
9. [Limitations](#limitations)
10. [Future work](#future-work)
11. [Author](#author)

---

## The problem

Reading kidney scans to find stones is slow and depends on the reader's experience. This is an **object detection** task: for each image, the model should say whether stones are present and where they are, not just give a yes or no.

## Approach

Each image is resized to 224 x 224 and scaled to [0, 1]. The model outputs up to 5 candidate boxes. For each box it predicts a confidence score and the box position. Boxes with confidence above 0.5 are kept and drawn on the image.

## Dataset

- 1,054 valid image and label pairs.
- Split: 758 training, 85 validation, 211 test images.
- Labels are in YOLO-style text files, one line per stone: `class x_center y_center width height`, with positions as fractions of the image size.
- Images are read from `train/final/` and labels from `train/labels/`.
- The dataset is **not included** in this repository. Update the dataset path in the notebooks to point to your own copy.

## The three models

| Notebook | Framework | Backbone |
|----------|-----------|----------|
| `TechNirvana Model.ipynb` | TensorFlow / Keras | Custom lightweight CNN (convolution, depthwise convolution, batch normalization, global average pooling, dense and dropout layers) |
| `Modified EfficientNetB0model.ipynb` | TensorFlow / Keras | EfficientNetB0 pretrained on ImageNet, with a custom detection head |
| `Modified Resnet18model.ipynb` | PyTorch | ResNet18 with a custom detection head and detection loss |

All three predict the same output: up to 5 boxes per image, each with a confidence score and `(x_center, y_center, width, height)`.

## How prediction works

1. `preprocess_image` reads the image, converts it to RGB, resizes it and scales it.
2. The model returns an array of 5 boxes.
3. `predict_stone_coordinates` keeps boxes whose confidence is above 0.5.
4. `visualize_prediction` converts the fractional coordinates back to pixels and draws boxes on the original image.

## Repository contents

| File | Description |
|------|-------------|
| `TechNirvana Model.ipynb` | Custom CNN, 20 epochs |
| `Modified EfficientNetB0model.ipynb` | EfficientNetB0 detector, 50 epochs |
| `Modified Resnet18model.ipynb` | ResNet18 detector in PyTorch (saves `kidney_model.pth`) |
| `Tech Nirvana ppt.pptx` | Project presentation |
| `Frontend.zip` | Demo web interface |
| `Our Model Output.zip` | Saved model outputs |

## How to run

1. Install the libraries: `tensorflow`, `opencv-python`, `numpy`, `scikit-learn`, `torch`, `matplotlib`.
2. Open a notebook in Jupyter or Google Colab.
3. Change the dataset path (`base_dir` or `dataset_path`) to your own folder.
4. Run all cells to prepare the data, train and predict.

## Results and observations

The notebooks record training and validation accuracy per epoch. Validation accuracy is noisy across epochs, which is typical for a small dataset and a multi-box regression task, so treat the numbers as experimental rather than final. A proper evaluation should use detection metrics such as IoU and mAP.

## Limitations

- Small dataset (about 1,000 images).
- Fixed maximum of 5 stones per image.
- No detection metrics (IoU, mAP) reported yet.
- Dataset paths are hard-coded to a local machine and need changing.

## Future work

- Evaluate with IoU and mAP.
- Try standard detectors such as YOLO or Faster R-CNN.
- Add more data and augmentation.
- Package the best model behind a small web demo.

## Author

Pawan Raj Prajapati: [GitHub](https://github.com/Pawann30) | [LinkedIn](https://www.linkedin.com/in/pawan-raj-prajapati30/)
