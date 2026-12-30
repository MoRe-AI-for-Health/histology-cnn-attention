# Knowing when to ask a doctor

Tumour detection in colon tissue images, with a third answer besides "tumour" and "other": **"not sure, ask a doctor"**.

> Research and learning project on public data. **Not a medical device. Not for clinical use.**

## Main results (test set)

7,180 images from 50 patients who are not in the training data. 1,233 images are tumour.

| Model | AUROC | PR-AUC | Tumours missed | False alarms | Sent to doctor | Cost |
|---|---|---|---|---|---|---|
| Small CNN (from scratch) | 0.985 | 0.911 | 24 | 161 | 577 (8.0%) | 690 |
| Small CNN + colour augmentation | 0.992 | 0.975 | 39 | 56 | 426 (5.9%) | 659 |
| ResNet18 (fine-tuned) | 0.998 | 0.993 | 24 | 20 | 148 (2.1%) | 334 |
| **ViT-tiny (fine-tuned)** | **0.999** | **0.997** | **9** | 26 | **122 (1.7%)** | **177** |

"Tumours missed" counts tumour images that the model itself answered "other". Images sent to the doctor are not counted as missed.

The Vision Transformer was chosen for further use **before** the test was run, based on the colour test below. The test set was used once.

## The question

A model that must always answer yes or no hides its doubt. Here each image gets a calibrated probability, and the answer depends on the cost of each mistake.

| Probability of tumour | Answer |
|---|---|
| below 0.05 | other |
| 0.05 to 0.50 | not sure, ask a doctor |
| above 0.50 | tumour |

The limits follow from assumed costs: missed tumour 10, false alarm 1, doctor check 0.5. These are **assumptions, not clinical values**, and the doctor is assumed to be always right.

![Calibration of the small CNN, before and after](figures/calibration.png)

*Calibration of the small CNN on half of the validation set. Brier score 0.0202 before, 0.0133 after.*

## Colour stress test (validation set)

Laboratories stain and scan slides differently. I changed the colours of the validation images and counted missed tumours (of 1,432, limit 0.5, no retraining).

| Change | Small CNN | ResNet18 | ViT-tiny |
|---|---|---|---|
| none | 42 | 22 | 8 |
| darker | 1417 | 489 | 10 |
| brighter | 819 | 83 | 28 |
| faded | 1415 | 389 | 9 |
| bluer | 1388 | 577 | 57 |
| pinker | 811 | 330 | 26 |

A high score on unchanged images hid a serious weakness of the small CNN.

**Fix tried:** training the small CNN with random brightness, tint and fading. PR-AUC on darker images went from 0.239 to 0.967, and on unchanged images from 0.982 to 0.972. At the limit 0.5 it then missed many tumours, so its probabilities had to be calibrated again.

## Data

[PathMNIST](https://zenodo.org/records/10519652) (64 x 64 version) from MedMNIST, CC BY 4.0. Its source is [NCT-CRC-HE-100K and CRC-VAL-HE-7K](https://zenodo.org/records/1214456) by Kather, Halama and Marx, CC BY 4.0. Nine tissue types, turned into **tumour** (colorectal adenocarcinoma epithelium) or **other**.

| Set | Images | Use |
|---|---|---|
| Train | 89,996 | learning (14.3% tumour) |
| Validation | 10,004 | model choice, calibration |
| Test | 7,180 | final score only |

![Six examples of each tissue type](figures/tissue_types.png)

A model that sees only the mean and spread of the colours already reaches AUROC 0.770 and PR-AUC 0.315 on validation.

## Method

| Step | What |
|---|---|
| Small CNN | 3 blocks (32, 64, 128 filters), 93,825 weights, 5 epochs, 64 px |
| ResNet18 | ImageNet weights, new head; 1 epoch head only, then 3 epochs all layers, 128 px |
| ViT-tiny, patch 16 | pretrained on ImageNet-21k, then ImageNet-1k; same two phases, 128 px |
| Self-attention | written by hand in the notebook and checked against PyTorch |
| Calibration | Platt scaling on validation |
| Heat maps | cover one square at a time and measure the change in the tumour score |

Trained on a free Google Colab T4 GPU.

## Heat maps

![Occlusion heat maps](figures/heatmaps.png)

The maps are patchy and do not show one region that drives the decision. They should **not** be read as proof that the model looks at tumour cells.

## Limits

- One random seed. No mean and spread over several runs.
- Validation images come from the same slides as training images, so validation scores are optimistic.
- The source images have known colour and compression differences between tissue types ([Ignatov and Malivenko](https://arxiv.org/abs/2409.11546)). A model can use them as shortcuts.
- The colour changes are simulated. The augmentation is similar to the tested changes.
- The ViT was pretrained on a larger dataset than ResNet18, so these results do not show that attention itself is more robust.
- Small image patches only. No whole slides, no patient-level decision.

## Files

```text
notebooks/CNNproject.ipynb   the full work, with outputs
models/vit_best.pt           trained ViT-tiny weights
models/vit_config.json       calibration and decision limits
figures/heatmaps.png         occlusion maps
examples/                    a few test images
requirements.txt             library versions
```

## How to run

1. Open `notebooks/CNNproject.ipynb` in Google Colab.
2. Choose a T4 GPU.
3. Run the cells from the top. The data (about 1 GB) is downloaded on the first run and saved to your Google Drive.

## Author

Mohammad Rezaeian Nojani, MSc in AI for Health. Built as a learning project, with Claude Code as coding assistant.
