# RailForm-60K

**RailForm-60K: A Satellite Imagery Dataset and a Geometry-Aware Method for Mapping Ground-Level and Elevated Railways**

## Overview

RailForm-60K is a high-resolution remote sensing dataset developed for railway semantic segmentation, with particular emphasis on distinguishing ground-level and elevated railway structures.

The dataset consists of 60,375 annotated remote sensing images with three semantic classes:

- Background
- Ground-level railway
- Elevated railway

The dataset provides pixel-level annotations to support railway infrastructure extraction and structural recognition from high-resolution remote sensing imagery.

## Dataset

A sample of 100 annotated image–mask pairs is available for preliminary access.

| Dataset | Number of Images | Availability |
| --- | ---: | --- |
| Sample Dataset | 100 | Available |
| Complete Dataset | 60,375 | Coming soon |

The 100 sample pairs were selected from the validation split used in the experiments. They cover 91 railway corridor names and include:

- 62 tiles with ground-level railway only
- 25 tiles containing both ground-level and elevated railway
- 13 tiles with elevated railway only

This is a validation-derived sample and is not a random sample from the complete 60,375-image dataset. It is intended for format inspection and preliminary qualitative evaluation, not for benchmarking against the full-test metrics reported in the paper.

Each image and its corresponding mask are 1024 × 1024 TIFF files with matching filenames, at a ground sampling distance (GSD) of 0.6 m. The masks are single-band TIFFs with the following pixel values:

| Pixel Value | Class |
| ---: | --- |
| 0 | Background |
| 16 | Ground-level railway |
| 19 | Elevated railway |

### Download

The sample dataset can be downloaded from Baidu Netdisk:

- **Baidu Netdisk:** [Download RailwayGZ_Sample100_20261221.zip](https://pan.baidu.com/s/153muuu_-vbLJzFE6GI_Fiw?pwd=rail)
- **Extraction code:** `rail`

The complete dataset will be publicly released upon acceptance of the associated paper.

## Source Code

The source code, including model implementation, training scripts, and inference scripts, will be publicly released upon acceptance of the associated paper.

## Release Plan

- [x] Project repository
- [x] Sample dataset (100 image–mask pairs)
- [ ] Complete dataset
- [ ] Model implementation
- [ ] Training and inference scripts

## Citation

Citation information will be provided upon publication of the associated paper.
