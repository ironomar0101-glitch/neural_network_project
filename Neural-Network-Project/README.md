# Eight Categories CNN Image Classifier

This project implements a Convolutional Neural Network (CNN) for image classification across eight categories using Python and Keras. The model is trained to recognize images from folders such as airplane, car, cat, dog, flower, and more.

## Project Structure

- `Eight_Categories_CNN .ipynb`: Jupyter notebook containing the code for data loading, preprocessing, model training, and evaluation.
- `my_cnn_model.h5`: Saved Keras model after training.
- `_train/`: Directory containing training images, organized by category.
- `_test/`: Directory containing test images, organized by category.
- `_pred/`: Directory containing images for prediction/inference.

## How It Works

1. **Data Preparation**:  
   Images are loaded from the `_train` and `_test` directories. Each category is stored in its own subfolder. Images are resized and converted into arrays for model input.

2. **Model Architecture**:  
   The CNN is built using Keras, with layers suitable for image feature extraction and classification.

3. **Training**:  
   The model is trained on the labeled images from the `_train` directory.

4. **Evaluation**:  
   Model performance is evaluated using the images in the `_test` directory.

5. **Prediction**:  
   The trained model can predict categories for new images placed in the `_pred` directory.

## Dataset

The dataset used for this project can be found on Kaggle:  
[Image Dataset by kkhandekar](https://www.kaggle.com/datasets/kkhandekar/image-dataset)

Download the dataset and organize the images into the `_train`, `_test`, and `_pred` directories as described above.

## Accuracy

After training, the model achieved a test accuracy printed as: 72%.

## Usage

1. Place your training images in the `_train` directory, organized by category.
2. Place your test images in the `_test` directory, organized by category.
3. Run the Jupyter notebook `Eight_Categories_CNN .ipynb` to train and evaluate the model.
4. For inference, add images to the `_pred` directory and use the notebook to predict their categories.

## Requirements

- Python 3.x
- Keras
- TensorFlow
- OpenCV
- NumPy

Install dependencies with:

```sh
pip install keras tensorflow opencv-python numpy
```
