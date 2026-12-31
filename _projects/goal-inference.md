---
layout: page
title: Goal Inference from Corrective Path Demonstration
description: Learning where a delivery robot should move from a user's corrections.
img: assets/img/projects/goal-inference-digest.jpg
importance: 6
---

## Learning goals from corrective paths

{% include figure.liquid
  path="assets/img/projects/goal-inference-digest.jpg"
  alt="Left: overhead photograph of a user moving a delivery robot from the inferred goal to the desired position beside a bed. Right: goal probability map after learning, in which the inferred goal matches the ground truth."
  caption="A corrective path demonstration by the user improves the goal inference."
  class="d-block mx-auto"
  max-width="720px"
  loading="lazy"
%}

- Learn suitable delivery positions from paths demonstrated when a user corrects a robot's position.
- Use samples along each corrective path to learn desired and undesired positions, helping the robot infer goals from fewer demonstrations.

### Selected Publications

- **Fumiya Ohnishi**, Yosuke Kawasaki, Masaki Takahashi, “Goal Inference via Corrective Path Demonstration for Human-Robot Collaboration”, Intelligent Autonomous Systems 17 (IAS-17, 2022), Lecture Notes in Networks and Systems, Vol. 577, pp. 15–28, 2023. [[Paper](https://doi.org/10.1007/978-3-031-22216-0_2)]
- **大西史弥**，川崎陽祐，髙橋正樹，“ユーザの修正経路教示に基づく協働搬送ロボットの目的地推論 (Goal Inference via Corrective Path Demonstration for Collaborative Delivery Robot)”，ロボティクス・メカトロニクス講演会 (ROBOMECH 2022)，1A1-T07，2022. [[Paper](https://www.jstage.jst.go.jp/article/jsmermd/2022/0/2022_1A1-T07/_article/-char/ja/)]
