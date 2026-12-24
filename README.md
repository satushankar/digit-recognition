<p align="center">
  <img src="_assets/banner.svg" alt="Digit Recognition: PyTorch CNN with augmentation, 99.1% test accuracy" width="100%">
</p>

# Handwritten Digit Recognition (PyTorch CNN)

Can a computer read a handwritten digit? This is my first computer vision and first deep learning project. I train three neural networks in PyTorch on the 70,000 MNIST digits, compare them, look inside the best one, and use OpenCV to read a digit from a photo.

**Open the notebook:** [02_notebooks/digit_recognition.ipynb](02_notebooks/digit_recognition.ipynb)

## How it works

```mermaid
flowchart LR
    A[70,000 digit images<br/>28 x 28 gray] --> B[Train 55k / validation 5k<br/>test 10k]
    B --> C[MLP]
    B --> D[CNN]
    B --> E[CNN + augmentation]
    C --> F[Pick on moved<br/>validation digits]
    D --> F
    E --> F
    F --> G[Final test score]
    F --> H[OpenCV: read a photo]
```

1. **An image is a grid of numbers.** Each digit is 28 x 28 pixels from 0 (black) to 1 (white).
2. **MLP:** flatten the grid to 784 numbers and pass them through two layers of neurons.
3. **CNN:** small 3 x 3 filters slide over the image and learn edges and strokes, then pooling shrinks the map.
4. **Augmentation:** every training image is turned, shifted and resized a little at random, so the model learns that a digit is the same digit wherever it is.
5. All three learn with the same loop: forward pass, cross-entropy loss, backpropagation, Adam step. Training runs on the Apple GPU (`mps`).

<p align="center">
  <img src="03_results/figures/first_16_digits.png" alt="First 16 training digits" width="100%">
</p>

## Results

| Model | Weights | Test accuracy | Moved test digits |
|---|---|---|---|
| MLP | 101,770 | 97.6% | 43.2% |
| CNN | 206,922 | 99.0% | 70.7% |
| **CNN + augmentation** | **206,922** | **99.1%** | **95.7%** |

On clean test digits the two CNNs are almost equal. The difference shows on **moved** digits (turned, shifted and resized, like real handwriting): the plain CNN drops to 70.7%, the CNN with augmentation keeps 95.7%. I pick the model on moved *validation* digits, so the test set is only used for the final score.

<p align="center">
  <img src="03_results/figures/learning_curves.png" alt="Validation accuracy and loss per epoch" width="100%">
</p>

<p align="center">
  <img src="03_results/figures/confusion_matrix.png" alt="Confusion matrix" width="400">
  <img src="03_results/figures/wrong_guesses.png" alt="Test digits the model got wrong" width="440">
</p>

94 of 10,000 test digits are wrong, and many of them are hard for a person too.

## What the model learned

<p align="center">
  <img src="03_results/figures/conv_filters.png" alt="The 16 first-layer filters and what each one sees" width="100%">
</p>

The 16 first-layer filters are only 3 x 3 numbers each. They learned to react to edges in different directions. The whole model is 206,922 numbers in an 812 KB file, while the training images take 179 MB: it keeps patterns, not the pictures.

## Reading a photo with OpenCV

<p align="center">
  <img src="03_results/figures/opencv_steps.png" alt="OpenCV steps: resize, blur, threshold, bounding box" width="100%">
  <img src="03_results/figures/own_digit.png" alt="A drawn digit read by the model" width="80%">
</p>

A photo is dark ink on white paper, not centred. OpenCV turns it into MNIST style: gray, blur, Otsu threshold (ink becomes white), crop to the ink, resize to 20 pixels and centre it in a 28 x 28 square. Put a photo of your own digit at `01_data/my_digit.jpg` and run the last cell.

All numbers: [03_results/README.md](03_results/README.md)

## Project structure

```
digit-recognition/
├── 01_data/          MNIST (downloaded by the notebook, not in git)
├── 02_notebooks/     the notebook, step by step
├── 03_results/       scores, figures and the trained weights
├── _assets/          README banner
└── requirements.txt
```

The numbers show the order: data, then the notebook, then the results. Each folder has its own README with its inputs, steps, outputs and a check.

## Run it

```bash
git clone https://github.com/satushankar/digit-recognition.git
cd digit-recognition
pip install -r requirements.txt
jupyter notebook 02_notebooks/digit_recognition.ipynb
```

The second cell downloads MNIST. Training takes about 2 minutes on an M-chip Mac, longer on a CPU.

## Data

[MNIST](https://yann.lecun.com/exdb/mnist/) handwritten digits (LeCun, Cortes and Burges), CC BY-SA 3.0.

## My ML projects

1. [Sentiment Analysis](https://github.com/satushankar/sentiment-analysis): text, supervised
2. [Online Shoppers Intention](https://github.com/satushankar/online-shoppers-intention): tabular, supervised, imbalanced classes
3. [Customer Segmentation](https://github.com/satushankar/customer-segmentation): unsupervised, K-Means
4. **Digit Recognition** (this one): computer vision, deep learning, CNN
