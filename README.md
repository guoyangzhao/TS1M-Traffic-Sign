# TS-1M

**Traffic Sign Recognition in Autonomous Driving: Dataset, Benchmark, and Field Experiment**

[Project page](https://guoyangzhao.github.io/projects/ts1m/) · [arXiv](https://arxiv.org/abs/2603.23034) · [Paper PDF](https://arxiv.org/pdf/2603.23034) · [Download](#download) · [Results and CSV files](results/README.md) · [Citation](#citation)

![TS-1M overview with traffic sign examples, four recognition challenges and the on-road experiment](doc/fig/teaser.png)

A stop sign can carry different text across countries. Two speed limits can differ by a single digit. TS-1M tests whether a model can recognize the same instruction across regions while preserving distinctions that change the meaning of a sign.

| Image samples | Categories | Models | Held-out datasets | Mapped signs |
|---:|---:|---:|---:|---:|
| 1,267,558 | 454 | 23 | 10 | 34 |

The sample count includes offline augmentation. This repository presents the revised manuscript’s results, which may differ from the linked arXiv preprint. It contains figures, tables and field-study examples. Training code, model weights and the full dataset are outside this repository.

## Download

[Google Drive](https://drive.google.com/drive/folders/1dmpK4e47-LO04K4gGyhBFgHF5t15fkus?usp=sharing) · [Baidu Netdisk](https://pan.baidu.com/s/1RGk0TLnSgfCjxEGOI-fZXg?pwd=fjsy) (code `fjsy`) · [Kaggle](https://www.kaggle.com/datasets/guoyangzhao/ts-1m-datset)

Use `class-mapping.txt` from the dataset distribution for class definitions and label order. The [repository license](LICENSE) covers software and documentation. Consult the original sources for terms governing their images.

## Dataset

The fixed split contains **1,033,947 training samples** and **233,611 test samples**. Each original image and all its augmented variants stay in the same partition. The four main groups are guidance (127 categories), warning (124), restriction (111) and prohibition (91). One additional category covers other signs.

![Geographic coverage, category distribution and original crop resolutions](doc/fig/dataset-statistics.png)

We review all 454 categories and merge labels that refer to the same instruction. We retain distinct speed limits, directions and vehicle restrictions. In the chart, “Regulatory” refers to the restriction group.

![How we collect images, extract sign crops, align labels and augment the dataset](doc/fig/dataset-bulid.png)

[Compare 22 datasets](doc/resources.md#dataset-comparison) · [View challenge examples](doc/fig/dataset-sample.png) · [Browse related research](doc/resources.md#related-work)

## Benchmark

We group models by pretraining supervision. The benchmark covers **11 supervised**, **6 self-supervised** and **6 vision-language** models. Each predicts a category from a sign crop. The standard comparison uses the full TS-1M test split.

![Representative supervised, self-supervised and vision-language approaches to recognition](doc/fig/modeling.png)

### Overall results

The top four models fall within **0.25 percentage points** in Top-1 accuracy. Their classification throughput ranges from **2 to 295 FPS** on a single RTX 5090. Precision, recall and F1 are macro-averaged. Bold values mark the best score in each column across all 23 models.

| Model | Top-1 (%) | Precision (%) | Recall (%) | F1 (%) | FPS |
|---|---:|---:|---:|---:|---:|
| DINOv3 | **96.68** | 94.90 | **93.74** | **93.64** | 260 |
| SigLIP2 | 96.64 | **95.24** | 93.19 | 93.51 | 295 |
| Qwen3.5 | 96.57 | 95.06 | 93.21 | 93.38 | 2 |
| MambaVision | 96.43 | 94.25 | 91.87 | 92.13 | 190 |
| CLIP | 95.33 | 93.10 | 90.84 | 91.13 | 294 |
| MobileNetV3 | 92.65 | 88.76 | 86.53 | 86.28 | **446** |

[All 23 models](results/overall.csv) · [Model variants](doc/resources.md#model-variants) · [Efficiency](results/efficiency.csv) · [Interactive comparison](https://guoyangzhao.github.io/projects/ts1m/#benchmark)

### Four challenge suites

| Evaluation | Protocol | Finding |
|---|---|---|
| [Transfer](results/transfer.csv) | Fine-tune separately for each of ten held-out targets. Exclude the target region as well for regional datasets. | DINOv3 leads on TT100K and RTSD. SigLIP2 leads on TurkeyTS and MTSD. |
| [Rare classes](results/rare.csv) | Select classes with fewer than 40 or 50 **test** images. | CLIP leads both subsets at **92.91%** and **92.56%** Top-1 respectively. |
| [Low clarity](results/low-clarity.csv) | Select crops smaller than 30 × 30 pixels before resizing. | DINOv3 and SigLIP2 differ by 0.03 points in accuracy and 1.23 points in macro-recall. |
| [Semantic prompts](results/prompts.csv) | Test five vision-language models with class names, scenarios and rules. | Adding scenarios and rules only at inference lowers accuracy for all five models fine-tuned on class names alone. |

The prompt study uses separate configurations. LLaVA reaches **96.98%** with scenarios and rules during both fine-tuning and inference. Compare that score with its class-only baseline in the [prompt experiment](results/README.md#semantic-prompts).

### Visual analysis

The first and fourth rows show a speed limit and a pedestrian crossing. MambaVision responds broadly across the lower part of the speed-limit sign. SigLIP2 responds near the digits and rim.

![Grad-CAM responses to five traffic sign crops](doc/fig/vis-cam.png)

Each t-SNE panel projects test embeddings independently. DINOv3 has a diffuse projection despite leading the standard benchmark. Cluster locations cannot be compared directly across panels.

![Separate t-SNE projections for twelve models](doc/fig/vis-tsne.png)

[Training curves for all 23 models](results/README.md#training-curves) · [Interactive analysis](https://guoyangzhao.github.io/projects/ts1m/#analysis)

## On-road field study

Along a **1.4 km** campus route, the test vehicle used eight cameras and three 128-beam LiDARs. **SigLIP2** predicted a category for each sign crop. **Qwen3.5** generated a rule from the crop and a road-scene description. Camera–LiDAR registration linked both outputs to **34 sign locations** in the point cloud.

![Vehicle, campus route and sign locations in the semantic point cloud](doc/fig/real-world.png)

This case study illustrates map construction. It does not measure missed detections, localization error or the correctness of generated rules.

[Browse the 34 sign crops and outputs](doc/field-study.md) · [Field records (CSV)](results/field-study.csv) · [Interactive viewer](https://guoyangzhao.github.io/projects/ts1m/#real)

## Citation

If you use TS-1M, please cite the public preprint.

```bibtex
@misc{zhao2026traffic,
  title = {Traffic Sign Recognition in Autonomous Driving: Dataset, Benchmark, and Field Experiment},
  author = {Guoyang Zhao and Weiqing Qi and Kai Zhang and Chenguang Zhang and Zeying Gong and Zhihai Bi and Kai Chen and Benshan Ma and Ming Liu and Jun Ma},
  year = {2026},
  eprint = {2603.23034},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2603.23034}
}
```

Guoyang Zhao and Weiqing Qi contributed equally.

For the earlier work on cross-regional transfer, see [TSCLIP](https://github.com/guoyangzhao/TSCLIP) ([ICRA 2025 paper](https://arxiv.org/abs/2409.15077)).

```bibtex
@inproceedings{zhao2025tsclip,
  title = {{TSCLIP}: Robust {CLIP} Fine-Tuning for Worldwide Cross-Regional Traffic Sign Recognition},
  author = {Zhao, Guoyang and Ma, Fulong and Qi, Weiqing and Zhang, Chenguang and Liu, Yuxuan and Liu, Ming and Ma, Jun},
  booktitle = {2025 IEEE International Conference on Robotics and Automation (ICRA)},
  pages = {3846--3852},
  year = {2025},
  organization = {IEEE}
}
```

## Acknowledgements

We thank the dataset creators and model authors whose work made this comparison possible. The [resource index](doc/resources.md) lists dataset sources, upstream implementations and related research.
