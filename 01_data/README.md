# 01_data: raw digit images

The notebook downloads MNIST here on its first run (about 11 MB compressed, 65 MB unpacked). The data files are not in git, only this README.

## Source
- [MNIST](https://yann.lecun.com/exdb/mnist/) handwritten digits, LeCun, Cortes and Burges
- Downloaded with `torchvision.datasets.MNIST`
- Licence: CC BY-SA 3.0

## What lands here
| Path | What it is |
|---|---|
| `MNIST/raw/train-images-idx3-ubyte` | 60,000 training images, 28 x 28, gray |
| `MNIST/raw/train-labels-idx1-ubyte` | the digit (0 to 9) for each training image |
| `MNIST/raw/t10k-images-idx3-ubyte` | 10,000 test images |
| `MNIST/raw/t10k-labels-idx1-ubyte` | the digit for each test image |
| `my_digit.jpg` (optional) | a photo of your own handwritten digit, read in section 13 |

## Check
The second notebook cell prints `55000 train / 5000 validation / 10000 test`.
