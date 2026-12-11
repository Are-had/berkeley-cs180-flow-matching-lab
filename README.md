# Flow Matching on MNIST

Implementation of a time-conditioned and class-conditioned U-Net trained with
flow matching to generate MNIST digits, written in PyTorch.

Based on the assignment "Flow Matching from Scratch" (Project 5B) of the
UC Berkeley CS180 course: https://cal-cs180.github.io/fa24/hw/proj5/partb_fm.html

## Content
- U-Net building blocks (Conv, DownConv, UpConv, Flatten, Unflatten)
- Single-step denoising U-Net
- Time-conditioned U-Net trained with flow matching
- Class-conditioned U-Net with classifier-free guidance
- Sampling with Euler integration

## Results


## Run
Open `notebooks/flow_matching_mnist.ipynb` in Google Colab (GPU recommended).