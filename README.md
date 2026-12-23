<div align="center">

# 🍎 Apple 3D Vision Proof

### SfM · Multiview Geometry · Stereo & Monocular Depth · Tiny NeRF

**From pixels to geometry to neural rendering — five from-scratch proof projects that reconstruct, validate, measure, and render 3D structure.**

[![Status](https://img.shields.io/badge/status-5%20proof%20projects-2ea44f?style=for-the-badge)](#-projects)
[![Matches](https://img.shields.io/badge/matches-97.3%25-0969da?style=for-the-badge)](#-metrics)
[![Multiview](https://img.shields.io/badge/multiview-0.63%20cm-8250df?style=for-the-badge)](#-metrics)
[![Stereo](https://img.shields.io/badge/stereo-90.4%25-d29922?style=for-the-badge)](#-metrics)
[![NeRF](https://img.shields.io/badge/Tiny%20NeRF-PSNR%2030.2%20dB-ff6b35?style=for-the-badge)](#-projects)
[![Portfolio](https://img.shields.io/badge/Portfolio-R%C3%A9sum%C3%A9-111111?style=for-the-badge&logo=apple&logoColor=white)](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html)

[🎬 Demo](#-demo) · [📊 Metrics](#-metrics) · [🧩 Projects](#-projects) · [🏗️ Architecture](#%EF%B8%8F-architecture) · [👤 Portfolio / Résumé](#-portfolio--r%C3%A9sum%C3%A9)

![Apple 3D Vision preview](assets/preview.png)

</div>

---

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

> [!NOTE]
> Measured, not claimed — metrics above are as reported in the live portfolio for these proof projects.

## 🧩 Projects

| # | Project | Download | Focus | Highlight |
| ---: | --- | --- | --- | --- |
| 1 | **Real-Image SfM** | [📦 `real-image-sfm.zip`](real-image-sfm.zip) | Harris → NCC → RANSAC essential → pose → triangulation | **97.3%** inliers |
| 2 | **Multiview Geometry Proof** | [📦 `multiview-geometry-proof.zip`](multiview-geometry-proof.zip) | Multiview geometry + bundle adjustment | **0.63 cm** RMSE |
| 3 | **Stereo Depth Proof** | [📦 `stereo-depth-proof.zip`](stereo-depth-proof.zip) | Block-matching disparity | **90.4%** within 1 px |
| 4 | **Monocular Depth** | [📦 `monocular-depth.zip`](monocular-depth.zip) | Patch-feature ridge, single image | AbsRel **0.150** |
| 5 | **Tiny NeRF** | [📦 `tiny-nerf.zip`](tiny-nerf.zip) | Positional-encoding MLP, manual Adam | PSNR **30.2 dB** |

## 👤 Portfolio / Résumé

<div align="center">

### 🌐 [Open the live Portfolio / Résumé →](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html)

Source: [`portfolio.html`](portfolio.html) · GitHub: [@Rahulrachu](https://github.com/Rahulrachu)

</div>

## 🏗️ Architecture

```mermaid
flowchart LR
    A["Real Images"] --> B["Feature Detection"]
    B --> C["Matching 97.3%"]
    C --> D["Multiview Geometry 0.63 cm"]
    D --> E["Pose and Rotation 0.252 deg"]
    E --> F["SfM Reconstruction"]
    A --> G["Stereo Pair"]
    G --> H["Stereo Depth 90.4%"]
    A --> I["Single Image"]
    I --> J["Monocular Depth AbsRel 0.150"]
    F --> K["Tiny NeRF PSNR 30.2 dB"]
    H --> L["3D Result"]
    J --> L
    F --> L
    K --> M["Novel Views"]
    L --> N["Orbit Demo"]
    L --> O["Preview"]
    M --> P["Portfolio"]
    N --> P
```

### Pipeline

1. **Capture** — real images, stereo pairs, and single-view inputs.
2. **Match** — detect and match features across views (**97.3%** inliers).
3. **Solve geometry** — multiview validation (**0.63 cm** RMSE) and rotation (**0.252°** error).
4. **Reconstruct** — SfM 3D structure from real images.
5. **Estimate depth** — stereo (**90.4%** within 1 px) and monocular (AbsRel **0.150**).
6. **Render** — Tiny NeRF novel-view synthesis (PSNR **30.2 dB**).
7. **Showcase** — preview, orbit demo, and live portfolio.

## 🛠️ Skills Demonstrated

| Area | Evidence in this repo |
| --- | --- |
| 3D reconstruction | Real-Image SfM |
| Camera / multiview geometry | Multiview Geometry Proof |
| Depth estimation | Stereo Depth + Monocular Depth |
| Neural rendering | Tiny NeRF |
| Visual communication | Preview, orbit GIF, live portfolio |

## 📁 Repository Structure

```text
apple-3d-vision-proof/
├── README.md
├── portfolio.html
├── real-image-sfm.zip
├── multiview-geometry-proof.zip
├── stereo-depth-proof.zip
├── monocular-depth.zip
├── tiny-nerf.zip
└── assets/
    ├── preview.png
    └── orbit.gif
```

## 🚀 Explore

1. Open the [live portfolio](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html) for the showcase.
2. Download a project archive from the table above.
3. Unzip it locally and follow the instructions inside that project.
4. Compare your run against the metrics scoreboard.

## ✨ Highlights

- ✅ **97.3%** inliers · **0.252°** rotation error · **1.83%** median depth error
- ✅ **0.63 cm** multiview RMSE · **90.4%** stereo within 1 px
- ✅ Monocular AbsRel **0.150** · Tiny NeRF PSNR **30.2 dB**
- ✅ Classical geometry **and** neural rendering, from scratch
- ✅ Visual preview + animated orbit demo + live portfolio / résumé

---

<div align="center">

**Built by [Rahulrachu](https://github.com/Rahulrachu) · [Portfolio / Résumé](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html) · Apple 3D Vision Proof**

</div>
