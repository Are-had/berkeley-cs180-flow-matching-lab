# Flow Matching on MNIST

PyTorch implementation of Flow Matching for MNIST image generation, starting with single-step denoising and progressing towards time-conditioned and class-conditioned generation.

Based on UC Berkeley's CS180 assignment: [Flow Matching from Scratch — Project 5B](https://cal-cs180.github.io/fa24/hw/proj5/partb_fm.html).

## Progress

- [x] U-Net building blocks
- [x] Single-step denoising U-Net
- [x] Training and validation on MNIST
- [x] Visualization of denoising results
- [ ] Time-conditioned U-Net
- [ ] Flow Matching training
- [ ] Sampling with Euler integration
- [ ] Class conditioning and classifier-free guidance

## Results

### Single-step denoising

U-Net trained to reconstruct clean MNIST images corrupted by Gaussian noise (σ = 0.5).

## Run

Open `notebooks/flow_matching_mnist.ipynb` in Google Colab (GPU recommended).

## Technologies

Python · PyTorch · Torchvision · Matplotlib