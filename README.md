# Malaria Cell Classification with a Custom CNN

A binary classifier that labels thin blood smear cell images as **Parasitized** or **Uninfected**.
**Educational project only. Not for medical diagnosis.**

## Highlights
- **Grouped split:** images are split by the patient/slide code in each filename, so one code never appears in both training and test. This gives a fairer estimate than a random split.
- **Recall-focused threshold:** a missed infection (false negative) can delay treatment. The threshold is chosen on the validation set, aiming for at least 98% recall and never above 0.5. The test set plays no part in the choice.
- **Grad-CAM:** heatmaps show which parts of a cell pushed the model toward "Parasitized".

## Dataset
[Cell Images for Detecting Malaria](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria) (27,558 balanced images, originally from the U.S. National Library of Medicine). Images are not included in this repository.

## Model
Four blocks of Conv2D, BatchNorm, ReLU and MaxPooling, then global average pooling, Dense(64), Dropout and a sigmoid output. Loss: binary cross-entropy. Training uses early stopping on validation loss.

## Results (test set: 3,726 cells, 1,676 parasitized)
| Threshold | Accuracy | Precision | Recall | F1 | False negatives | False positives |
|---|---|---|---|---|---|---|
| 0.50 | 95.63% | 97.49% | 92.66% | 95.01% | 123 | 40 |
| 0.11 (tuned) | 91.71% | 86.53% | 96.60% | 91.29% | 57 | 252 |

Precision, recall and F1 are for the Parasitized class.

Lowering the threshold caught 66 more infected cells (false negatives fell from 123 to 57), at the cost of 212 more false alarms. The threshold reached the 98% recall target on validation data but gave 96.6% on the test set, so a validation target is not a guarantee on new data.

## What I learned from missed cases
At threshold 0.11 the model missed 57 of 1,676 infected cells. I inspected five of them (scores 0.01 to 0.07):

- **Faint or tiny features:** none showed a bold, clearly stained parasite. Some had faint marks, and some had only a small speck at the cell edge.
- **Right place, low score:** in two cells the heatmap fell on a faint ring-like mark or darker patch, yet the score stayed low.
- **Edges and notches:** in three cells the strongest heatmap region was on the cell border. One of these cells showed no visible parasite to my non-expert eye.

Possible next steps are a higher input resolution, to keep small details, and an expert review of doubtful labels. Neither has been tested. Five examples cannot describe all 57 misses, and Grad-CAM colors are scaled per image, so a bright spot does not mean strong evidence.

## How to run
Open `detecting_malaria.ipynb` in Google Colab, select a GPU runtime and choose **Run all**.

## Limitations
Results are per cell, not per patient. The model has not been tested on images from other sources, microscopes or staining methods.
