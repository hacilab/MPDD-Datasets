# MPDD: Multimodal Personality-Aware Depression Detection

Datasets and baseline code for the MPDD Challenge series, held at ACM Multimedia in 2025 and 2026.
MPDD studies depression detection in **young adults** and **older adults**, and pairs behavioural recordings with individual differences such as Big Five personality traits, demographics and health conditions.

**Project website:** https://hacilab.github.io/MPDD-Datasets.github.io/

![What each MPDD edition records](assets/mpdd_overview.png)

## Find what you need

| | MPDD 2025 | MPDD 2026 (MPDD-AVG) |
|---|---|---|
| **Baseline code** | [`MPDD-2025/`](MPDD-2025) | [`MPDD-AVG-2026/`](MPDD-AVG-2026) |
| **Paper** | [The First MPDD Challenge](https://dl.acm.org/doi/10.1145/3746027.3762020) (ACM MM 2025), [arXiv](https://arxiv.org/abs/2505.10034) | [MPDD-AVG](https://dl.acm.org/doi/10.1145/3767308.3836616) (ACM MM 2026) |
| **Dataset** | [Extracted features on Google Drive](https://drive.google.com/drive/folders/1k9zrSyuNVrRUa0NxuZZkxJVzEjDcniVH?usp=sharing) | [Hugging Face](https://huggingface.co/datasets/chasonfff/MPDD-AVG-2026) (gated) |
| **Web page** | [MPDD 2025](https://hacilab.github.io/MPDD-Datasets.github.io/2025/) | [MPDD-AVG 2026](https://hacilab.github.io/MPDD-Datasets.github.io/2026/) |

Both datasets require a signed license agreement. See [Get the dataset](#get-the-dataset).

## The two editions

### MPDD 2025

The first edition detects depression from interview and reading recordings combined with individual-difference information.

- **Subsets:** MPDD-Elderly (Track 1) and MPDD-Young (Track 2)
- **Modalities:** audio and video, plus personalized features
- **Tasks:** binary and ternary classification on both subsets, and quinary classification on MPDD-Elderly
- **Metrics:** accuracy and F1

### MPDD 2026 (MPDD-AVG)

The second edition adds **gait** recorded with wearable IMU sensors, and a PHQ-9 regression target.

- **Subsets:** MPDD-Elderly (110 participants) and MPDD-Young (110 participants)
- **Modalities:** audio, video and gait, plus personality information
- **Sub-tracks for each subset:** `A-V+P`, `A-V-G+P` and `G+P`
- **Tasks:** binary and ternary classification, each trained jointly with PHQ-9 regression
- **Metrics:** Macro-F1, CCC and Cohen's kappa

> In the code of both editions, `Track1` is the elderly subset and `Track2` is the young subset.

## Get the dataset

The data comes from real participants, so access is limited to academic research and every request is reviewed.

1. **Download and read** the [MPDD Dataset License Agreement (PDF)](MPDD_Dataset_License_Agreement.pdf).
2. **Sign it by hand.** The signatory must be a full-time faculty member or researcher.
3. **Email the signed agreement** to sstcneu@163.com, with fuchangzeng@qhd.neu.edu.cn in CC. For the 2026 dataset, also CC shangming@mails.neu.edu.cn and zhangyiming1@mails.neu.edu.cn. Say which edition you need.
4. **Open the data after approval:**
   - *2025:* use the [Google Drive folder](https://drive.google.com/drive/folders/1k9zrSyuNVrRUa0NxuZZkxJVzEjDcniVH?usp=sharing). It holds extracted features and not raw recordings.
   - *2026:* request access on the [Hugging Face page](https://huggingface.co/datasets/chasonfff/MPDD-AVG-2026). The organizers approve requests manually.

Do not redistribute the data, use it commercially, or try to identify participants.

## Run a baseline

```bash
git clone https://github.com/hacilab/MPDD-Datasets.git

# Choose one edition:
cd MPDD-Datasets/MPDD-2025          # then follow MPDD-2025/README.md
# cd MPDD-Datasets/MPDD-AVG-2026    # then follow MPDD-AVG-2026/README.md
```

The two baselines are independent. Use a separate environment for each one, and run every command from inside its own folder.

```text
MPDD-Datasets/
├── README.md                                 this page
├── MPDD_Dataset_License_Agreement.pdf        license agreement for both datasets
├── assets/                                   figures used on this page
├── MPDD-2025/                                baseline code for MPDD 2025
└── MPDD-AVG-2026/                            baseline code and checkpoints for MPDD-AVG 2026
```

## Cite

If you use the code or a dataset, please cite the paper for that edition.

```bibtex
@inproceedings{fu2025mpdd,
  title     = {The First {MPDD} Challenge: Multimodal Personality-aware Depression Detection},
  author    = {Fu, Changzeng and Fu, Zelin and Zhang, Qi and Kuang, Xinhe and Dong, Jiacheng and Su, Kaifeng and Su, Yikai and Shi, Wenbo and Yao, Junfeng and Zhao, Yuliang and Zhao, Shiqi and Wang, Jiadong and Song, Siyang and Liu, Chaoran and Yoshikawa, Yuichiro and Schuller, Bj{\"o}rn and Ishiguro, Hiroshi},
  booktitle = {Proceedings of the 33rd ACM International Conference on Multimedia},
  pages     = {13924--13929},
  year      = {2025},
  doi       = {10.1145/3746027.3762020}
}

@inproceedings{fu2026mpddavg,
  title     = {{MPDD-AVG}: Multimodal Personality-Aware Depression Detection via Audio-Visual Interview and Gait Analysis},
  author    = {Fu, Changzeng and Zhang, Yiming and Shang, Ming and Zhao, Shiqi and Meneses, Alexis and Luo, Zhaojie and Liu, Chaoran and Yoshikawa, Yuichiro and Ishiguro, Hiroshi and Schuller, Bj{\"o}rn},
  booktitle = {Proceedings of the 34th ACM International Conference on Multimedia},
  pages     = {17533--17537},
  year      = {2026},
  doi       = {10.1145/3767308.3836616}
}
```

## Earlier repositories

This repository brings together the two original ones, which remain online: [hacilab/MPDD](https://github.com/hacilab/MPDD) (2025) and [hacilab/MPDD-AVG-2026](https://github.com/hacilab/MPDD-AVG-2026) (2026).

## Contact

Email sstcneu@163.com or fuchangzeng@qhd.neu.edu.cn, or open an issue in this repository.
