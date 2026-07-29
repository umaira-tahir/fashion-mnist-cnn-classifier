# 👗 Fashion-MNIST CNN Classifier

An image classification project that classifies clothing items from the Fashion-MNIST dataset using a custom Convolutional Neural Network built with PyTorch.

Developed as the final project for the **IBM AI Engineering Professional Certificate** (Deep Learning with PyTorch course).

---

## 📌 Project Overview

Fashion-MNIST is a dataset of grayscale images of clothing items (t-shirts, trousers, shoes, bags, etc.) commonly used as a benchmark for image classification models. This project builds a Convolutional Neural Network (CNN) from scratch to classify these images into 10 categories, and compares training stability with and without batch normalization.

---

## 🏗️ Model Architecture & Approach

1. **Data Preparation**
   - Applied a `Compose` transform pipeline to resize images and convert them to tensors.
   - Loaded the Fashion-MNIST dataset into separate training and validation `Dataset` objects.

2. **CNN Architecture**
   - Two convolutional layers with ReLU activations and max pooling.
   - A fully connected output layer producing predictions across 10 clothing categories.
   - A batch-normalized variant (`CNN_batch`) was used to stabilize and speed up training.

3. **Training**
   - Trained using Stochastic Gradient Descent (SGD) with Cross Entropy Loss.
   - Tracked training cost and validation accuracy across multiple epochs.

4. **Evaluation & Visualization**
   - Plotted training cost and validation accuracy curves over epochs to assess learning behavior.

---

## 🧰 Tech Stack

- **Language:** Python
- **Deep Learning Framework:** PyTorch, Torchvision
- **Data Handling:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Environment:** Jupyter Notebook

---

## 📊 Workflow

1. **Data Preprocessing** — Resize and tensor-transform Fashion-MNIST images using `torchvision.transforms.Compose`.
2. **Dataset Loading** — Load training and validation datasets using `torchvision.datasets.FashionMNIST`.
3. **Model Definition** — Build a CNN with two convolutional layers and batch normalization.
4. **Training** — Train the model using SGD and Cross Entropy Loss over multiple epochs.
5. **Evaluation** — Track and visualize training cost and validation accuracy.

---

## 📈 Results

- The CNN with batch normalization trained with stable, consistent loss reduction across epochs.
- Validation accuracy improved steadily as training progressed, confirming the model successfully learned to distinguish between the 10 Fashion-MNIST categories.

---

## 🚀 How to Run

1. Clone this repository.
2. Open `FashionMNISTProject.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Run all cells in order (**Kernel → Restart & Run All**).
5. View outputs including sample training images, and the training cost/validation accuracy plot.

---

## 🎓 Acknowledgment

This project was completed as part of the **IBM AI Engineering Professional Certificate** on Coursera, developed by IBM Skills Network. Dataset source: [Fashion-MNIST by Zalando Research](https://github.com/zalandoresearch/fashion-mnist).

---

## 👩‍💻 Author

**Umaira Tahir**
