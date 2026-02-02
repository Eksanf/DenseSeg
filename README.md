# DenseSeg
Here is the updated README based on the IEEE TITS version:

```markdown
# Dense-Seg: A Ground Segmentation Method For Dense Point Clouds Based On Triangular Node Representation

**Status**: Code will be released upon paper acceptance.

## Overview
Dense-Seg is a real-time ground segmentation method designed for high-resolution LiDAR (128-channel and above). It addresses the limitations of existing algorithms that struggle with dense point clouds from high-resolution sensors. The method achieves **83.24% F1-score** and **80.12% mIoU** on the GOOSE dataset (128-channel) with **22ms** runtime on a single CPU.

## Key Contributions
- **Triangular Node Representation (TNR)**: Encodes 3D scenes into a regular triangular mesh to reduce search space and enable real-time processing
- **PCA-based Initial Segmentation**: Coarse ground/non-ground classification via plane fitting within each node
- **EFPN (Elevation Features of Point Clouds within Nodes)**: Utilizes height difference and variance to correct slope-induced misclassifications
- **GFAN (Geometric Features of Adjacent Nodes)**: Refines boundaries at plane intersections via conditional filtering using neighbor linearity

## Datasets
- **GOOSE**: 128-channel Velodyne Alpha Prime LiDAR, 10k scans with 64-class labels (primary benchmark)
- **SemanticKITTI**: 64-channel Velodyne HDL-64E, sequences 00-10 for validation

## Experimental Results

### GOOSE Dataset (128-channel)
| Method | Precision | Recall | F1 | mIoU | Runtime |
|--------|-----------|--------|-----|------|---------|
| Patchwork++ | 69.05 | 78.02 | 67.23 | 59.11 | 15.91ms |
| TRAVEL | 81.81 | 66.18 | 69.88 | 65.01 | 25.95ms |
| DipG-Seg | 86.98 | 62.81 | 70.89 | 68.77 | 37.49ms |
| **Dense-Seg** | **85.28** | **82.76** | **83.24** | **80.12** | **22.16ms** |

### SemanticKITTI (64-channel)
| Method | Precision | Recall | F1 | mIoU | Runtime |
|--------|-----------|--------|-----|------|---------|
| Patchwork++ | 87.74 | 97.96 | 92.46 | 86.64 | 29.22ms |
| DipG-Seg | 94.10 | 93.62 | 93.78 | 89.23 | 18.50ms |
| **Dense-Seg** | **96.66** | **97.09** | **97.12** | **91.34** | **18.76ms** |

## Requirements (Preview)
- C++17
- PCL 1.8.0
- Ubuntu 18.04
- CPU: Intel i5-11400H or equivalent

