# 🖼️ Handwritten Digit Generation using GAN (PyTorch)

This project implements a **Generative Adversarial Network (GAN)** using **PyTorch** to generate realistic handwritten digit images similar to the MNIST dataset.

---

## 📌 Project Overview

A GAN consists of two neural networks:
- **Generator**: Generates fake handwritten digit images from random noise
- **Discriminator**: Classifies images as real or fake

Both networks are trained together in an **adversarial manner**, improving each other over time.

---

## 🎯 Objective

- Learn adversarial training using GANs
- Generate new handwritten digit images
- Visualize training progress using saved image outputs
- Build an interview-ready deep learning project

---

## 🧠 How the GAN Works (Simple Explanation)

1. Generator creates fake images from random noise
2. Discriminator checks whether images are real or fake
3. Discriminator provides feedback
4. Generator improves to fool the discriminator
5. Process repeats for multiple epochs

---

## 📊 Dataset

- **MNIST Handwritten Digits**
- 60,000 training images
- Image size: 28×28 (grayscale)

Dataset is automatically downloaded using `torchvision`.

---

## 🛠️ Tech Stack

- Python
- PyTorch
- Torchvision
- Google Colab / Local Machine

---

## 📁 Project Structure

