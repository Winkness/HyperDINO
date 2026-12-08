# HyperDINO
<div align="center">

<h1>HyperDINO: Towards Limited Data Hyperspectral Image Classification by Parameter-Efficient Transfer Learning</h1>
<div>
    <h4 align="center"> 
        • <a href="https://www.sciencedirect.com/science/article/pii/S0925231226031413" target='_blank'>[Paper]</a> • <a href="https://github.com/Winkness/HyperDINO.git" target='_blank'>[Code]</a> • 
    </h4>
</div>
</div>

![framework](./Hyperdino.jpg)
# News
- 2026/12/8 The code has been sorted out and uploaded.
- 2026/11/19 The article was accepted by Neurocomputing.
  
# Requirements
Verified environment:

| Item | Version / Spec |
|---|---|
| Python | 3.12 (Ubuntu 22.04) |
| PyTorch | 2.5.1 |
| CUDA | 12.4 |

Dependencies:

```bash
pip install -r requirements.txt
```

# Clone Repository
```shell
git clone https://github.com/Winkness/HyperDINO.git
cd HyperDINO
```
# Get Started Quickly
```bash
conda create -n HyperDINO python=3.12 -y
conda activate HyperDINO
pip install -r requirements.txt
```

# Datasets
- [WHU-Hi-LongKou (LK)](https://rsidea.whu.edu.cn/resource_WHUHi_sharing.htm)
- [University of Pavia (PU)](https://huggingface.co/datasets/danaroth/pavia/tree/main)
- [Salinas (SA)](https://huggingface.co/datasets/danaroth/salinas/tree/main)
- [Houston (HU)](https://www.grss-ieee.org/community/technical-committees/2013-ieee-grss-data-fusion-contest/)

The `.mat` files are not distributed with the repository. Place them under `./dataset/<DatasetName>/` following the keys in `configs/config.yaml`:

| Dataset key | Short name | Image file | Ground-truth file |
|---|---|---|---|
| Houston | HU | `./dataset/Houston/Houston.mat` | `./dataset/Houston/Houston_gt.mat` |
| PaviaU | PU | `./dataset/PaviaU/PaviaU.mat` | `./dataset/PaviaU/PaviaU_gt.mat` |
| Salinas | SA | `./dataset/Salinas/Salinas.mat` | `./dataset/Salinas/Salinas_gt.mat` |
| WHU-Hi-LongKou | LK | `./dataset/WHU-Hi-LongKou/WHU_Hi_LongKou.mat` | `./dataset/WHU-Hi-LongKou/WHU_Hi_LongKou_gt.mat` |
| WHU-Hi-HanChuan | — | `./dataset/WHU-Hi-HanChuan/WHU_Hi_HanChuan.mat` | `./dataset/WHU-Hi-HanChuan/WHU_Hi_HanChuan_gt.mat` |
| KSC | — | `./dataset/KSC/KSC.mat` | `./dataset/KSC/KSC_gt.mat` |

Each `.mat` file should expose the data matrix under key `data` and the label matrix under key `groundT`.

### Pretrained DINOv3 backbone

Download the pretrained DINOv3 ViT-L/16 weights and place them under `./dinov3-main/`, matching the paths in `configs/config.yaml`:

```
./dinov3-main/dinov3_vitl16_pretrain_sat493m-eadcf0ff.pth
```

## Preprocessing Datasets

No separate preprocessing script is required. During each run, the pipeline automatically performs:

- fixed per-class sampling (20 labeled samples per class, seed 42);
- spectral standardization on the training set;
- PCA spectral denoising (up to 64 components, 0.995 variance ratio);
- three-view spectral representation (standardized raw spectrum, first-order derivative, L2-normalized spectrum);
- reflect-padded 13×13 patch extraction.

## Train

```bash
# Houston (HU)
CUDA_VISIBLE_DEVICES=0 python main.py --config ./configs/config.yaml --dataset Houston

# Pavia University (PU)
CUDA_VISIBLE_DEVICES=0 python main.py --config ./configs/config.yaml --dataset PaviaU

# Salinas (SA)
CUDA_VISIBLE_DEVICES=0 python main.py --config ./configs/config.yaml --dataset Salinas

# WHU-Hi-LongKou (LK)
CUDA_VISIBLE_DEVICES=0 python main.py --config ./configs/config.yaml --dataset WHU-Hi-LongKou
```

`--dataset` must match a key under `datasets` in `configs/config.yaml`.

## Test

Training and evaluation share the same entry point (`main.py`). During training, the model is evaluated on the test set every `test_interval` epochs and the best checkpoint is saved. After training, the best checkpoint is loaded automatically and the final OA / AA / Kappa scores and the classification map are produced.

Outputs:

| Output | Path |
|---|---|
| Metric log (OA / AA / Kappa, per-class accuracy) | `./result/<DatasetName>_result.txt` |
| Best checkpoint | `./result/best_model_<DatasetName>.pth` |
| Classification map | `./visualization/<DatasetName>_visualization.png` |

## Project Structure

```
HyperDINO/
├── configs/
│   └── config.yaml          # all hyper-parameters and dataset paths
├── dataload/                # dataset loading, preprocessing, patch sampling
├── models/
│   ├── backbones.py         # DINOv3 backbone + SCA adapter
│   └── fusion_classifier.py # SS-MCFM fusion head and classifier
├── ToolsMamba/              # Mamba/SSM building blocks
├── utils/                   # seed, metrics, logging, visualization
├── main.py                  # training + evaluation entry point
├── requirements.txt
└── README.md
```

## Main Hyper-parameters

| Parameter | Value |
|---|---|
| Labeled samples per class | 20 |
| Patch size | 13×13 |
| Batch size | 128 (test batch 2048) |
| Max epochs | 200 (warmup 15) |
| Optimizer | AdamW, lr 2.0e-4, weight decay 1.0e-4 |
| Label smoothing | 0.1 |
| Random seed | 42 |

# Citation

If you find HyperDINO useful in your research or refer to the provided baseline results, please star ⭐ this repository and consider citing
```
@article{JING2026135743,
title = {HyperDINO: Towards limited data hyperspectral image classification by parameter-efficient transfer learning},
journal = {Neurocomputing},
pages = {135743},
year = {2026},
issn = {0925-2312},
doi = {https://doi.org/10.1016/j.neucom.2026.135743},
url = {https://www.sciencedirect.com/science/article/pii/S0925231226031413}
}  
```
# Acknowledgement
## Pretrained Model
- [DINOV3](https://github.com/facebookresearch/dinov3.git)
## Datasets
- [WHU-Hi-LongKou (LK)](https://rsidea.whu.edu.cn/resource_WHUHi_sharing.htm)
- [University of Pavia (PU)](https://huggingface.co/datasets/danaroth/pavia/tree/main)
- [Salinas (SA)](https://huggingface.co/datasets/danaroth/salinas/tree/main)
- [Houston (HU)](https://www.grss-ieee.org/community/technical-committees/2013-ieee-grss-data-fusion-contest/)
