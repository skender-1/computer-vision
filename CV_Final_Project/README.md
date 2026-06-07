# Rock Paper Scissors Image Classification and Segmentation

## Final Project - Computer Vision Course

**Course:** Computer Vision

**University:** Polytechnic University of Tirana & Université de Technologie de
Compiègne

**Faculty:** Information Technology

**Programme:** Double Degree Master's in Artificial Intelligence and
Optimization

**Project Topic:** Image Classification and Segmentation

**Dataset:** Rock Paper Scissors Dataset

**Group Members:**

- Kamila Velaj
- Skënder Luarasi
- Valsiana Sokollari

**Accepted by:** Dr. Christian Mata

**Date:** June, 2026

## Project Description

This project was developed as the final project for the Computer Vision course.

The goal of the project is to classify hand gesture images into three classes:
**rock**, **paper**, and **scissors** using a Convolutional Neural Network
(CNN).

As an extra task, a segmentation algorithm was also implemented to separate the
hand gesture from the image background.

## Dataset

The dataset used in this project is the **Rock Paper Scissors dataset** from
TensorFlow Datasets.

The dataset contains RGB images of hand gestures divided into three classes:

- Rock
- Paper
- Scissors

The dataset was split into:

- Training set: 2016 images
- Validation set: 504 images
- Test set: 372 images

The original images have a size of **300 × 300 pixels** with 3 color channels.
Before training, the images were resized to **150 × 150 pixels** and normalized
to the range **0–1**.

## Methods Used

### Image Classification

A Convolutional Neural Network was used to classify the images. The CNN model
includes:

- Data augmentation
- Convolutional layers
- Max pooling layers
- Dense layers
- Dropout
- Softmax output layer with 3 classes

The model was trained using the training dataset and validated using the
validation dataset. After training, the final performance was evaluated using
the test dataset.

### Image Segmentation

For the extra task, a segmentation algorithm was applied to separate the hand
gesture from the background.

The segmentation method used:

- Grayscale conversion
- Otsu thresholding
- Morphological operations
- Binary mask cleaning

The segmentation results show the original image, grayscale image, cleaned mask,
and final segmented image.

## Results

The CNN model achieved a test accuracy of approximately:

```text
95.43%%
```