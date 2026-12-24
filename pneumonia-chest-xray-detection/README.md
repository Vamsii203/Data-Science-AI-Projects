# Pneumonia Detection from Chest X-rays

**Type:** AI / Deep Learning project

Trains a convolutional neural network (CNN) to classify chest X-ray images as NORMAL or PNEUMONIA.

## Dataset

`Chest-Xray-2.zip`: 5,856 images (1,583 normal and 4,273 pneumonia).

The data is not included in this repository. To run the notebook, place `Chest-Xray-2.zip` next to it.

## What I did

- Loaded the images with OpenCV, converted them to 64 x 64 grayscale and reshaped them for the CNN
- Made a stratified 80/20 train/test split
- Built a Keras Sequential CNN (convolution, pooling, dense and dropout layers; about 1.6M parameters) and trained it for 10 epochs with a validation split
- Evaluated the model with accuracy, a confusion matrix and a classification report

## Results

| Model / Metric | Result |
|---|---|
| Test accuracy | 95.5% |
| Recall on pneumonia cases | 98% |

> The two classes are imbalanced (about 73% pneumonia), so recall and the confusion matrix are more informative than accuracy alone. This is a learning project, not a medical tool.

## Tools

Python, TensorFlow, Keras, OpenCV, NumPy, scikit-learn, Matplotlib

## Files

- `PRAICP-1012-Pneumonia_chest_x-ray2-Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `PRAICP-1012-Pneumonia_chest_x-ray2-Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
