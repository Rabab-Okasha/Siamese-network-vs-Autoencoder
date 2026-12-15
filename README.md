# Siamese Network vs. Autoencoder on Fashion-MNIST

## Overview

This project explores and compares two deep learning approaches for
learning image representations using the **Fashion-MNIST dataset** and
**TensorFlow/Keras**.

The main goal is to understand the differences between unsupervised
representation learning using a convolutional autoencoder and metric
learning using a Siamese network trained with contrastive loss.

## Dataset

The project uses the Fashion-MNIST dataset, which contains 70,000
grayscale images (28×28 pixels) belonging to 10 different clothing
classes.

The data is split as follows:

-   **Training:** 20,000 images.
-   **Validation:** 5,000 images.
-   **Testing:** 10,000 official test images.

For the Siamese network, positive and negative image pairs are generated
to train and evaluate similarity learning.

## Experiments

The assignment covers the following experiments:

1.  **Data Exploration:** Loading, normalizing, visualizing images, and
    generating balanced positive and negative pairs.
2.  **Convolutional Autoencoder:** Building and training an autoencoder
    with different latent dimensions (2, 8, 32, and 128) to study image
    reconstruction.
3.  **Siamese Network:** Building a shared-weight Siamese architecture
    and training it using contrastive loss to learn image similarity.
4.  **Embedding Visualization:** Comparing both encoders using t-SNE
    visualizations.
5.  **Classification and Verification:** Evaluating embeddings using
    k-NN classification, pair verification, and one-shot classification.
6.  **Model Comparison:** Comparing both approaches based on their
    performance and learned representations.

## Technologies Used

-   Python
-   TensorFlow & Keras
-   NumPy
-   Matplotlib
-   Pandas
-   Scikit-learn
-   Google Colab / Jupyter Notebook

## Evaluation and Analysis

The experiments are evaluated using:

-   Reconstruction Mean Squared Error (MSE).
-   Pair verification accuracy.
-   ROC-AUC score.
-   k-NN classification accuracy.
-   One-shot classification accuracy.
-   t-SNE embedding visualizations.

These metrics help compare the quality of learned representations and
understand the strengths and limitations of each approach.

## Contributors
- [Menna Mohamed](https://github.com/menna425)
- Malak Ali
