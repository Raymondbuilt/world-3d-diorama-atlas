<div align="center">

# 🌍 World 3D Diorama Atlas

**An open-source collection of 195 stylized 3D country diorama maps — crafted with consistent miniature topography, turquoise coastlines, and floating island aesthetics.**

[![Countries](https://img.shields.io/badge/Countries-195_Sovereign_Nations-2ec4b6?style=for-the-badge)](data/countries3d_manifest.json)
[![License: MIT](https://img.shields.io/badge/License-MIT_Open_Source-3b82f6?style=for-the-badge)](LICENSE)
[![Format: WebP](https://img.shields.io/badge/Format-1024px_WebP-10b981?style=for-the-badge)](assets/maps)
[![Live Showcase](https://img.shields.io/badge/Interactive_Atlas-GitHub_Pages-f59e0b?style=for-the-badge)](https://raymondbuilt.github.io/world-3d-diorama-atlas/)

[**Explore Interactive Atlas**](https://raymondbuilt.github.io/world-3d-diorama-atlas/) · [**JSON Manifest**](data/countries3d_manifest.json) · [**MIT License**](LICENSE) · [**Follow @Raymondbuilt**](https://x.com/Raymondbuilt)

</div>

---

## ✨ Visual Showcase

Every nation is rendered under one unified art direction: miniature 3D terrain elevation, iconic biomes, glowing turquoise shallows, and soft surrounding clouds — completely clean and watermark-free.

| United States (`USA`) | Japan (`JPN`) | Vietnam (`VNM`) |
| :---: | :---: | :---: |
| ![USA 3D Diorama](assets/maps/USA.webp) | ![Japan 3D Diorama](assets/maps/JPN.webp) | ![Vietnam 3D Diorama](assets/maps/VNM.webp) |

| Switzerland (`CHE`) | Angola (`AGO`) | Afghanistan (`AFG`) |
| :---: | :---: | :---: |
| ![Switzerland 3D Diorama](assets/maps/CHE.webp) | ![Angola 3D Diorama](assets/maps/AGO.webp) | ![Afghanistan 3D Diorama](assets/maps/AFG.webp) |

---

## 🎯 Highlights

* **100% Open Source (MIT):** Free to use in games, web apps, educational tools, videos, and creative experiments.
* **Complete Global Coverage:** All **195** sovereign countries named cleanly using **ISO 3166-1 alpha-3** codes (`AFG.webp` → `ZWE.webp`).
* **Unified Art Direction:** Consistent lighting, isometric-angled camera, cloud framing, and coastal glow across every single nation.
* **Web & Game Ready:** Lightweight `1024px` WebP files (~20–30 MB total) paired with a clean `countries3d_manifest.json` metadata index and zero-dependency interactive HTML viewer.

---

## 📁 Repository Structure

```text
world-3d-diorama-atlas/
├── LICENSE                        # MIT License (code, metadata, and 195 WebP maps)
├── README.md                      # Project overview & visual showcase
├── index.html                     # Interactive 195-country search & download viewer
├── data/
│   └── countries3d_manifest.json  # Standardized ISO3 country metadata
└── assets/
    └── maps/                      # 195 clean 1024px WebP maps (AFG.webp - ZWE.webp)