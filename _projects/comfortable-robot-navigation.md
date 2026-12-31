---
layout: page
title: Comfortable Robot Navigation
description: Motion planning for comfortable pedestrian avoidance and give-way behavior.
img: assets/img/projects/give-way-simulation.webp
importance: 3
_styles: |
  .post article h2 {
    scroll-margin-top: 6rem;
  }
  .digest-video {
    display: block;
    width: 100%;
    max-width: 720px;
    margin: 0 auto;
  }
---

[Comfortable Pedestrian Avoidance Strategy](#comfortable-pedestrian-avoidance-strategy) · [Give-Way Behavior Along the Facility Structure](#give-way-behavior-along-the-facility-structure)

## Comfortable Pedestrian Avoidance Strategy

{% include figure.liquid
  path="assets/img/projects/pedestrian-avoidance-strategy.png"
  alt="Two cases of the strategy. When parallel passing is possible, the robot changes lanes and passes the pedestrian in parallel. Otherwise, the robot stops and waits."
  caption="Pass-or-stop decision of the avoidance strategy."
  class="d-block mx-auto"
  max-width="640px"
  loading="lazy"
%}

<figure>
  <video
    class="digest-video"
    src="{{ '/assets/video/pedestrian-avoidance-digest.mp4' | relative_url }}"
    title="A real robot passing a pedestrian in parallel after an early lane change, and stopping to wait when the pedestrian is detected late."
    autoplay
    loop
    muted
    playsinline
    controls>
  </video>
  <figcaption class="caption">Demonstration with a real robot for early and late detection of the pedestrian.</figcaption>
</figure>

- Based on the [RO-MAN 2024 findings]({{ '/projects/comfortable-path-design/' | relative_url }}#the-effect-of-robot-pose-and-distance-during-passing), the robot passes only when parallel passing is possible and stops otherwise.

### Selected Publications

- **大西史弥**，川崎陽祐，髙橋正樹，“すれ違い・停止判断を含む自律移動ロボットの歩行者回避戦略と病院内実験評価”，第43回 日本ロボット学会学術講演会 (RSJ 2025)，1C1-03，2025.

---

## Give-Way Behavior Along the Facility Structure

<figure>
  <video
    class="digest-video"
    src="{{ '/assets/video/give-way-simulation.mp4' | relative_url }}"
    title="Simulation of a robot giving way to a pedestrian along the corridor structure."
    autoplay
    loop
    muted
    playsinline
    controls>
  </video>
  <figcaption class="caption">Give-way motion in simulation (ROBOMECH 2023): the robot avoids an oncoming pedestrian early and stops to give way to a crossing pedestrian.</figcaption>
</figure>

### Selected Publications

- **大西史弥**，川崎陽祐，髙橋正樹，“施設構造に沿って道を譲る病院内搬送ロボットの動作計画 (Motion Planning of Give-Way Behavior Along the Facility Structure)”，ロボティクス・メカトロニクス講演会 (ROBOMECH 2023)，2P1-G03，2023. [[Paper](https://doi.org/10.1299/jsmermd.2023.2P1-G03)]
