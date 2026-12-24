# Indian Sign Language Recognition

**Type:** AI / Deep Learning project

Trains a CNN to recognise Indian Sign Language letters from images (24 letter classes).

## Dataset

`praicp-1000-indisignlang.zip`: 4,972 images across 24 letter classes.

The data is not included in this repository. To run the notebook, place `praicp-1000-indisignlang.zip` next to it.

## What I did

- Loaded the images with OpenCV, resized them to 64 x 64 RGB and one-hot encoded the labels
- Made an 80/20 train/test split
- Built a Keras Sequential CNN (two convolution + pooling blocks, dense layer; about 1.6M parameters) and trained it for 10 epochs with a validation split
- Evaluated the model with accuracy, a confusion matrix and a classification report

## Results

| Model / Metric | Result |
|---|---|
| Test accuracy | 99.5% |

## Tools

Python, TensorFlow, Keras, OpenCV, NumPy, scikit-learn, Matplotlib

## Files

- `PRAICP-1000-IndiSignLang-Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `PRAICP-1000-IndiSignLang-Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
