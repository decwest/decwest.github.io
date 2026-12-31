---
layout: page
title: Automatic Generation of Semantic Traversability Datasets
description: Automatic annotation from driven paths and segmentation mask candidates.
img: assets/img/projects/semantic-traversability.jpg
importance: 4
_styles: |
  .post article h2 {
    scroll-margin-top: 6rem;
  }
---

## Path-based integration of mask candidates

{% include figure.liquid
  path="assets/img/projects/semantic-traversability.jpg"
  alt="Overview of the framework. Data collection by manual driving within traversable areas, mask candidate generation from the path, appearance, semantics, and temporal continuity, and path-based integration that adds, extends, and subtracts candidates to obtain the traversable area."
  caption="Overview of the proposed framework."
  class="d-block mx-auto"
  max-width="640px"
  loading="lazy"
%}

- Generate a facility-specific semantic traversability dataset automatically, suppressing the masks that are too small or too large when a manually driven path is extended into a single mask.
- Generate mask candidates with foundation models from four sources: the driven path, appearance, semantic category, and temporal continuity.
- Integrate the candidates based on the driven path: add the candidates that contain the path, extend them with candidates of similar appearance, and subtract the others.
- On data recorded in a commercial facility, the integration improved the IoU over the existing method.

### Selected Publications

- **大西史弥**，大野斗真，中野剛，傳田遊亀，高橋正樹，“走行経路に基づく複数マスク候補の統合による屋内施設環境の意味的走行可能領域データセット自動生成 (Automatic Generation of Semantic Traversability Datasets for Indoor Facilities by Path-Based Integration of Multiple Segmentation Mask Candidates)”，日本ロボット学会誌（レター），早期公開（2026/11/9）. [[link](https://www.rsj.or.jp/pub/jrsj/advpub/261109-2.html)]
- **大西史弥**，大野斗真，中野剛，傳田遊亀，髙橋正樹，“走行経路に基づく複数マスク候補の統合による屋内施設環境の意味的走行可能領域データセット自動生成”，第44回 日本ロボット学会学術講演会 (RSJ 2026)，1D4-01，2026.
- **大西史弥**，中野剛，傳田遊亀，尾﨑尚人，髙橋正樹，“走行経路を用いたSegment Anything Modelのマスク選択に基づく走行可能領域データセットの自動生成 (Automatic Traversability Dataset Generation by Selecting Segment Anything Model’s Masks Based on Robot Path)”，第25回計測自動制御学会 システムインテグレーション部門講演会 (SI2024)，1F4-08，2024.
