# Datasets and related research

[Project overview](../README.md) · [Model variants](#model-variants) · [Related work](#related-work)

## Dataset comparison

The counts below follow Table 1 of the revised manuscript. They describe the respective datasets, not the image counts retained for each transfer evaluation. BC means British Columbia. TS-1M counts include offline augmentation.

| Dataset | Region | Classes | Semantic name | Examples | Year | Source |
|---|---|---:|:---:|---:|---:|---|
| STS | Sweden | 20 | Yes | 5,582 | 2011 | [Website](https://www.cvl.isy.liu.se/research/datasets/traffic-signs-dataset/) |
| LISA | USA | 47 | Yes | 7,855 | 2012 | [Website](https://git-disl.github.io/GTDLBench/datasets/lisa_traffic_sign_dataset/) |
| GTSRB | Germany | 43 | No | 51,839 | 2011 | [Website](https://benchmark.ini.rub.de/gtsrb_news.html) |
| BelgiumTS | Belgium | 62 | No | 7,125 | 2014 | [Kaggle](https://www.kaggle.com/datasets/abhi8923shriv/belgium-ts) |
| TT100K | China | 127 | No | 30,000 | 2016 | [Website](https://cg.cs.tsinghua.edu.cn/traffic-sign/) |
| RTSD | Russia | 106 | No | 105,509 | 2016 | [Website](https://graphics.cs.msu.ru/projects/traffic-sign-recognition.html) |
| BrazilianTS | Brazil | 33 | Yes | 3,351 | 2018 | [GitHub](https://github.com/hugos94/traffic-signs-database) |
| DFG | Slovenia | 200 | No | 13,239 | 2019 | [Website](https://www.vicos.si/resources/dfg/) |
| ARTS | USA | 175 | No | 36,187 | 2019 | [Website](https://swshah.w3.uvm.edu/vail/datasets.php) |
| CanadaTS | Canada | 39 | Yes | 204 | 2019 | [Kaggle](https://www.kaggle.com/datasets/stavanjoshi/road-signs-in-canada) |
| PolishTS | Poland | 92 | No | 21,044 | 2020 | [Kaggle](https://www.kaggle.com/datasets/kasia12345/polish-traffic-signs-dataset) |
| TurkeyTS | Turkey | 91 | No | 21,249 | 2020 | [Kaggle](https://www.kaggle.com/datasets/erdicem/traffic-sign-images-from-turkey) |
| MTSD | World | 313 | Yes | 206,388 | 2020 | [Website](https://www.mapillary.com/dataset/trafficsign) |
| TSCR | China | 10 | No | 6,348 | 2021 | [Kaggle](https://www.kaggle.com/datasets/wjybuqi/traffic-sign-classification-and-recognition/data) |
| CarlaTS | Germany | 8 | Yes | 2,977 | 2021 | [Kaggle](https://www.kaggle.com/datasets/sachsene/carla-traffic-signs-images) |
| IndonesiaTS | Indonesia | 21 | Yes | 1,800 | 2021 | [Kaggle](https://www.kaggle.com/datasets/cakrulgaming/indonesia-traffic-sign) |
| BC Signs | Canada | 8 | Yes | 2,217 | 2021 | [Kaggle](https://www.kaggle.com/datasets/angeliquecaballa/british-columbia-traffic-signs) |
| IndiaTS | India | 85 | Yes | 5,726 | 2022 | [Kaggle](https://www.kaggle.com/datasets/sarangdilipjodh/indian-traffic-signs-prediction85-classes) |
| CTSRD | China | 58 | No | 5,998 | 2023 | [Website](https://nlpr.ia.ac.cn/pal/trafficdata/recognition.html) |
| VNTS | Vietnam | 51 | No | 7,784 | 2023 | [Kaggle](https://www.kaggle.com/datasets/maitam/vietnamese-traffic-signs) |
| BanglaTS | Bangladesh | 13 | Yes | 8,386 | 2023 | [Kaggle](https://www.kaggle.com/datasets/tusher7575/traffic-sign-in-bangladesh) |
| PTSD | Iran | 43 | Yes | 16,421 | 2025 | [Kaggle](https://www.kaggle.com/datasets/saraparsaseresht/persian-traffic-sign-dataset-ptsd) |
| **TS-1M train** | World | 454 | Yes | 1,033,947 | 2026 | [Download](../README.md#download) |
| **TS-1M test** | World | 454 | Yes | 233,611 | 2026 | [Download](../README.md#download) |

## Model variants

The benchmark groups models by their pretraining supervision. The links below point to prior work and upstream implementations. The configuration column identifies the variant or adaptation used in the standard TS-1M benchmark.

| Model | Configuration | Pretraining | Reference | Resources |
|---|---|---|---|---|
| ResNet50 | ResNet-50 | supervised | [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) | [GitHub](https://github.com/KaimingHe/deep-residual-networks) |
| ResNet101 | ResNet-101 | supervised | [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) | [GitHub](https://github.com/KaimingHe/deep-residual-networks) |
| ResNeXt50 | ResNeXt-50 | supervised | [Aggregated Residual Transformations for Deep Neural Networks](https://arxiv.org/abs/1611.05431) | [GitHub](https://github.com/facebookresearch/ResNeXt) |
| ShuffleNetV2 | ShuffleNetV2 | supervised | [ShuffleNet V2: Practical Guidelines for Efficient CNN Architecture Design](https://arxiv.org/abs/1807.11164) | [GitHub](https://github.com/megvii-model/ShuffleNet-Series) |
| MobileNetV3 | MobileNetV3 Small | supervised | [Searching for MobileNetV3](https://arxiv.org/abs/1905.02244) | [GitHub](https://github.com/pytorch/vision/blob/main/torchvision/models/mobilenetv3.py) |
| EfficientNetV2 | EfficientNetV2 Small | supervised | [EfficientNetV2: Smaller Models and Faster Training](https://arxiv.org/abs/2104.00298) | [Website](https://github.com/google/automl/tree/master/efficientnetv2) · [GitHub](https://github.com/google/automl) |
| MobileViT | MobileViT Small | supervised | [MobileViT: Light-weight, General-purpose, and Mobile-friendly Vision Transformer](https://arxiv.org/abs/2110.02178) | [GitHub](https://github.com/apple/ml-cvnets) |
| EdgeNeXt | EdgeNeXt Base | supervised | [EdgeNeXt: Efficiently Amalgamated CNN-Transformer Architecture for Edge Devices](https://arxiv.org/abs/2206.10589) | [GitHub](https://github.com/mmaaz60/EdgeNeXt) |
| Vision Transformer | ViT-Base/16 | supervised | [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) | [Website](https://github.com/google-research/vision_transformer) · [GitHub](https://github.com/google-research/vision_transformer) |
| ConvNeXt | ConvNeXt Small | supervised | [A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545) | [GitHub](https://github.com/facebookresearch/ConvNeXt) |
| MambaVision | MambaVision-S | supervised | [MambaVision](https://doi.org/10.1109/CVPR52734.2025.02352) | [NVlabs](https://github.com/NVlabs/MambaVision) |
| MAE | ViT-B/16 | self-supervised | [Masked Autoencoders Are Scalable Vision Learners](https://arxiv.org/abs/2111.06377) | [GitHub](https://github.com/facebookresearch/mae) |
| SimMIM | Swin-Base/16 | self-supervised | [SimMIM: A Simple Framework for Masked Image Modeling](https://arxiv.org/abs/2111.09886) | [GitHub](https://github.com/microsoft/SimMIM) |
| DINO | ViT-B/16 | self-supervised | [Emerging Properties in Self-Supervised Vision Transformers](https://arxiv.org/abs/2104.14294) | [GitHub](https://github.com/facebookresearch/dino) |
| MoCoV3 | ResNet-50 | self-supervised | [An Empirical Study of Training Self-Supervised Vision Transformers](https://arxiv.org/abs/2104.02057) | [GitHub](https://github.com/facebookresearch/moco-v3) |
| SimCLR | ResNet-50 | self-supervised | [A Simple Framework for Contrastive Learning of Visual Representations](https://arxiv.org/abs/2002.05709) | [GitHub](https://github.com/google-research/simclr) |
| DINOv3 | ConvNeXt-S | self-supervised | [DINOv3](https://arxiv.org/abs/2508.10104) | [GitHub](https://github.com/facebookresearch/dinov3) |
| CLIP | ViT-B/16 (OpenCLIP) | vision-language | [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) | [GitHub](https://github.com/openai/CLIP) |
| BLIP | COCO retrieval, top-50 reranking | vision-language | [BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation](https://arxiv.org/abs/2201.12086) | [GitHub](https://github.com/salesforce/LAVIS) |
| BLIP-2 | ViT + OPT-2.7B | vision-language | [BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models](https://arxiv.org/abs/2301.12597) | [GitHub](https://github.com/salesforce/LAVIS) |
| LLaVA | LLaVA-v1.5-7B | vision-language | [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) | [Website](https://llava-vl.github.io/) · [GitHub](https://github.com/haotian-liu/LLaVA) |
| SigLIP2 | B/16 visual encoder + linear head | vision-language | [SigLIP 2](https://arxiv.org/abs/2502.14786) | [big_vision](https://github.com/google-research/big_vision) |
| Qwen3.5 | Qwen3.5-4B | vision-language | [Qwen3.5](https://qwen.ai/blog?id=qwen3.5) | [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) |

## Related work

The reading list covers four challenges in traffic sign recognition. Some papers address multiple challenges.

### Cross-region transfer

| Paper | Venue | Year | Link |
|---|---|---:|---|
| The Mapillary Traffic Sign Dataset for Detection and Classification on a Global Scale | ECCV | 2020 | [Website](https://arxiv.org/abs/1909.04422) |
| Sustainable and transferable traffic sign recognition for intelligent transportation systems | T-ITS | 2022 | [Website](https://ieeexplore.ieee.org/document/9931533) |
| Cross-Country Traffic Sign Understanding via Attention Enhanced Unsupervised Domain Adaptation | ICITE | 2023 | [Website](https://ieeexplore.ieee.org/document/10733849/) |
| SeqNet: Sequential networks for one-shot traffic sign recognition with transfer learning | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/10689469) |
| Indian Traffic Sign Detection and Classification Through a Unified Framework | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/10562197) |
| TSCLIP: Robust CLIP fine-tuning for worldwide cross-regional traffic sign recognition | ICRA | 2025 | [Website](https://ieeexplore.ieee.org/document/11127563) |

### Rare classes

| Paper | Venue | Year | Link |
|---|---|---:|---|
| Long-tailed traffic sign detection using attentive fusion and hierarchical group softmax | T-ITS | 2022 | [Website](https://ieeexplore.ieee.org/document/9870750) |
| Vehicle-mounted adaptive traffic sign detector for small-sized signs in multiple working conditions | T-ITS | 2023 | [Website](https://ieeexplore.ieee.org/document/10247097) |
| A More Balanced Loss-Reweighting Method for Long-Tailed Traffic Sign Detection and Recognition | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/10689462) |
| DK-Former: A Hybrid Structure of Deep Kernel Gaussian Process Transformer Network for Enhanced Traffic Sign Recognition | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/10623902) |
| Cross-Domain Few-Shot In-Context Learning For Enhancing Traffic Sign Recognition | ICIP | 2024 | [Website](https://ieeexplore.ieee.org/document/10647129) |

### Low clarity

| Paper | Venue | Year | Link |
|---|---|---:|---|
| Traffic-Sign Detection and Classification in the Wild | CVPR | 2016 | [Website](https://openaccess.thecvf.com/content_cvpr_2016/html/Zhu_Traffic-Sign_Detection_and_CVPR_2016_paper.html) |
| A Practical and Highly Optimized Convolutional Neural Network for Classifying Traffic Signs in Real-Time | IJCV | 2017 | [Website](https://link.springer.com/article/10.1007/s11263-016-0955-9) |
| DFR-TSD: A deep learning based framework for robust traffic sign detection under challenging weather conditions | T-ITS | 2021 | [Website](https://ieeexplore.ieee.org/document/9345465) |
| Evaluating and Bench-marking Object Detection Models for Traffic Sign and Traffic Light Datasets | ACCVW | 2022 | [Website](https://openaccess.thecvf.com/content/ACCV2022W/DLSOD/papers/Mishra_Evaluating_and_Bench-marking_Object_Detection_Models_for_Traffic_Sign_and_ACCVW_2022_paper.pdf) |
| GLARE: A Dataset for Traffic Sign Detection in Sun Glare | T-ITS | 2023 | [Website](https://ieeexplore.ieee.org/document/10197287) |
| Natural Light Can Also be Dangerous: Traffic Sign Misinterpretation Under Adversarial Natural Light Attacks | WACV | 2024 | [Website](https://ieeexplore.ieee.org/document/10483842) |
| A robust real-time anchor-free traffic sign detector with one-level feature | TETCI | 2024 | [Website](https://ieeexplore.ieee.org/document/10400064) |
| A Semi-Supervised Learning Framework Combining CNN and Multi-scale Transformer for Traffic Sign Detection and Recognition | IoT-J | 2024 | [Website](https://ieeexplore.ieee.org/document/10478909) |
| Traffic Sign Recognition Under Visual Perturbations: Shadows, Light Patches, and Simulated Obstructions | CVPRW | 2025 | [Website](https://openaccess.thecvf.com/content/CVPR2025W/SAIAD/papers/Khan_Traffic_Sign_Recognition_Under_Visual_Perturbations_Shadows_Light_Patches_and_CVPRW_2025_paper.pdf) |
| Attention-Aware Temporal Adversarial Shadows on Traffic Sign Sequences | CVPRW | 2025 | [Website](https://openaccess.thecvf.com/content/CVPR2025W/AdvML/html/MohajerAnsari_Attention-Aware_Temporal_Adversarial_Shadows_on_Traffic_Sign_Sequences_CVPRW_2025_paper.html) |

### Semantic understanding

| Paper | Venue | Year | Link |
|---|---|---:|---|
| Sustainable and transferable traffic sign recognition for intelligent transportation systems | T-ITS | 2022 | [Website](https://ieeexplore.ieee.org/document/9931533) |
| Traffic sign recognition based on semantic scene understanding and structural traffic sign location | T-ITS | 2022 | [Website](https://ieeexplore.ieee.org/document/9700482) |
| Traffic sign interpretation via natural language description | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/10609794) |
| Real-Time Text Detection With Similar Mask in Traffic, Industrial, and Natural Scenes | T-ITS | 2024 | [Website](https://ieeexplore.ieee.org/document/3485061) |
| TSCLIP: Robust CLIP fine-tuning for worldwide cross-regional traffic sign recognition | ICRA | 2025 | [Website](https://ieeexplore.ieee.org/document/11127563) |
| Mapillary Vistas Validation for Fine-Grained Traffic Signs: A Benchmark Revealing Vision-Language Model Limitations | ICCVW | 2025 | [Website](https://openaccess.thecvf.com/content/ICCV2025W/DataCV/html/Garg_Mapillary_Vistas_Validation_for_Fine-Grained_Traffic_Signs_A_Benchmark_Revealing_ICCVW_2025_paper.html) |
| SafeRoute: Enhancing Traffic Scene Understanding via a Unified Deep Learning and Multimodal LLM | ICCVW | 2025 | [Website](https://openaccess.thecvf.com/content/ICCV2025W/WDFM-AD/papers/Shaw_SafeRoute_Enhancing_Traffic_Scene_Understanding_via_a_Unified_Deep_Learning_ICCVW_2025_paper.pdf) |
| Driving by the Rules: A Benchmark for Integrating Traffic Sign Regulations into Vectorized HD Map | CVPR | 2025 | [Website](https://openaccess.thecvf.com/content/CVPR2025/html/Chang_Driving_by_the_Rules_A_Benchmark_for_Integrating_Traffic_Sign_CVPR_2025_paper.html) |
