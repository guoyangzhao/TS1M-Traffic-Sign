[![Awesome Logo](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![arXiv](https://img.shields.io/badge/arXiv-2603.23034-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2603.23034)
![Visitors](https://komarev.com/ghpvc/?username=guoyangzhao-TS1M-Traffic-Sign&label=Hello,%20Visitor%20&color=yellow&style=social)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-red.svg?style=flat)](https://github.com/guoyangzhao/TS1M-Traffic-Sign/pulls)

# :sunglasses: Traffic Sign Recognition in Autonomous Driving: Dataset, Benchmark, and Field Experiment

| <img width="100%" src="doc/fig/teaser.png"> |
|:-:|

This project presents **TS-1M**, a large-scale dataset and diagnostic benchmark for traffic sign understanding.

TS-1M contains **1,267,558 image samples across 454 categories**, including offline augmentation.
The benchmark covers **cross-region and cross-dataset transfer**, **rare classes**, **low-resolution crops**, and **semantic descriptions**.
In a field study, we associate sign predictions and generated traffic rules with 3D locations in a LiDAR map.


| | |
|:-:|:-|
| <img width="120px" src="doc/fig/ts-1m.png"> | **Unified Large-Scale Dataset**. 1M+ samples with standardized annotations across 454 categories, providing a consistent foundation for traffic sign recognition. |
| <img width="120px" src="doc/fig/definition.png"> | **Benchmark Across Model Paradigms**. We evaluate 11 supervised models, 6 self-supervised encoders and 6 vision-language models on the same test split. |
| <img width="120px" src="doc/fig/icon-challenge.png"> | **Challenge-Oriented Evaluation**. We hold out ten target datasets in separate runs and evaluate rare classes, small crops and semantic prompts. |
| <img width="120px" src="doc/fig/icon-real.png"> | **Field Experiment**. We map 34 signs along a 1.4 km route using SigLIP2 for classification and Qwen3.5 for rule generation. |
| | |

See the [paper](https://arxiv.org/abs/2603.23034) and [project page](https://guoyangzhao.github.io/projects/ts1m/). The results below follow the revised manuscript and may differ from the arXiv preprint.

## :inbox_tray: Dataset Download

TS-1M is now publicly available for research and academic use. You can access the dataset from the following platforms:

- [![Baidu Netdisk](https://img.shields.io/badge/Download-Baidu_Netdisk-blue?style=flat-square)](https://pan.baidu.com/s/1RGk0TLnSgfCjxEGOI-fZXg?pwd=fjsy)
- [![Google Drive](https://img.shields.io/badge/Download-Google_Drive-success?style=flat-square&logo=google-drive)](https://drive.google.com/drive/folders/1dmpK4e47-LO04K4gGyhBFgHF5t15fkus?usp=sharing)
- [![Kaggle](https://img.shields.io/badge/Download-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/guoyangzhao/ts-1m-datset)

> **Note:**  
> Please refer to the `class-mapping.txt` file for the full category definitions and class ordering.

### :books: Citation 

If you find this work helpful for your research, please kindly consider citing our papers:
```bibtex
@misc{zhao2026traffic,
      title={Traffic Sign Recognition in Autonomous Driving: Dataset, Benchmark, and Field Experiment}, 
      author={Guoyang Zhao and Weiqing Qi and Kai Zhang and Chenguang Zhang and Zeying Gong and Zhihai Bi and Kai Chen and Benshan Ma and Ming Liu and Jun Ma},
      year={2026},
      eprint={2603.23034},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2603.23034}, 
}
```
```bibtex
@inproceedings{zhao2025tsclip,
  title={TSCLIP: Robust CLIP fine-tuning for worldwide cross-regional traffic sign recognition},
  author={Zhao, Guoyang and Ma, Fulong and Qi, Weiqing and Zhang, Chenguang and Liu, Yuxuan and Liu, Ming and Ma, Jun},
  booktitle={2025 IEEE International Conference on Robotics and Automation (ICRA)},
  pages={3846--3852},
  year={2025},
  organization={IEEE}
}
```


### Table of Contents
- [**0. Background**](#background)
  - [Key Challenges](#key-challenges)
  - [Motivation](#motivation)
- [**1. Datasets**](#1-datasets)
  - [TS-1M Dataset](#one-ts-1m-dataset)
  - [Datasets Comparison](#two-datasets-comparison)
- [**2. Modeling**](#2-modeling)
  - [Classic Supervised Models](#one-classic-supervised-models)
  - [Self-Supervised Pretrained Models](#two-self-supervised-pretrained-models)
  - [Vision-Language Models](#three-vision-language-models)
- [**3. Research of Challenge Task**](#3-research-of-challenge-task)
  - [Cross-Region Recognition](#one-cross-region-recognition)
  - [Rare-Class Recognition](#two-rare-class-recognition)
  - [Low-Clarity Recognition](#three-low-clarity-recognition)
  - [Semantic Understanding](#four-semantic-understanding)
- [**4. Benchmark Results & Analysis**](#4-benchmark-results--analysis)
  - [Main Results](#one-main-results)
  - [Real-World Applications](#two-real-world-applications)
  - [Effect on Autonomous Driving](#three-effect-on-autonomous-driving)
- [**5. Acknowledgements**](#5-acknowledgements)


# Background

| | |
|:-:|:-|
| <img width="600px" src="doc/fig/ts-1m-cover.png"> | Traffic sign recognition plays a critical role in autonomous driving by providing essential cues for navigation and safety. Despite strong performance on standard benchmarks, existing models often struggle to generalize in real-world environments due to distribution shifts and visual variability. |
| | |


## Key Challenges

Real-world TSR remains challenging due to several factors:

- **Regional variation**: sign appearance and standards differ across countries  
- **Long-tail distribution**: many categories have limited samples  
- **Low-clarity conditions**: blur, distance, and occlusion degrade visual quality  
- **Semantic ambiguity**: similar appearances may imply different meanings  

These challenges highlight the gap between benchmark performance and real-world deployment.


## Motivation

Current datasets and evaluations often fail to capture these complexities, making it difficult to assess model robustness in realistic settings.  
A systematic benchmark is therefore needed to evaluate how models behave under distribution shifts, data imbalance, and degraded visual conditions.

<p align="center">
  <img src="doc/fig/dataset-sample.png" width="50%" alt="Traffic sign examples from TS-1M">
</p>

# 1. Datasets

### :one: TS-1M Dataset

TS-1M is a large-scale traffic sign dataset built by integrating multiple public datasets and web-collected samples into a unified benchmark.  
We align source labels by comparing sign graphics and traffic meanings. All 454 category definitions were reviewed manually. Signs that differ in numerical value, direction or vehicle restrictions retain distinct labels.

<p align="center">
  <img src="doc/fig/dataset-bulid.png" width="100%">
</p>

The paper reports **1,033,947 samples in the training pool** and **233,611 test samples**. Each original crop and its offline augmentations stay in the same partition. For the core benchmark, all 23 models share a fixed validation split drawn at random from 10% of the training pool.


<p align="center">
  <img src="doc/fig/dataset-statistics.png" width="95%">
</p>


### :two: Datasets Comparison

> :timer_clock: In chronological order, from the earliest to the latest.

| Dataset | Region | Classes | Semantic | Examples | Year | Source |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `STS` | Sweden | 20 | ✓ | 5,582 | 2011 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.cvl.isy.liu.se/research/datasets/traffic-signs-dataset/) |
| `GTSRB` | Germany | 43 | ✗ | 51,839 | 2011 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://benchmark.ini.rub.de/gtsrb_news.html) |
| `LISA` | USA | 47 | ✓ | 7,855 | 2012 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://git-disl.github.io/GTDLBench/datasets/lisa_traffic_sign_dataset/) |
| `BelgiumTS` | Belgium | 62 | ✗ | 7,125 | 2014 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/abhi8923shriv/belgium-ts) |
| `TT100K` | China | 127 | ✗ | 30,000 | 2016 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://cg.cs.tsinghua.edu.cn/traffic-sign/) |
| `RTSD` | Russia | 106 | ✗ | 105,509 | 2016 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://graphics.cs.msu.ru/projects/traffic-sign-recognition.html) |
| `BrazilianTS` | Brazil | 33 | ✓ | 3,351 | 2018 | [![GitHub](https://img.shields.io/badge/Data-GitHub-black?style=flat-square&logo=github)](https://github.com/hugos94/traffic-signs-database) |
| `DFG` | Slovenia | 200 | ✗ | 13,239 | 2019 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.vicos.si/resources/dfg/) |
| `ARTS` | USA | 175 | ✗ | 36,187 | 2019 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://swshah.w3.uvm.edu/vail/datasets.php) |
| `CanadaTS` | Canada | 39 | ✓ | 204 | 2019 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/stavanjoshi/road-signs-in-canada) |
| `PolishTS` | Poland | 92 | ✗ | 21,044 | 2020 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/kasia12345/polish-traffic-signs-dataset) |
| `TurkeyTS` | Turkey | 91 | ✗ | 21,249 | 2020 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/erdicem/traffic-sign-images-from-turkey) |
| `MTSD` | World | 313 | ✓ | 206,388 | 2020 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://www.mapillary.com/dataset/trafficsign) |
| `TSCR` | China | 10 | ✗ | 6,348 | 2021 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/wjybuqi/traffic-sign-classification-and-recognition/data) |
| `CarlaTS` | Germany | 8 | ✓ | 2,977 | 2021 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/sachsene/carla-traffic-signs-images) |
| `IndonesiaTS` | Indonesia | 21 | ✓ | 1,800 | 2021 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/cakrulgaming/indonesia-traffic-sign) |
| `BC Signs` | Canada | 8 | ✓ | 2,217 | 2021 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/angeliquecaballa/british-columbia-traffic-signs) |
| `IndiaTS` | India | 85 | ✓ | 5,726 | 2022 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/sarangdilipjodh/indian-traffic-signs-prediction85-classes) |
| `CTSRD` | China | 58 | ✗ | 5,998 | 2023 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://nlpr.ia.ac.cn/pal/trafficdata/recognition.html) |
| `VNTS` | Vietnam | 51 | ✗ | 7,784 | 2023 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/maitam/vietnamese-traffic-signs) |
| `BanglaTS` | Bangladesh | 13 | ✓ | 8,386 | 2023 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/tusher7575/traffic-sign-in-bangladesh) |
| `PTSD` | Iran | 43 | ✓ | 16,421 | 2025 | [![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/saraparsaseresht/persian-traffic-sign-dataset-ptsd) |
| **`TS-1M (Train)`** | **World** | **454** | **✓** | **1,033,947** | **2026** | 🚀 *Ours* |
| **`TS-1M (Test)`** | **World** | **454** | **✓** | **233,611** | **2026** | 🚀 *Ours* |


# 2. Modeling

We group the 23 models by pretraining supervision. For supervised and self-supervised models, we resize the shorter edge to 256 pixels and evaluate a 224 × 224 center crop. [Model architectures](doc/fig/modeling.png)

### :one: Classic Supervised Models

We replace each ImageNet classifier with a 454-way linear head and fine-tune the full network for 40 epochs using `mmpretrain` with 128 samples per GPU. MambaVision applies its classification head to the globally averaged final feature map.

| Model | Paper | Venue | Website | GitHub | 
|:-:|:-|:-:|:-:|:-:|
| ResNet-50 / ResNet-101   | [![arXiv](https://img.shields.io/badge/arXiv-1512.03385-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/1512.03385) Deep Residual Learning for Image Recognition | CVPR 2016       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/pytorch/vision?style=flat-square&logo=github)](https://github.com/KaimingHe/deep-residual-networks)|
| ResNeXt-50               | [![arXiv](https://img.shields.io/badge/arXiv-1611.05431-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/1611.05431) Aggregated Residual Transformations for Deep Neural Networks | CVPR 2017       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/facebookresearch/ResNeXt?style=flat-square&logo=github)](https://github.com/facebookresearch/ResNeXt) |
| ShuffleNetV2             | [![arXiv](https://img.shields.io/badge/arXiv-1807.11164-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/1807.11164) ShuffleNet V2: Practical Guidelines for Efficient CNN Architecture Design | ECCV 2018       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/megvii-model/ShuffleNet-Series?style=flat-square&logo=github)](https://github.com/megvii-model/ShuffleNet-Series) |
| MobileNetV3 Small | [![arXiv](https://img.shields.io/badge/arXiv-1905.02244-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/1905.02244) Searching for MobileNetV3 | ICCV 2019       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/pytorch/vision?style=flat-square&logo=github)](https://github.com/pytorch/vision/blob/main/torchvision/models/mobilenetv3.py) |
| EfficientNetV2 Small | [![arXiv](https://img.shields.io/badge/arXiv-2104.00298-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2104.00298) EfficientNetV2: Smaller Models and Faster Training | ICML 2021       | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/google/automl/tree/master/efficientnetv2) | [![GitHub](https://img.shields.io/github/stars/google/automl?style=flat-square&logo=github)](https://github.com/google/automl) |
| ConvNeXt Small | [![arXiv](https://img.shields.io/badge/arXiv-2201.03545-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2201.03545) A ConvNet for the 2020s | CVPR 2022       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/facebookresearch/ConvNeXt?style=flat-square&logo=github)](https://github.com/facebookresearch/ConvNeXt) |
| ViT-Base/16 | [![arXiv](https://img.shields.io/badge/arXiv-2010.11929-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2010.11929) An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale | ICLR 2021       | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://github.com/google-research/vision_transformer) | [![GitHub](https://img.shields.io/github/stars/google-research/vision_transformer?style=flat-square&logo=github)](https://github.com/google-research/vision_transformer) |
| MobileViT Small | [![arXiv](https://img.shields.io/badge/arXiv-2110.02178-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2110.02178) MobileViT: Light-weight, General-purpose, and Mobile-friendly Vision Transformer | ICLR 2022       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/apple/ml-cvnets?style=flat-square&logo=github)](https://github.com/apple/ml-cvnets) |
| EdgeNeXt Base | [![arXiv](https://img.shields.io/badge/arXiv-2206.10589-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2206.10589) EdgeNeXt: Efficiently Amalgamated CNN-Transformer Architecture for Edge Devices | ECCV W 2022     | -                                                                       | [![GitHub](https://img.shields.io/github/stars/mmaaz60/EdgeNeXt?style=flat-square&logo=github)](https://github.com/mmaaz60/EdgeNeXt) |
| MambaVision-S | [![Paper](https://img.shields.io/badge/Paper-CVPR_2025-blue?style=flat-square)](https://doi.org/10.1109/CVPR52734.2025.02352) MambaVision: A Hybrid Mamba-Transformer Vision Backbone | CVPR 2025 | - | [![GitHub](https://img.shields.io/github/stars/NVlabs/MambaVision?style=flat-square&logo=github)](https://github.com/NVlabs/MambaVision) |


### :two: Self-Supervised Pretrained Models

We fine-tune the encoder and classification head jointly for 30 epochs with 128 samples per GPU. SimCLR and MoCo v3 use ResNet-50, DINO and MAE use ViT-B/16, and SimMIM uses Swin-Base/16. DINOv3 uses the ConvNeXt-S student distilled from a ViT teacher. The classifier receives the normalized, globally pooled image representation.

| Model | Paper | Venue | Website | GitHub | 
|:-:|:-|:-:|:-:|:-:|
| SimCLR            | [![arXiv](https://img.shields.io/badge/arXiv-2002.05709-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2002.05709) A Simple Framework for Contrastive Learning of Visual Representations | ICML 2020       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/google-research/simclr?style=flat-square&logo=github)](https://github.com/google-research/simclr) |
| MoCo v3           | [![arXiv](https://img.shields.io/badge/arXiv-2104.02057-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2104.02057) An Empirical Study of Training Self-Supervised Vision Transformers | ICCV 2021       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/facebookresearch/moco-v3?style=flat-square&logo=github)](https://github.com/facebookresearch/moco-v3) |
| DINO             | [![arXiv](https://img.shields.io/badge/arXiv-2104.14294-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2104.14294) Emerging Properties in Self-Supervised Vision Transformers | ICCV 2021       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/facebookresearch/dino?style=flat-square&logo=github)](https://github.com/facebookresearch/dino) |
| MAE              | [![arXiv](https://img.shields.io/badge/arXiv-2111.06377-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2111.06377) Masked Autoencoders Are Scalable Vision Learners | CVPR 2022       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/facebookresearch/mae?style=flat-square&logo=github)](https://github.com/facebookresearch/mae) |
| SimMIM         | [![arXiv](https://img.shields.io/badge/arXiv-2111.09886-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2111.09886) SimMIM: A Simple Framework for Masked Image Modeling | CVPR 2022       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/microsoft/SimMIM?style=flat-square&logo=github)](https://github.com/microsoft/SimMIM) |
| DINOv3 ConvNeXt-S | [![arXiv](https://img.shields.io/badge/arXiv-2508.10104-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2508.10104) DINOv3 | arXiv 2025 | - | [![GitHub](https://img.shields.io/github/stars/facebookresearch/dinov3?style=flat-square&logo=github)](https://github.com/facebookresearch/dinov3) |


### :three: Vision-Language Models

We fine-tune each model for 20 epochs. CLIP ranks all 454 category texts. BLIP retrieves 50 texts from this vocabulary and reranks them. The SigLIP2 baseline uses a visual encoder and a 454-way linear head. BLIP-2, LLaVA and Qwen3.5 generate category names.

| Model | Paper | Venue | Website | GitHub | 
|:-:|:-|:-:|:-:|:-:|
| CLIP ViT-B/16 | [![arXiv](https://img.shields.io/badge/arXiv-2103.00020-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2103.00020) Learning Transferable Visual Models From Natural Language Supervision | ICML 2021       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/openai/CLIP?style=flat-square&logo=github)](https://github.com/openai/CLIP) |
| BLIP      | [![arXiv](https://img.shields.io/badge/arXiv-2201.12086-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2201.12086) BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation | ICML 2022       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/salesforce/LAVIS?style=flat-square&logo=github)](https://github.com/salesforce/LAVIS) |
| BLIP-2 OPT-2.7B | [![arXiv](https://img.shields.io/badge/arXiv-2301.12597-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2301.12597) BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models | ICML 2023       | -                                                                       | [![GitHub](https://img.shields.io/github/stars/salesforce/LAVIS?style=flat-square&logo=github)](https://github.com/salesforce/LAVIS) |
| LLaVA-v1.5-7B | [![arXiv](https://img.shields.io/badge/arXiv-2304.08485-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2304.08485) Visual Instruction Tuning | NeurIPS 2023    | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://llava-vl.github.io/) | [![GitHub](https://img.shields.io/github/stars/haotian-liu/LLaVA?style=flat-square&logo=github)](https://github.com/haotian-liu/LLaVA) |
| SigLIP2-B/16 | [![arXiv](https://img.shields.io/badge/arXiv-2502.14786-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2502.14786) SigLIP 2: Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features | arXiv 2025 | - | [![GitHub](https://img.shields.io/github/stars/google-research/big_vision?style=flat-square&logo=github)](https://github.com/google-research/big_vision) |
| Qwen3.5-4B | [Qwen3.5](https://qwen.ai/blog?id=qwen3.5) | Qwen 2026 | [Model card](https://huggingface.co/Qwen/Qwen3.5-4B) | - |


# 3. Research of Challenge Task

### :one: Cross-Region Recognition

> :timer_clock: In chronological order, from the earliest to the latest.

| Paper | Venue | Year | Link |
|:-|:-:|:-:|:-:|
||
| The Mapillary Traffic Sign Dataset for Detection and Classification on a Global Scale | ECCV | 2020 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://arxiv.org/abs/1909.04422) |
| Sustainable and transferable traffic sign recognition for intelligent transportation systems | T-ITS | 2022 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/9931533) |
| Cross-Country Traffic Sign Understanding via Attention Enhanced Unsupervised Domain Adaptation | ICITE | 2023 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10733849/) |
| SeqNet: Sequential networks for one-shot traffic sign recognition with transfer learning | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10689469) |
| Indian Traffic Sign Detection and Classification Through a Unified Framework | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10562197) |
| TSCLIP: Robust CLIP fine-tuning for worldwide cross-regional traffic sign recognition | ICRA | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/11127563) |
||

### :two: Rare-Class Recognition

> :timer_clock: In chronological order, from the earliest to the latest.

| Paper | Venue | Year | Link |
|:-|:-:|:-:|:-:|
||
| Long-tailed traffic sign detection using attentive fusion and hierarchical group softmax | T-ITS | 2022 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/9870750) |
| Vehicle-mounted adaptive traffic sign detector for small-sized signs in multiple working conditions | T-ITS | 2023 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10247097) |
| A More Balanced Loss-Reweighting Method for Long-Tailed Traffic Sign Detection and Recognition | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10689462) |
| DK-Former: A Hybrid Structure of Deep Kernel Gaussian Process Transformer Network for Enhanced Traffic Sign Recognition | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10623902) |
| Cross-Domain Few-Shot In-Context Learning For Enhancing Traffic Sign Recognition | ICIP | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10647129) |
||

### :three: Low-Clarity Recognition

> :timer_clock: In chronological order, from the earliest to the latest.

| Paper | Venue | Year | Link |
|:-|:-:|:-:|:-:|
||
| Traffic-Sign Detection and Classification in the Wild | CVPR | 2016 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content_cvpr_2016/html/Zhu_Traffic-Sign_Detection_and_CVPR_2016_paper.html) |
| A Practical and Highly Optimized Convolutional Neural Network for Classifying Traffic Signs in Real-Time | IJCV | 2017 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://link.springer.com/article/10.1007/s11263-016-0955-9) |
| DFR-TSD: A deep learning based framework for robust traffic sign detection under challenging weather conditions | T-ITS | 2021 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/9345465) |
| Evaluating and Bench-marking Object Detection Models for Traffic Sign and Traffic Light Datasets | ACCVW | 2022 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/ACCV2022W/DLSOD/papers/Mishra_Evaluating_and_Bench-marking_Object_Detection_Models_for_Traffic_Sign_and_ACCVW_2022_paper.pdf)
| GLARE: A Dataset for Traffic Sign Detection in Sun Glare | T-ITS | 2023 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10197287) |
| Natural Light Can Also be Dangerous: Traffic Sign Misinterpretation Under Adversarial Natural Light Attacks | WACV | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10483842) |
| A robust real-time anchor-free traffic sign detector with one-level feature | TETCI | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10400064) |
| A Semi-Supervised Learning Framework Combining CNN and Multi-scale Transformer for Traffic Sign Detection and Recognition | IoT-J | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10478909) |
| Traffic Sign Recognition Under Visual Perturbations: Shadows, Light Patches, and Simulated Obstructions | CVPRW | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/CVPR2025W/SAIAD/papers/Khan_Traffic_Sign_Recognition_Under_Visual_Perturbations_Shadows_Light_Patches_and_CVPRW_2025_paper.pdf) |
| Attention-Aware Temporal Adversarial Shadows on Traffic Sign Sequences | CVPRW | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/CVPR2025W/AdvML/html/MohajerAnsari_Attention-Aware_Temporal_Adversarial_Shadows_on_Traffic_Sign_Sequences_CVPRW_2025_paper.html) |
||

### :four: Semantic Understanding

> :timer_clock: In chronological order, from the earliest to the latest.

| Paper | Venue | Year | Link |
|:-|:-:|:-:|:-:|
||
| Sustainable and transferable traffic sign recognition for intelligent transportation systems | T-ITS | 2022 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/9931533) |
| Traffic sign recognition based on semantic scene understanding and structural traffic sign location | T-ITS | 2022 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/9700482) |
| Traffic sign interpretation via natural language description | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/10609794) |
| Real-Time Text Detection With Similar Mask in Traffic, Industrial, and Natural Scenes | T-ITS | 2024 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/3485061) |
| TSCLIP: Robust CLIP fine-tuning for worldwide cross-regional traffic sign recognition | ICRA | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://ieeexplore.ieee.org/document/11127563) |
| Mapillary Vistas Validation for Fine-Grained Traffic Signs: A Benchmark Revealing Vision-Language Model Limitations | ICCVW | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/ICCV2025W/DataCV/html/Garg_Mapillary_Vistas_Validation_for_Fine-Grained_Traffic_Signs_A_Benchmark_Revealing_ICCVW_2025_paper.html) |
| SafeRoute: Enhancing Traffic Scene Understanding via a Unified Deep Learning and Multimodal LLM | ICCVW | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/ICCV2025W/WDFM-AD/papers/Shaw_SafeRoute_Enhancing_Traffic_Scene_Understanding_via_a_Unified_Deep_Learning_ICCVW_2025_paper.pdf) |
| Driving by the Rules: A Benchmark for Integrating Traffic Sign Regulations into Vectorized HD Map | CVPR | 2025 | [![Website](https://img.shields.io/badge/Link-yellow?style=flat-square&logo=gitbook)](https://openaccess.thecvf.com/content/CVPR2025/html/Chang_Driving_by_the_Rules_A_Benchmark_for_Integrating_Traffic_Sign_CVPR_2025_paper.html) |
||


# 4. Benchmark Results & Analysis

### :one: Main Results

We evaluate 23 models on the same 233,611 test samples. Table 4 reports Top-1 accuracy, macro-averaged precision, recall and F1, parameter counts and GFLOPs. The last column gives the Top-1 difference from ResNet-50 in percentage points.

**DINOv3** achieves the highest Top-1 accuracy (96.68%) and macro-F1 (93.64%). **SigLIP2** achieves the highest macro-precision (95.24%) and ranks second in Top-1 accuracy (96.64%).

<p align="center">
  <img src="doc/fig/result-1.png" width="100%">
</p>

| Evaluation | Protocol | Reported result |
|:--|:--|:--|
| [Cross-region and cross-dataset transfer](doc/fig/result-2.png) | Fine-tune separately for each target, excluding the target source and, for the nine regional targets, all other images from the same region. | DINOv3 reaches 99.10% on TT100K and SigLIP2 reaches 92.10% on MTSD. |
| [Rare classes](doc/fig/result-3.png) | Run inference separately on two nested subsets of classes with fewer than 40 or fewer than 50 test images. | CLIP reaches 92.91% and 92.56% Top-1 on the two subsets, respectively. |
| [Low clarity](doc/fig/result-4.png) | Select original crops smaller than 30 × 30 pixels before resizing. | DINOv3 and SigLIP2 reach 94.50% and 94.47% Top-1, respectively. |
| [Semantic prompts](doc/fig/result-5.png) | Compare three tuning settings and four inference prompts for five models. | LLaVA reaches 96.98% Top-1 when both stages use class names, scenarios and rules. |
| [Efficiency](doc/fig/result-6.png) | Train on four NVIDIA A100 GPUs (40 GB each) and measure crop classification on one RTX 5090. | MobileNetV3 Small runs at 446 FPS, SigLIP2 at 295 FPS and DINOv3 at 260 FPS. |

#### Semantic descriptions in Table 8

We evaluate five models on the same test images and 454 categories. Each prompt contains the class name, optionally supplemented with the scenario, applicable rules or both. The class-only row after fine-tuning without descriptions reproduces Table 4.

| Model | Table 4 baseline | Full prompt at inference only | Full prompt at both stages | Change from baseline at both stages (pp) |
|:--|--:|--:|--:|--:|
| CLIP | 95.33% | 67.39% | 95.81% | +0.48 |
| BLIP | 94.48% | 66.42% | 94.78% | +0.30 |
| LLaVA | 94.06% | 83.73% | 96.98% | +2.92 |
| SigLIP2 | 96.64% | 94.51% | 96.42% | −0.22 |
| Qwen3.5 | 96.57% | 93.08% | 95.50% | −1.07 |

- **SigLIP2** uses the visual classifier for its Table 4 baseline. For zero-shot inference and prompts with descriptions, the model scores all 454 category texts using normalized image and text embeddings. Comparing the two full-prompt columns holds the scoring rule fixed.
- **Qwen3.5** receives a sign crop and a classification instruction. The model generates a category name directly. Scenario and rule descriptions change the instruction, and the same output mapping is used throughout.

With the full prompt at inference, fine-tuning with descriptions improves Top-1 accuracy for all five models relative to fine-tuning without descriptions. CLIP, BLIP and LLaVA also exceed their Table 4 baselines.

**Additional figures** · [Training curves](doc/fig/training-curves.png) · [t-SNE embeddings](doc/fig/vis-tsne.png) · [Grad-CAM maps](doc/fig/vis-cam.png)

### :two: Real-World Applications

We recorded a **1.4 km** campus route with eight cameras and three 128-beam LiDARs.

**SigLIP2** predicts the category of each sign crop. **Qwen3.5** generates a traffic rule from the crop and a description of the surrounding road scene. Camera–LiDAR registration associates these outputs with **34 sign locations** in the point cloud.

<p align="center">
  <img src="doc/fig/real-world.png" width="100%">
</p>


### :three: Effect on Autonomous Driving

Each mapped sign has a 3D location, a predicted category and a generated rule. A mapping system can use the location to retrieve nearby signs and the category to look up the corresponding entry in `class-mapping.txt`.


# 5. Acknowledgements

We thank the authors of the datasets, pretrained models and open-source implementations listed above.
