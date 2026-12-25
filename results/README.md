# TS-1M results

[Overview](../README.md) · [Model variants](../doc/resources.md#model-variants) · [Interactive tables](https://guoyangzhao.github.io/projects/ts1m/#benchmark)

These files transcribe the revised manuscript and supplement. The table numbers refer to that revision. They may differ from the public preprint. The CSV files contain reported aggregate scores. They do not include per-image predictions or independent reruns.

| Source | CSV | Rows | One row per |
|---|---|---:|---|
| Table 4 | [Overall](overall.csv) | 23 | Model |
| Table 5 | [Transfer](transfer.csv) | 23 | Model across ten targets |
| Table 6 | [Rare classes](rare.csv) | 46 | Model and test-count threshold |
| Table 7 | [Low clarity](low-clarity.csv) | 23 | Model |
| Table 8 | [Semantic prompts](prompts.csv) | 60 | Model, tuning setting and inference text |
| Table 9 | [Efficiency](efficiency.csv) | 23 | Model |
| Supplementary Table 1 | [Field study](field-study.csv) | 34 | Registered sign |

CSV columns ending in `_pct` use percentages. For example, 0.9668 in Table 4 is 96.68 in the CSV. Precision, recall and F1 are macro-averages. The `delta_pp` column gives the reported Top-1 difference from ResNet50 in percentage points, with zero for the baseline. We preserve the printed differences, including the five transfer entries that differ by 0.01 point from subtraction using the displayed averages.

## Overall recognition

The fixed training and test partitions contain 1,033,947 and 233,611 samples respectively. Both counts include offline augmentation. Each original crop stays with its variants. Parameters are in millions, and computational cost is in GFLOPs for the evaluated configuration. BLIP retrieves candidates from the full vocabulary and reranks the top 50. All test images contribute to its scores.

![Table 4. Classification scores, parameter counts and computation](../doc/fig/result-1.png)

## Transfer

For each regional target, fine-tuning excludes all images from the target dataset and the same region in other sources, including derived augmentations. For the globally distributed MTSD, the exclusion applies to the entire MTSD source. These exclusions apply to downstream training. Pretraining overlap cannot be ruled out.

The manuscript reports a test-image-weighted mean across targets. The CSV retains that value. Recomputing the weighted mean requires the evaluation counts for each target.

![Table 5. Top-1 accuracy under target holdout](../doc/fig/result-2.png)

## Rare classes

The `test_images_per_class_lt` column gives an exclusive upper bound on the number of test images per category. The thresholds define nested subsets. A class with exactly 40 test images appears only in the subset with threshold 50. Do not pool these two rows.

![Table 6. Performance on both rare-class subsets](../doc/fig/result-3.png)

## Low clarity

The low-clarity subset uses original crop resolution below 30 × 30 pixels. Selection precedes resizing. Its category mix may differ from the full test split.

<img src="../doc/fig/result-4.png" width="540" alt="Table 7. Accuracy and macro metrics on small crops">

## Semantic prompts

Each of five models has three fine-tuning settings and four inference prompts. All inference prompts contain the class name. The other fields add the scenario, the rules or both. The zero-shot setting omits TS-1M fine-tuning.

Compare rows within this experiment. SigLIP2 uses image–text pairs here, while the standard benchmark uses a visual encoder and a linear classifier. Qwen3.5 selects from five retrieved candidates here and generates a class name in the standard benchmark. BLIP-2 participates in the standard benchmark only.

![Table 8. Five models under twelve prompt and tuning combinations](../doc/fig/result-5.png)

## Efficiency

Training time is the mean hours per epoch on four NVIDIA A100 PCIe GPUs with 40 GB each. Inference throughput on one RTX 5090 covers crop classification only. Detection, tracking and map registration are excluded.

<img src="../doc/fig/result-6.png" width="540" alt="Table 9. Training cost and inference throughput">

## Training curves

Each pair shows training loss in red and validation Top-1 accuracy in blue for one run. Supervised models train for 40 epochs, self-supervised encoders for 30 and vision-language models for 20. The loss axes for CLIP, BLIP, BLIP-2 and LLaVA use iterations or processed samples. Compare the trajectory within each run because the objectives and scales vary.

![Training and validation plots for all 23 models](../doc/fig/training-curves.png)

[View individual curves](https://guoyangzhao.github.io/projects/ts1m/#training)

## Field study

The [illustrated records](../doc/field-study.md) pair the 34 map IDs with the original crops, scene descriptions, predicted categories and generated rules. Paths in `field-study.csv` are relative to the repository root. The rule text records model outputs and has not been validated as driving guidance.
