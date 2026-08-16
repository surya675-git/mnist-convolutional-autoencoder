# MNIST Convolutional Autoencoder

A deep learning project that uses a **Convolutional Autoencoder** built with **TensorFlow/Keras** to learn compressed representations of handwritten MNIST digits and reconstruct the original images.

## 📌 Overview

This project demonstrates how an autoencoder can learn useful image representations without using the original digit labels during training.

The model consists of:

* Convolutional Encoder
* Latent Representation
* Convolutional Decoder

The encoder compresses the input image into a smaller latent feature representation, and the decoder reconstructs the original image.

## 🎯 Objectives

* Learn compressed representations of MNIST images.
* Build a CNN-based encoder and decoder.
* Train an autoencoder for image reconstruction.
* Visualize latent feature maps.
* Compare original and reconstructed images.
* Analyze reconstruction error.

## 📊 Dataset

The project uses the built-in **MNIST dataset** provided by TensorFlow/Keras.

| Dataset  | Samples | Image Size |
| -------- | ------: | ---------- |
| Training |  60,000 | 28 × 28    |
| Testing  |  10,000 | 28 × 28    |

The images are grayscale handwritten digits.

Before training, pixel values are normalized from `0–255` to `0–1`, and a channel dimension is added for CNN processing.

## 🧠 Autoencoder Architecture

```text
Input Image
28 × 28 × 1
     ↓
Conv2D - 32 filters
     ↓
MaxPooling2D
14 × 14 × 32
     ↓
Conv2D - 64 filters
     ↓
MaxPooling2D
     ↓
Latent Representation
7 × 7 × 64
     ↓
Conv2D - 64 filters
     ↓
UpSampling2D
     ↓
Conv2D - 32 filters
     ↓
UpSampling2D
     ↓
Reconstruction
28 × 28 × 1
```

The notebook defines the latent representation using a `MaxPooling2D` layer and reconstructs the image through convolution and upsampling layers.

## 🔍 Encoder

The encoder progressively reduces the spatial dimensions of the input while increasing the number of feature channels.

```text
28 × 28 × 1
      ↓
14 × 14 × 32
      ↓
14 × 14 × 64
      ↓
7 × 7 × 64
```

The final `7 × 7 × 64` representation acts as the learned latent feature space.

## 🔄 Decoder

The decoder performs the reverse operation.

```text
7 × 7 × 64
     ↓
14 × 14 × 64
     ↓
14 × 14 × 32
     ↓
28 × 28 × 32
     ↓
28 × 28 × 1
```

The final output represents the reconstructed MNIST image.

## ⚙️ Preprocessing

The notebook performs the following preprocessing:

1. Loads MNIST using TensorFlow.
2. Converts image values to `float32`.
3. Normalizes pixels by dividing by `255`.
4. Adds a channel dimension.
5. Produces tensors with shape `28 × 28 × 1`.

## 🏋️ Training

The autoencoder is trained using the input images as both:

```text
Input  →  Target
```

The model learns to minimize the difference between the original image and its reconstruction.

Training is performed using the TensorFlow/Keras framework.

## 📈 Model Summary

The notebook's model contains:

* Input layer
* 2 encoder convolution layers
* 2 pooling operations
* Latent representation
* Decoder convolution layers
* 2 upsampling operations
* Final reconstruction layer

The displayed model summary shows the `28×28×1` input and `7×7×64` latent representation.

## 🖼️ Visualization

The notebook visualizes original MNIST samples before training.

It displays multiple test images in a single row to inspect the input data.

The project also focuses on visualizing:

* Original images
* Reconstructed images
* Latent features
* Reconstruction differences

## 📐 Reconstruction Error

Reconstruction error can be used to understand how closely the decoder reproduces the original image.

Conceptually:

```text
Original Image
      ↓
    Encoder
      ↓
Latent Features
      ↓
    Decoder
      ↓
Reconstructed Image
      ↓
Absolute Difference
```

A smaller reconstruction difference indicates that the reconstructed image is closer to the original.

## 🧩 Key Concepts

This project demonstrates:

* Convolutional Neural Networks
* Autoencoders
* Encoder/Decoder architectures
* Representation Learning
* Feature Extraction
* Dimensionality Reduction
* Image Reconstruction
* Latent Feature Visualization
* Reconstruction Error

## 🛠️ Technologies

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib

## 📦 Installation

Install the required packages:

```bash
pip install tensorflow numpy matplotlib
```

The notebook also contains a protobuf package update step.

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/mnist-convolutional-autoencoder.git
cd mnist-convolutional-autoencoder
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
mnist_convolutional_autoencoder.ipynb
```

Run the notebook cells sequentially.

## 📁 Project Structure

```text
mnist-convolutional-autoencoder/
│
├── mnist_convolutional_autoencoder.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 💡 Applications

Convolutional autoencoders can be useful for:

* Image compression
* Feature extraction
* Representation learning
* Image denoising
* Anomaly detection
* Dimensionality reduction
* Image reconstruction

## 🚀 Future Improvements

Possible extensions include:

* Add a denoising autoencoder.
* Experiment with different latent dimensions.
* Compare different reconstruction losses.
* Add batch normalization.
* Experiment with deeper CNN architectures.
* Compare different upsampling techniques.
* Evaluate reconstruction quality quantitatively.
* Visualize the latent space using dimensionality-reduction techniques.

## ⚠️ Limitations

This project focuses on the MNIST dataset, which contains relatively simple grayscale handwritten digits.

Performance on more complex datasets such as CIFAR-10 or real-world images may require a deeper architecture and additional regularization.

## 📌 Key Takeaway

This project demonstrates an end-to-end **Convolutional Autoencoder** workflow:

```text
MNIST
  ↓
Preprocessing
  ↓
CNN Encoder
  ↓
7 × 7 × 64 Latent Representation
  ↓
CNN Decoder
  ↓
Reconstructed Image
  ↓
Reconstruction Analysis
```


  
