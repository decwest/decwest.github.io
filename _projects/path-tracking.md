---
layout: page
title: Path Tracking Controller
description: Pure Pursuit-based path tracking under velocity and acceleration constraints and with a tunable transient response.
img: assets/img/projects/path-tracking-comparison.webp
importance: 1
_styles: |
  .post article h2 {
    scroll-margin-top: 6rem;
  }
  .experiment-video {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    border: 0;
  }
---

[Dynamic Window Pure Pursuit (DWPP)](#dynamic-window-pure-pursuit-dwpp) · [Error-Compensated Pure Pursuit (ECPP)](#error-compensated-pure-pursuit-ecpp)

## Dynamic Window Pure Pursuit (DWPP)

[![Graphical abstract of DWPP, showing command velocity selection within the dynamic window and comparisons of velocity profiles and tracked paths.]({{ '/assets/img/projects/dwpp-graphical-abstract.png' | relative_url }})]({{ '/assets/img/projects/dwpp-graphical-abstract.png' | relative_url }})

{% include figure.liquid
  path="assets/img/projects/migration_guide_gif.gif"
  alt="Animated comparison of Pure Pursuit, Adaptive Pure Pursuit, Regulated Pure Pursuit, and Dynamic Window Pure Pursuit in simulation."
  caption="Comparison of Pure Pursuit, Adaptive Pure Pursuit, Regulated Pure Pursuit, and DWPP."
  avoid_scaling=true
  loading="lazy"
%}

<figure>
  <iframe
    class="experiment-video"
    src="https://www.youtube.com/embed/1H5yHKX0EAg"
    title="DWPP: Path Tracking Experiment"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
  <figcaption class="caption"><a href="https://youtu.be/1H5yHKX0EAg">DWPP: Path Tracking Experiment</a></figcaption>
</figure>

- [Nav2 configuration guide: Regulated Pure Pursuit (including DWPP)](https://docs.nav2.org/lyrical/configuration_and_development/configuration_guide/controller_plugins/configuring_regulated_pp/#regulated-pure-pursuit)

### Selected Publications

- **Fumiya Ohnishi**, Masaki Takahashi, “DWPP: Dynamic Window Pure Pursuit Considering Velocity and Acceleration Constraints”, Robotics and Autonomous Systems, Vol. 208, 105839, 2027. [[link](https://doi.org/10.1016/j.robot.2026.105839)] [[Preprint](https://doi.org/10.48550/arXiv.2601.15006)]
- **Fumiya Ohnishi**, Masaki Takahashi, “Dynamic Window Pure Pursuit in Nav2 Regulated Pure Pursuit”, ROSCon Global 2026, Toronto, Canada, 2026. [[Slides](https://www.docswell.com/s/Decwest/5Q27WE-2026-09-24-003533)] [[Video](https://vimeo.com/showcase/12459077?video=1235288719)]
- **大西 史弥**, 髙橋 正樹 (慶應義塾大学)，"Dynamic Window Pure PursuitのNav2 Regulated Pure Pursuit Controllerへの公式統合", ROSConJP 2026，つくば，2026. (査読あり，Presentation date: 2026/8/6) [[Slide](https://www.docswell.com/s/Decwest/K6NLMV-2026-08-05-225342/1)] [[Video](https://vimeo.com/showcase/12425759?video=1227559433)]

---

## Error-Compensated Pure Pursuit (ECPP)

[![Graphical abstract of ECPP, showing the curvature command composed of the Pure Pursuit curvature, the gate function, and the error compensation, with a strobe photograph of the real robot and plots of the lateral error and the gate.]({{ '/assets/img/projects/ecpp-graphical-abstract.jpg' | relative_url }})]({{ '/assets/img/projects/ecpp-graphical-abstract.jpg' | relative_url }})

<figure>
  <iframe
    class="experiment-video"
    src="https://www.youtube.com/embed/0_JAl-jynZo"
    title="ECPP: Real-Robot Experiments"
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
  <figcaption class="caption"><a href="https://youtu.be/0_JAl-jynZo">ECPP: Real-Robot Experiments</a></figcaption>
</figure>

- [Nav2 controller plugin](https://github.com/decwest/nav2_error_compensated_pure_pursuit_controller)
- [Simulation code](https://github.com/decwest/ecpp)

### Selected Publications

- **Fumiya Ohnishi**, Masaki Takahashi, “ECPP: Error-Compensated Pure Pursuit for Transient Response Shaping and Convergence from Large Tracking Errors”, IEEE Access, Early Access, 2026. [[link](https://doi.org/10.1109/ACCESS.2026.3769120)]
