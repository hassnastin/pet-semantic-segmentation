# Robust and Efficient Pet Semantic Segmentation

A comparative deep learning study of U-Net, DeepLabV3+ and SegFormer-B0 using PyTorch and the Oxford-IIIT Pet dataset.

## Project Objectives

- Compare CNN-based and Transformer-based segmentation architectures.
- Evaluate segmentation accuracy and robustness under image degradation.
- Analyze computational efficiency and model complexity.
- Investigate the impact of data augmentation on robustness.

## Dataset

- Oxford-IIIT Pet Dataset
- 37 pet breeds
- 2,944 training images
- 736 validation images
- 3,669 test images
- Three segmentation classes: pet, background and boundary.

## Experimental Results

| Model | Test mIoU | Dice | Pixel Accuracy | Parameters |
|---|---:|---:|---:|---:|
| U-Net | 74.83% | 84.35% | 90.76% | 24.44M |
| DeepLabV3+ | 74.82% | 84.29% | 90.76% | 22.44M |
| SegFormer-B0 | 75.47% | 84.81% | 90.89% | 3.71M |

DeepLabV3+ achieved the highest validation mIoU, while SegFormer-B0 achieved the highest observed test mIoU.

## Key Findings

- SegFormer-B0 demonstrated the strongest observed robustness against blur, darkness and Gaussian noise.
- U-Net achieved the fastest measured inference speed.
- Data augmentation improved noise-condition mIoU from 53.83% to 69.92% in a separate controlled experiment.
- Results are limited to a single training seed and an eight-epoch training protocol.

## Experimental Visualization

![Augmentation comparison](experiment_results_V2/ablation_comparison.png)

## Project Files

- [Jupyter Notebook](pet_segmentation.ipynb)
- [Final Research Report](Pet_Segmentation_Report_Public.docx)
- [Experimental Results](experiment_results_V2/)

## Technologies

Python, PyTorch, Computer Vision, Deep Learning, Transfer Learning, Google Colab.

## Author

**Hassna STIN**

Computer Science and Technology — Southwest Petroleum University

Deep Learning Final Project — December 2026.
