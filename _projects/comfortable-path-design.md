---
layout: page
title: Comfortable Path Guidelines
description: Identifying design guidelines for comfortable robot paths.
img: assets/img/projects/robot-path-comfort.jpg
importance: 2
_styles: |
  .post article h2 {
    scroll-margin-top: 6rem;
  }
  .figure-pair {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1rem;
    margin-bottom: 1rem;
  }
  .figure-pair figure {
    margin: 0;
  }
  .figure-pair img {
    display: block;
    width: 100%;
    height: auto;
  }
  @media (min-width: 768px) {
    .figure-pair {
      /* column widths follow the aspect ratios of the two pictures, so both get the same height */
      grid-template-columns: minmax(0, 1.746fr) minmax(0, 2.363fr);
    }
  }
---

[In Varying-Width Corridors](#in-varying-width-corridors-passenger-vs-observer-perspectives) · [Robot Pose and Distance During Passing](#the-effect-of-robot-pose-and-distance-during-passing) · [Wall-Following vs. Pose-Changing Movement](#wall-following-vs-pose-changing-movement)

## In Varying-Width Corridors: Passenger vs. Observer Perspectives

<div class="figure-pair">
  <figure>
    <a href="{{ '/assets/img/projects/robot-path-comfort.jpg' | relative_url }}">
      <img
        src="{{ '/assets/img/projects/robot-path-comfort.jpg' | relative_url }}"
        alt="Three candidate paths in a corridor with varying width, including a center-aligned path and two wall-following paths.">
    </a>
    <figcaption class="caption">Candidate paths in a corridor with varying width.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/img/projects/robot-path-comfort-map.png' | relative_url }}">
      <img
        src="{{ '/assets/img/projects/robot-path-comfort-map.png' | relative_url }}"
        alt="Comfort maps for two environments and two perspectives, with the three paths colored by the mean Borda score.">
    </a>
    <figcaption class="caption">Comfort maps by environment and perspective (Pas.: passenger, Obs.: observer).</figcaption>
  </figure>
</div>

- In corridors with varying width, both passengers and observers rated the path that follows a wall without a heading change as the most comfortable.
- In the corridor whose width changes abruptly, the rating of the wall-following path with a heading change differed between the two perspectives.

### Selected Publications

- **Fumiya Ohnishi**, Gloria Beraldo, Masaki Takahashi, “Evaluating the Comfort of Robot Paths in Varying-Width Corridors: Passenger vs. Observer Perspectives”, Frontiers in Robotics and AI, Vol. 13, 1971439, 2026. [[Paper](https://doi.org/10.3389/frobt.2026.1971439)]

---

## The Effect of Robot Pose and Distance During Passing

{% include figure.liquid
  path="assets/img/projects/robot-passing-schematic.png"
  alt="Schematic of a robot passing a pedestrian while an observer watches, showing the robot heading, the distance to the pedestrian, and the heading seen from the observer."
  caption="Pedestrians and observers rated avoidance paths that differ in the lateral shift and the passing timing. The ratings were analyzed with three features at the moment of passing: the lateral distance $l$, the robot heading $\theta$, and the robot heading relative to the pedestrian as seen by the observer $\theta_{\mathrm{obs}}$."
  class="d-block mx-auto"
  max-width="560px"
  loading="lazy"
%}

- Passing parallel to the pedestrian after completing the avoidance ($$\theta = 0$$), keeping a lateral distance $$l$$, was rated comfortable by both pedestrians and observers.
- Passing in the middle of the avoidance ($$\theta > 0$$) led to low comfort ratings even with a large $$l$$.
- For observers, the mean ratings were higher at the positions with a larger $$\theta_{\mathrm{obs}}$$, from which the robot appeared to move away from the pedestrian.

### Selected Publications

- **Fumiya Ohnishi**, Masaki Takahashi, “The Effect of Robot Pose and Distance on Pedestrian and Observer Comfort During Passing”, 33rd IEEE International Conference on Robot and Human Interactive Communication (RO-MAN), pp. 646–651, 2024. [[Paper](https://doi.org/10.1109/RO-MAN60168.2024.10731295)]
- **Fumiya Ohnishi**, Yosuke Kawasaki, Masaki Takahashi, “Investigation of an Autonomous Mobile Robot’s Avoidance Motion for Pedestrian and Observer Comfort in a Hospital Environment”, IEEE International Conference on Robotics and Automation (ICRA) Workshop on Nursing Robotics, 2024. [[Workshop](https://zkks.w3.kanazawa-u.ac.jp/ICRA2024/postersession/)]

---

## Wall-Following vs. Pose-Changing Movement

{% include figure.liquid
  path="assets/img/projects/robot-path-wall-following.png"
  alt="Four paths from the start to the goal in a corridor: a straight path that does not follow the wall and three wall-following paths with one heading change at different positions."
  caption="Paths compared in the experiment: a straight path to the goal without a heading change (A) and wall-following paths with one heading change at different timings (B–D)."
  class="d-block mx-auto"
  max-width="720px"
  loading="lazy"
%}

- Examine how wall-following and heading changes affect passenger comfort.
- In both the in-person and online experiments, the straight path without a heading change (A) was rated the most comfortable, even though it does not follow the wall. The difference from the wall-following paths (B–D) was significant in the online experiment.
- The timing of the heading change (B–D) made no significant difference in comfort.

### Selected Publications

- **大西史弥**，髙橋正樹，“自律移動ロボットの壁に沿う移動と姿勢変動が搭乗者の快適性に与える影響 (The Effect of Wall-Following and Pose-Changing Movement on Passenger Comfort of Autonomous Mobile Robots)”，Dynamics and Design Conference 2025 (D&D 2025)，OS9-2-1-02，2025.
