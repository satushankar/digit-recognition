# 03_results: what the models scored

Copied from the notebook outputs. 5 epochs each, Adam, batch size 64.

| Model | Weights | Validation | Moved validation | Test | Moved test |
|---|---|---|---|---|---|
| MLP | 101,770 | 0.9724 | 0.4304 | 0.9758 | 0.4316 |
| CNN | 206,922 | 0.9906 | 0.6978 | 0.9899 | 0.7065 |
| **CNN + augmentation** | **206,922** | **0.9892** | **0.9492** | **0.9906** | **0.9574** |

"Moved" = the same digits turned up to 15°, shifted up to 15% and resized ±15% at random. The model is picked on moved validation accuracy, so the test set is only used for the final score.

The chosen model gets 94 of 10,000 test digits wrong. Its weights file is 812 KB; the 60,000 training images take 179 MB as numbers.

## Files
| File | Shows |
|---|---|
| [model/digit_cnn.pt](model/digit_cnn.pt) | the trained weights (load with `model.load_state_dict(torch.load(...))`) |
| [figures/first_16_digits.png](figures/first_16_digits.png) | sample training images |
| [figures/opencv_steps.png](figures/opencv_steps.png) | resize, blur, threshold, bounding box |
| [figures/augmentation_examples.png](figures/augmentation_examples.png) | one digit with 8 random changes |
| [figures/learning_curves.png](figures/learning_curves.png) | validation accuracy and loss per epoch |
| [figures/confusion_matrix.png](figures/confusion_matrix.png) | which digits get mixed up |
| [figures/wrong_guesses.png](figures/wrong_guesses.png) | test digits the model got wrong |
| [figures/conv_filters.png](figures/conv_filters.png) | the 16 learned first-layer filters and what they see |
| [figures/own_digit.png](figures/own_digit.png) | a drawn digit read after OpenCV clean-up |
