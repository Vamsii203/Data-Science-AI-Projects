# Traffic Sign Classification

**Type:** AI / Deep Learning project

Trains a CNN to classify traffic sign images into 43 categories.

## Dataset

`praicp-1002-trafsigndetc.zip` with `Train.csv`, `Test.csv` and `Meta.csv`: 39,209 training images and 12,630 test images, 43 classes.

The data is not included in this repository. To run the notebook, place `praicp-1002-trafsigndetc.zip` next to it.

## What I did

- Loaded the image paths and labels from the CSV files and explored the class distribution
- Loaded and resized the images to 32 x 32 RGB with OpenCV, and one-hot encoded the labels
- Built a Keras Sequential CNN (two convolution + pooling blocks, dense layer; about 320K parameters) and trained it for 10 epochs with a validation split
- Evaluated on the test set with accuracy, a confusion matrix and a classification report, and tested sample predictions

## Results

| Model / Metric | Result |
|---|---|
| Test accuracy | 95.7% |

## Tools

Python, TensorFlow, Keras, OpenCV, NumPy, pandas, scikit-learn, Matplotlib

## Files

- `PRAICP-1002-TrafSignDetc-Project.ipynb`: the full notebook, from loading the data to evaluating the models

## How to run

1. Install the libraries from `requirements.txt` in the main folder (`pip install -r ../requirements.txt`).
2. Put the dataset next to the notebook.
3. Open `PRAICP-1002-TrafSignDetc-Project.ipynb` in Jupyter Notebook and run the cells in order.

## Author

Kama Vamsi | [LinkedIn](https://www.linkedin.com/in/vamsi-kama-aa1694270)
