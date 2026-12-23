<div align="center">

# 🍎 Apple 3D Vision Proof

### SfM · Multiview Geometry · Stereo & Monocular Depth · Tiny NeRF

**From pixels to geometry to neural rendering — five proof projects that reconstruct, validate, measure, and render 3D structure.**

[![Status](https://img.shields.io/badge/status-5%20proof%20projects-2ea44f?style=for-the-badge)](#-projects)
[![Matches](https://img.shields.io/badge/matches-97.3%25-0969da?style=for-the-badge)](#-metrics)
[![Multiview](https://img.shields.io/badge/multiview-0.63%20cm-8250df?style=for-the-badge)](#-metrics)
[![Stereo](https://img.shields.io/badge/stereo-90.4-d29922?style=for-the-badge)](#-metrics)
[![NeRF](https://img.shields.io/badge/Tiny-NeRF-ff6b35?style=for-the-badge)](#-projects)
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

| 🎯 Matches | 🔄 Rotation | 📏 Depth | 📐 Multiview | 👁️ Stereo |
| :---: | :---: | :---: | :---: | :---: |
| **97.3%** | **0.252** | **1.83** | **0.63 cm** | **90.4** |

```text
Matches  ███████████████████░  97.3%
Stereo   ██████████████████░░  90.4
```

| Metric | Result | What it represents |
| --- | ---: | --- |
| Matches | **97.3%** | Feature-match success |
| Rotation | **0.252** | Rotation result |
| Depth | **1.83** | Depth result |
| Multiview | **0.63 cm** | Multiview geometry result |
| Stereo | **90.4** | Stereo depth score |

> [!NOTE]
> Metrics are reported exactly as measured for these proof projects; units are shown where provided.

## 🧩 Projects

| # | Project | Download | Focus | Highlight |
| ---: | --- | --- | --- | --- |
| 1 | **Real-Image SfM** | [📦 `real-image-sfm.zip`](real-image-sfm.zip) | Structure-from-Motion from real images | **97.3%** matches |
| 2 | **Multiview Geometry Proof** | [📦 `multiview-geometry-proof.zip`](multiview-geometry-proof.zip) | Multiview geometry validation | **0.63 cm** |
| 3 | **Stereo Depth Proof** | [📦 `stereo-depth-proof.zip`](stereo-depth-proof.zip) | Stereo depth estimation | **90.4** stereo |
| 4 | **Monocular Depth** | [📦 `monocular-depth.zip`](monocular-depth.zip) | Depth from a single image | Single-view depth |
| 5 | **Tiny NeRF** | [📦 `tiny-nerf.zip`](tiny-nerf.zip) | Neural radiance field rendering | Novel-view synthesis |

## 👤 Portfolio / Résumé

<div align="center">

### 🌐 [Open the live Portfolio / Résumé →](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html)

Source: [`portfolio.html`](portfolio.html) · GitHub: [@Rahulrachu](https://github.com/Rahulrachu)

</div>

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📷 Real Images] --> B[🔍 Feature Detection]
    B --> C[🧲 Matching<br/>97.3%]
    C --> D[📐 Multiview Geometry<br/>0.63 cm]
    D --> E[🔄 Pose / Rotation<br/>0.252]
    E --> F[🏗️ SfM Reconstruction]
    A --> G[👁️ Stereo Pair]
    G --> H[📏 Stereo Depth<br/>90.4 · Depth 1.83]
    A --> I[🖼️ Single Image]
    I --> J[🌊 Monocular Depth]
    F --> K[🧠 Tiny NeRF]
    H --> L[🌐 3D Result]
    J --> L
    K --> M[✨ Novel Views]
    L --> N[🎬 Orbit Demo]
    L --> O[🖼️ Preview]
    M --> P[👤 Portfolio]
    N --> P
```

### Pipeline

1. **Capture** — real images, stereo pairs, and single-view inputs.
2. **Match** — detect and match features across views (**97.3%**).
3. **Solve geometry** — multiview validation (**0.63 cm**) and rotation (**0.252**).
4. **Reconstruct** — SfM 3D structure from real images.
5. **Estimate depth** — stereo (**90.4**, depth **1.83**) and monocular depth.
6. **Render** — Tiny NeRF novel-view synthesis.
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

- ✅ **97.3%** feature matches · **0.63 cm** multiview · **90.4** stereo
- ✅ Classical geometry **and** neural rendering (Tiny NeRF)
- ✅ Stereo **and** monocular depth
- ✅ Visual preview + animated orbit demo + live portfolio / résumé
- ✅ Five focused, downloadable proof projects

---

<div align="center">

**Built by [Rahulrachu](https://github.com/Rahulrachu) · [Portfolio / Résumé](https://rahulrachu.github.io/apple-3d-vision-proof/portfolio.html) · Apple 3D Vision Proof**

</div>
