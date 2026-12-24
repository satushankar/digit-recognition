# 02_notebooks: train and compare the models

One job: teach a neural network to read handwritten digits, and show why a CNN with augmentation is the right choice.

## Inputs
- `../01_data/MNIST/` (downloaded by the second cell)
- Optional: `../01_data/my_digit.jpg`, a photo of your own digit

## Steps in [digit_recognition.ipynb](digit_recognition.ipynb)
1. Setup and device (Apple GPU `mps`, NVIDIA `cuda` or `cpu`)
2. Get the data, split 55,000 train / 5,000 validation / 10,000 test
3. An image is a grid of numbers
4. OpenCV basics: resize, blur, threshold, contours, bounding box
5. Batches with `DataLoader`
6. First model: MLP
7. The training loop: forward, loss, zero_grad, backward, step
8. A CNN: convolution, pooling, dropout
9. Data augmentation
10. Compare: learning curves, normal and moved digits, pick the model
11. Confusion matrix and wrong guesses
12. What the model learned: filters, feature maps, model size
13. Read a photo of a handwritten digit

## Outputs
- Saved inside the notebook. The charts are also in [`../03_results/figures/`](../03_results/figures/).
- `../03_results/model/digit_cnn.pt`: the trained weights of the chosen model

## Check
Run all cells from top to bottom (about 2 minutes on an M-chip Mac). CNN + augmentation should reach about `0.99` test accuracy and about `0.96` on moved test digits.
