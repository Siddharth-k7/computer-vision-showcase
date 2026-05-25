# Image Classification

One-line version: a computer vision showcase with CNNs, MNIST, RGB image basics, AlexNet, VGG, ResNet, Inception, CIFAR-10, flowers, and Rock Paper Scissors classification.

<p align="center">
  <img src="https://img.shields.io/badge/computer--vision-0B5FFF?style=for-the-badge" alt="computer vision">
  <img src="https://img.shields.io/badge/deep--learning-7C3AED?style=for-the-badge" alt="deep learning">
  <img src="https://img.shields.io/badge/tensorflow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/cnn-111827?style=for-the-badge" alt="CNN">
  <img src="https://img.shields.io/badge/pytorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/mnist-2563EB?style=for-the-badge" alt="MNIST">
  <img src="https://img.shields.io/badge/image--classification-059669?style=for-the-badge" alt="image classification">
  <img src="https://img.shields.io/badge/transfer--learning-F59E0B?style=for-the-badge" alt="transfer learning">
  <img src="https://img.shields.io/badge/cifar10-DC2626?style=for-the-badge" alt="CIFAR-10">
</p>

<p align="center">
  <img src="assets/cv-practice-reel.gif" alt="Computer vision practice animation" width="760">
</p>

## What It Does

This repo brings together my image classification practice work: training CNNs from scratch, using pretrained models, and trying transfer learning on different image datasets.

Useful because it shows the full learning path: image basics first, then classic CNNs, then pretrained architectures. Basically, from "what is RGB?" to "why is this model so confident and so wrong?"

## What I Worked On

- CNN from scratch on MNIST
- RGB image handling
- AlexNet on CIFAR-10
- LeNet5 on MNIST
- VGG, ResNet, and Inception transfer learning
- Rock Paper Scissors and flower classification practice

## Topics And Files

| Topic | File |
| --- | --- |
| AlexNet architecture notes | `notebooks/image_classification/AlexNet CNN.pdf` |
| AlexNet image classification on CIFAR-10 | `notebooks/image_classification/AlexNet_with_CIFAR_10_Keras.ipynb` |
| Image segmentation research reading | `notebooks/image_classification/Image Segmentation Research Papers.pdf` |
| InceptionV3 transfer learning on flowers | `notebooks/image_classification/InceptionV3_Transfer_Learning_Flowers_Corrected.ipynb` |
| Inception model comparison notes | `notebooks/image_classification/Inception_Comparison.md` |
| Inception pretrained model with PyTorch | `notebooks/image_classification/Inception_Pytorch_Pretrained.ipynb` |
| LeNet5 on MNIST | `notebooks/image_classification/LeNet5_with_MNIST_Keras.ipynb` |
| ResNet transfer learning on Rock Paper Scissors | `notebooks/image_classification/ResNet_Transfer_RockPaperScissors.ipynb` |
| ResNet pretrained model with Keras | `notebooks/image_classification/Resnet_Pretrained_Keras.ipynb` |
| VGG16 architecture notes | `notebooks/image_classification/VGG 16.pdf` |
| VGG pretrained model with Keras | `notebooks/image_classification/VGG_Keras_Pretrained_Model.ipynb` |
| VGG transfer learning | `notebooks/image_classification/VGG_Transfer_Learning_Keras.ipynb` |
| MNIST basics | `notebooks/basics/MNIST.ipynb` |
| RGB image basics | `notebooks/basics/RGB_img.ipynb` |
| CNN from scratch with MNIST | `notebooks/basics/Training_CNN_from_Scratch_with_MNIST_Keras.ipynb` |

## Practice Snapshots

<p align="center">
  <img src="assets/alexnet-cifar-output.png" alt="AlexNet CIFAR output" width="360">
  <img src="assets/inception-flowers-output.png" alt="Inception flowers output" width="360">
</p>

<p align="center">
  <img src="assets/resnet-rps-output.png" alt="ResNet Rock Paper Scissors output" width="360">
  <img src="assets/rgb-image-output.png" alt="RGB image notebook output" width="360">
</p>

## Folder Map

- `notebooks/basics/` - MNIST, RGB image basics, and CNN from scratch
- `notebooks/image_classification/` - AlexNet, LeNet5, VGG, ResNet, and Inception notebooks
- `assets/` - images used in this README, taken from my own practice files

## Run It

```bash
pip install numpy pandas matplotlib tensorflow torch torchvision pillow jupyter
jupyter notebook
```

Some notebooks may need extra setup depending on the model. Classic deep learning behavior: first it asks for packages, then it asks for patience.

## Links

- Repo: https://github.com/Siddharth-k7/Image-classification
- TensorFlow docs: https://www.tensorflow.org/tutorials
- PyTorch docs: https://pytorch.org/tutorials/
- Live demo: not hosted; the notebook outputs and GIF above are the demo.
