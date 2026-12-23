<div align="center">

# 🍎 Apple 3D Vision Proof

### Real-image SfM · Multiview Geometry · Stereo Depth

**From pixels to geometry — proof projects that reconstruct, validate, and measure 3D structure.**

[![Status](https://img.shields.io/badge/status-proof%20projects-2ea44f?style=for-the-badge)](https://github.com/Rahulrachu/apple-3d-vision-proof)
[![Matches](https://img.shields.io/badge/matches-97.3%25-0969da?style=for-the-badge)](#-metrics)
[![Multiview](https://img.shields.io/badge/multiview-0.63%20cm-8250df?style=for-the-badge)](#-metrics)
[![Stereo](https://img.shields.io/badge/stereo-90.4-d29922?style=for-the-badge)](#-metrics)
[![Apple](https://img.shields.io/badge/Apple-3D%20Vision-111111?style=for-the-badge&logo=apple&logoColor=white)](#-architecture)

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

### Visual scoreboard

```text
Matches   ████████████████████████████████████████████████░░  97.3%
Stereo    █████████████████████████████████████████████░░░░░  90.4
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

| Project | Download | Focus | Highlight |
| --- | --- | --- | --- |
| **Real-Image SfM** | [📦 `real-image-sfm.zip`](real-image-sfm.zip) | Structure-from-Motion from real images | **97.3%** matches |
| **Multiview Geometry Proof** | [📦 `multiview-geometry-proof.zip`](multiview-geometry-proof.zip) | Multiview geometry validation | **0.63 cm** multiview |
| **Stereo Depth Proof** | [📦 `stereo-depth-proof.zip`](stereo-depth-proof.zip) | Stereo depth estimation | **90.4** stereo |

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📷 Real Images] --> B[🔍 Feature Detection]
    B --> C[🧲 Feature Matching<br/>97.3%]
    C --> D[📐 Multiview Geometry<br/>0.63 cm]
    D --> E[🔄 Pose / Rotation<br/>0.252]
    E --> F[🏗️ SfM Reconstruction]
    A --> G[👁️ Stereo Pair]
    G --> H[📏 Stereo Depth<br/>90.4 · Depth 1.83]
    F --> I[🌐 3D Result]
    H --> I
    I --> J[🎬 Orbit Demo]
    I --> K[🖼️ Preview]
```

### Pipeline

1. **Capture** — collect real images / stereo views.
2. **Match** — detect and match features across views (**97.3%**).
3. **Solve geometry** — validate multiview relationships (**0.63 cm**) and rotation (**0.252**).
4. **Reconstruct** — build the SfM 3D structure.
5. **Estimate depth** — recover stereo depth (**90.4**, depth **1.83**).
6. **Visualize** — preview stills and the orbiting demo above.

## 📁 Repository Structure

```text
apple-3d-vision-proof/
├── README.md
├── real-image-sfm.zip
├── multiview-geometry-proof.zip
├── stereo-depth-proof.zip
└── assets/
    ├── preview.png
    └── orbit.gif
```

## 🚀 Explore

1. Download a project archive from the table above.
2. Unzip it locally.
3. Follow the instructions included inside that project.
4. Compare your run against the metrics scoreboard.

## ✨ Highlights

- ✅ **97.3%** feature matches
- ✅ **0.63 cm** multiview result
- ✅ **90.4** stereo score with **1.83** depth result
- ✅ Visual preview + animated orbit demo
- ✅ Three focused, downloadable proof projects

---

<div align="center">

**Built by [Rahulrachu](https://github.com/Rahulrachu) · Apple 3D Vision Proof**

</div>
