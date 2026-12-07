# Lightweight Object Detection for Privacy-Sensitive Regions in Social Images

Detecting **faces, license plates, location text and QR codes** in social-media images — on a consumer-grade GPU, without sacrificing accuracy.

Published in *Computing Technology and Automation* (《计算技术与自动化》), 2026, 45(2): 119–125.
DOI: [10.16339/j.cnki.jsjsyzdh.202602019](https://kns.cnki.net/kcms2/article/abstract?v=ztslYhGLiG5HBBtG021K9bXT1oE9MrVzdSu9Qt7xLVVtbNPR3PJwGfsDXADgVoVKXWSRRIGC0KqbC8IIoHOcBDIA04w8VTUJIdbJcw3kAKvNpaULqYG7iko81yaLBALBkUqPJ9SCFZRGls-fnN2Mkq0Ki0pa8s1_Wb9gXGzD_MM22zl9IbAuZg==)

---

## The problem

Images shared on social platforms routinely leak personal information: a face in a group photo, a plate in the background of a street shot, an address on a door plate, a QR code too small to notice. Manual review does not scale, and a detector that only runs on a datacenter GPU does not reach the reviewers who need it.

The goal of this work was a detector that a **ordinary graphics card can run**, while still catching the small and partially occluded regions that matter most.

## Method

Starting from YOLOv8n, three changes are applied in sequence:

| Step | Module | What it does |
|---|---|---|
| 1 | **GhostConv backbone** | Replaces dense convolution with cheap linear transforms of a small set of intrinsic feature maps, cutting computation |
| 2 | **EC2F** | Enhanced cross-channel feature interaction: keeps channel dimensionality while recovering the cross-channel exchange that backbone slimming removes |
| 3 | **ASFF** | Adaptive spatial feature fusion: learns per-level weights so multi-scale features are fused dynamically instead of concatenated |

Each module is added **one at a time** and evaluated separately, so the contribution of each step is visible.

## Results

### Ablation (paper Table 2)

| Model | mAP (%) | Recall (%) | F1 (%) | Precision (%) | GFLOPs |
|---|---|---|---|---|---|
| YOLOv8n (baseline) | 93.5 | 96.2 | 95.4 | 97.3 | 8.9 |
| + GhostConv | 92.2 | 95.4 | 94.3 | 85.4 | 7.2 |
| + GhostConv + EC2F | 93.4 | 97.3 | 96.9 | 87.6 | 8.5 |
| + GhostConv + EC2F + ASFF | **95.5** | **98.8** | **98.9** | **98.2** | **8.6** |

The interesting part is not the final number but the shape of the curve: GhostConv alone costs **11.9 points of precision** while barely moving mAP, and the two modules that restore it also spend back almost all of the saved computation. Final result: **0.3 GFLOPs saved, +2.0 mAP**.

### Comparison with other detectors (paper Table 3)

| Model | Precision (%) | Recall (%) | F1 (%) | mAP (%) |
|---|---|---|---|---|
| Faster-RCNN | 90.4 | 92.7 | 91.5 | 87.6 |
| SSD | 92.6 | 93.3 | 92.9 | 88.4 |
| YOLOv3 | 93.7 | 94.2 | 93.9 | 90.2 |
| YOLOv5 | 95.3 | 95.1 | 95.2 | 91.9 |
| YOLOv7 | 96.1 | 95.8 | 95.9 | 93.3 |
| **GEA-YOLOv8n (ours)** | **98.2** | **98.8** | **98.5** | **95.5** |

## Dataset

A purpose-built dataset (**FLPQ**) covering four privacy categories — face, license plate, location text, QR code — with a written annotation standard, multiple annotators and cross-review to reduce subjective bias. 4,000+ images in total. Class imbalance was handled with a weighted loss during training.

## Training setup

RTX 3060 6 GB · batch 8 · 120 epochs · 640×640 · SGD, momentum 0.937 · PyTorch + CUDA

## Repository contents

```
figures/    12 figures from the paper (architecture, modules, fusion structure, qualitative results)
```

The figures are the original vector files (PDF/EPS) used for typesetting.

## My contribution

I am the **fourth author** of this paper. My work covered:

- **Dataset construction** — annotation of roughly 2,500 of the 4,000+ images, category definition and cross-review;
- **Module integration and ablation** — wiring GhostConv / EC2F / ASFF into the YOLOv8n graph, and running the controlled comparison that produces Table 2;
- **Experimental infrastructure** — PyTorch + CUDA environment, training/validation runs, and the experiment log that made the ablations reproducible.

The paper is a team effort; this repository documents the part I can speak to in detail.

## Citation

```bibtex
@article{li2026privacy,
  title   = {基于轻量化和特征融合的隐私信息识别},
  author  = {李超良 and 翁昌豪 and 吴林远 and 胡贤燊},
  journal = {计算技术与自动化},
  volume  = {45},
  number  = {2},
  pages   = {119--125},
  year    = {2026},
  doi     = {10.16339/j.cnki.jsjsyzdh.202602019}
}
```
