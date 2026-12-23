<div align="center">

# 🍎 Apple 3D Vision Proof

### SfM · Multiview Geometry · Stereo & Monocular Depth · Tiny NeRF · Captured Photos · VGGT

**From pixels to geometry to neural rendering — seven proof projects plus a paper report, reconstructing, validating, measuring, and rendering 3D structure. Résumé v5.**

[![Status](https://img.shields.io/badge/status-v5%20%C2%B7%207%20projects-2ea44f?style=for-the-badge)](#-projects)
[![Matches](https://img.shields.io/badge/matches-97.3%25-0969da?style=for-the-badge)](#-metrics)
[![Multiview](https://img.shields.io/badge/multiview-0.63%20cm-8250df?style=for-the-badge)](#-metrics)
[![Stereo](https://img.shields.io/badge/stereo-90.4%25-d29922?style=for-the-badge)](#-metrics)
[![NeRF](https://img.shields.io/badge/Tiny%20NeRF-PSNR%2030.2%20dB-ff6b35?style=for-the-badge)](#-projects)
[![VGGT](https://img.shields.io/badge/VGGT-compare-6f42c1?style=for-the-badge)](#-projects)
[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b?style=for-the-badge)](paper-report.pdf)
[![Portfolio](https://img.shields.io/badge/Portfolio-R%C3%A9sum%C3%A9%20v5-111111?style=for-the-badge&logo=apple&logoColor=white)](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html)

[🎬 Demo](#-demo) · [📊 Metrics](#-metrics) · [🧩 Projects](#-projects) · [📄 Paper](#-paper-report) · [🏗️ Architecture](#%EF%B8%8F-architecture) · [👤 Portfolio / Résumé v5](#-portfolio--r%C3%A9sum%C3%A9-v5)

![Apple 3D Vision preview](assets/preview.png)

</div>

---

## 🆕 What's New in v5

- 📸 **Captured-Photo SfM** — SfM on independently captured photos
- 🧠 **VGGT Compare** — classical baseline vs learned VGGT evaluation
- 📄 **Paper Report** — full write-up as PDF
- 👤 **Résumé v5** — updated portfolio showcase

## 🎬 Demo

<div align="center">

![Orbit demo](assets/orbit.gif)

*Orbiting the reconstructed 3D result.*

</div>

## 📊 Metrics

| 🎯 Matches | 🔄 Rotation error | 📏 Median depth error | 📐 Multiview RMSE | 👁️ Stereo within 1 px |
| :---: | :---: | :---: | :---: | :---: |
| **97.3%** | **0.252°** | **1.83%** | **0.63 cm** | **90.4%** |

```text
Matches  ███████████████████░  97.3%
Stereo   ██████████████████░░  90.4%
```

| Project | Measured result |
| --- | --- |
| Real-Image SfM | 289/297 inliers (**97.3%**) · rotation error **0.252°** · median depth error **1.83%** · depth correlation **0.996** |
| Multiview + Bundle Adjustment | 900 points, 6 cameras · 3D RMSE **0.63 cm** · reprojection **0.61 px** |
| Stereo Depth | **90.4%** within 1 px of ground truth |
| Monocular Depth | AbsRel **0.150** (baseline 0.488) · correlation **0.941** · δ1 **0.78** |
| Tiny NeRF | PSNR **30.2 dB** · novel 2× zoom render |
| Captured-Photo SfM | See archive + paper report |
| VGGT Compare | See archive + paper report |

> [!NOTE]
> Measured, not claimed — metrics above are as reported in the live portfolio; captured/VGGT details are in the archives and paper.

## 🧩 Projects

| # | Project | Download | Focus | Highlight |
| ---: | --- | --- | --- | --- |
| 1 | **Real-Image SfM** | [📦 `real-image-sfm.zip`](real-image-sfm.zip) | Harris → NCC → RANSAC essential → pose → triangulation | **97.3%** inliers |
| 2 | **Multiview Geometry Proof** | [📦 `multiview-geometry-proof.zip`](multiview-geometry-proof.zip) | Multiview geometry + bundle adjustment | **0.63 cm** RMSE |
| 3 | **Stereo Depth Proof** | [📦 `stereo-depth-proof.zip`](stereo-depth-proof.zip) | Block-matching disparity | **90.4%** within 1 px |
| 4 | **Monocular Depth** | [📦 `monocular-depth.zip`](monocular-depth.zip) | Patch-feature ridge, single image | AbsRel **0.150** |
| 5 | **Tiny NeRF** | [📦 `tiny-nerf.zip`](tiny-nerf.zip) | Positional-encoding MLP, manual Adam | PSNR **30.2 dB** |
| 6 | **Captured-Photo SfM** 🆕 | [📦 `captured-photo-sfm.zip`](captured-photo-sfm.zip) | SfM on captured photos | Real capture |
| 7 | **VGGT Compare** 🆕 | [📦 `vggt-compare.zip`](vggt-compare.zip) | Classical vs VGGT learned matcher/model | Benchmark |

## 📄 Paper Report

<div align="center">

### 📕 [Read the Paper Report (PDF) →](paper-report.pdf)

Full methods, metrics, and honest scope for the proof projects.

</div>

## 👤 Portfolio / Résumé v5

<div align="center">

### 🌐 [Open the live Portfolio / Résumé v5 →](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html)

Source: [`portfolio.html`](portfolio.html) · Paper: [`paper-report.pdf`](paper-report.pdf) · GitHub: [@Rahulrachu](https://github.com/Rahulrachu)

</div>

## 🏗️ Architecture

```mermaid
flowchart LR
    A["Real and Captured Photos"] --> B["Feature Detection"]
    B --> C["Matching 97.3%"]
    C --> D["Multiview Geometry 0.63 cm"]
    D --> E["Pose and Rotation 0.252 deg"]
    E --> F["SfM Reconstruction"]
    A --> G["Stereo Pair"]
    G --> H["Stereo Depth 90.4%"]
    A --> I["Single Image"]
    I --> J["Monocular Depth AbsRel 0.150"]
    F --> K["Tiny NeRF PSNR 30.2 dB"]
    A --> Q["VGGT Compare"]
    F --> Q
    H --> L["3D Result"]
    J --> L
    F --> L
    K --> M["Novel Views"]
    L --> N["Orbit Demo"]
    Q --> R["Paper Report"]
    L --> R
    M --> P["Portfolio Resume v5"]
    N --> P
    R --> P
```

### Pipeline

1. **Capture** — real, captured, stereo, and single-view inputs.
2. **Match** — features across views (**97.3%** inliers).
3. **Solve geometry** — multiview (**0.63 cm** RMSE), rotation (**0.252°**).
4. **Reconstruct** — SfM, including captured-photo SfM.
5. **Estimate depth** — stereo (**90.4%**) and monocular (AbsRel **0.150**).
6. **Render & compare** — Tiny NeRF (PSNR **30.2 dB**) and VGGT comparison.
7. **Publish** — paper report, preview, orbit demo, portfolio / résumé v5.

## 🛠️ Skills Demonstrated

| Area | Evidence |
| --- | --- |
| 3D reconstruction | Real-Image + Captured-Photo SfM |
| Multiview geometry | Multiview Geometry Proof |
| Depth estimation | Stereo + Monocular Depth |
| Neural rendering | Tiny NeRF |
| Learned-model evaluation | VGGT Compare |
| Research communication | Paper report, preview, GIF, live portfolio |

## 📁 Repository Structure

```text
apple-3d-vision-proof/
├── README.md
├── portfolio.html
├── paper-report.pdf
├── real-image-sfm.zip
├── captured-photo-sfm.zip
├── vggt-compare.zip
├── multiview-geometry-proof.zip
├── stereo-depth-proof.zip
├── monocular-depth.zip
├── tiny-nerf.zip
└── assets/
    ├── preview.png
    └── orbit.gif
```

## 🚀 Explore

1. Read the [paper report](paper-report.pdf) and [live portfolio](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html).
2. Download a project archive above, unzip, and follow its instructions.
3. Compare your run against the metrics scoreboard.

## ✨ Highlights

- ✅ **97.3%** inliers · **0.252°** rotation · **1.83%** depth error · **0.63 cm** multiview · **90.4%** stereo
- ✅ Monocular AbsRel **0.150** · Tiny NeRF PSNR **30.2 dB**
- ✅ Captured-photo SfM + VGGT comparison + paper report (v5)
- ✅ Preview + orbit GIF + live portfolio / résumé v5

---

<div align="center">

**Built by [Rahulrachu](https://github.com/Rahulrachu) · [Portfolio / Résumé v5](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html) · [Paper](paper-report.pdf) · Apple 3D Vision Proof**

</div>
