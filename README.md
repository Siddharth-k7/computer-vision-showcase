# Computer Vision Practice

This repo is my small computer vision shelf: CNNs, transfer learning, image basics, and a few experiments where the model looked at pixels and I looked at the loss curve with trust issues.

<p align="center">
  <img src="assets/cv-practice-reel.gif" alt="Computer vision practice animation" width="760">
</p>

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
