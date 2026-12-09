---
layout: publication
permalink: /publications/latent-world-models/
title: Latent World Models with Monotone Planning Costs for Image-Goal Navigation
description: "Project page for Latent World Models with Monotone Planning Costs (arXiv 2026): a DINO-based latent world model trained with an autoregressive rollout loss and a Monotone Cost Ranking loss for CEM planning in image-goal navigation."
venue_abbr: arXiv
year: 2026
venue: arXiv preprint arXiv:2608.09073, 2026
authors: >-
  <span class="me">Amirhosein Chahe</span>, Siwei Cai, <a href="https://zhourobotics.github.io/">Lifeng Zhou</a>
affiliations: Drexel University, Philadelphia, PA
links:
  - name: Paper
    url: https://arxiv.org/pdf/2608.09073
    icon: fa-solid fa-file-pdf
  - name: arXiv
    url: https://arxiv.org/abs/2608.09073
    icon: ai ai-arxiv
tldr: >-
  For planning, a world model needs more than accurate predictions: its cost has to rank candidate plans correctly.
  We train a latent world model on a frozen DINO encoder so that its cost rises with how far a plan strays, which gives
  state-of-the-art image-goal navigation on GNM and zero-shot deployment on a real robot.
bibtex: |
  @article{chahe2026latent,
    title   = {Latent World Models with Monotone Planning Costs for Image-Goal Navigation},
    author  = {Chahe, Amirhosein and Cai, Siwei and Zhou, Lifeng},
    journal = {arXiv preprint arXiv:2608.09073},
    year    = {2026}
  }
---

## Why the planning cost matters

In image-goal navigation the robot must reach a place shown in a reference image. A latent world model lets it imagine where each candidate action sequence leads, and a sampling-based planner such as the Cross-Entropy Method (CEM) picks the best one. We define the planning cost as the **cosine distance between the predicted final embedding and the goal embedding**.

Accurate prediction alone is not enough. If the cost does not **rank** candidate action sequences correctly, the planner is misled. A latent world model for model predictive control needs two properties:

- **Rollout consistency:** predictions stay accurate when the model is conditioned on its own previous outputs, as it is during planning.
- **A monotone cost landscape:** action sequences that stray further from a goal-reaching plan receive higher cost.

## Method

The model has a **frozen DINO-family encoder** (DINOv2 or DINOv3) and a trainable **AdaLN ViT predictor** that rolls out future patch embeddings conditioned on actions. We train it with two complementary objectives:

1. **Autoregressive rollout loss.** Instead of teacher forcing, the predictor is unrolled on its own outputs, so training matches the multi-step, self-conditioned regime used during CEM planning. A counter-curriculum gradually lengthens the rollout horizon.
2. **Monotone Cost Ranking (MCR) loss.** We perturb the ground-truth actions at increasing noise levels and require candidates that are farther from the ground-truth trajectory to receive a proportionally higher planning cost, with a pairwise margin-ranking loss.

<div>
{% include figure.liquid path="assets/img/publications/latent-world-models/overview.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Architecture with frozen encoder, autoregressive predictor and rollout loss, and cost maps of DINO-WM and our model" caption="Top: a frozen DINO encoder maps the observation to patch features, and the predictor rolls out H steps in latent space, trained with the rollout loss. Bottom: the MCR loss reshapes the planning-cost landscape from non-monotone (DINO-WM, left) to monotone (ours, right)." %}
</div>

We also tried **InfoNCE-based action-contrastive training**. Contrary to our expectation, temporal-permutation negatives distort the latent geometry that CEM relies on and degrade planning, a useful negative result.

## Results

On the GNM navigation benchmark, our model outperforms **Navigation World Models (NWM)**, **DINO-WM**, **OmniVLA** and **NoMaD**. It reaches state-of-the-art image-goal navigation and reduces orientation error by **2.7&times;** compared with the same-encoder DINO-WM baseline.

<div class="pub-stats">
  <div class="pub-stat"><span class="num">7.63&deg;</span><span class="label">average orientation error, best of all methods</span></div>
  <div class="pub-stat"><span class="num">2.7&times;</span><span class="label">lower orientation error than DINO-WM (same encoder)</span></div>
  <div class="pub-stat"><span class="num">Zero-shot</span><span class="label">on a Clearpath Husky, indoors and outdoors</span></div>
</div>

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Method</th><th>AOE (&deg;)</th><th>MAOE (&deg;)</th><th>ADE (m)</th><th>MADE (m)</th></tr>
  </thead>
  <tbody>
    <tr class="group"><td colspan="5">Reactive policies</td></tr>
    <tr><td>OmniVLA (image goal)</td><td>7.73</td><td>11.58</td><td>0.94</td><td>1.72</td></tr>
    <tr><td>OmniVLA (language goal)</td><td>10.94</td><td>17.31</td><td>1.29</td><td>2.46</td></tr>
    <tr><td>NoMaD (goal-conditioned)</td><td>9.09</td><td>14.20</td><td><strong>0.88</strong></td><td>1.67</td></tr>
    <tr class="group"><td colspan="5">World-model planners</td></tr>
    <tr><td>NWM (pixel space)</td><td>14.57</td><td>26.57</td><td>1.04</td><td>1.72</td></tr>
    <tr><td>DINO-WM (DINOv2)</td><td>20.27</td><td>30.14</td><td>3.47</td><td>6.25</td></tr>
    <tr><td>DINO-WM (DINOv3)</td><td>21.82</td><td>32.34</td><td>2.09</td><td>3.69</td></tr>
    <tr class="ours"><td>Ours, MCR (DINOv3)</td><td>8.54</td><td>12.22</td><td>1.17</td><td>1.91</td></tr>
    <tr class="ours"><td>Ours, MCR (DINOv2)</td><td><strong>7.63</strong></td><td><strong>11.11</strong></td><td>0.99</td><td><strong>1.64</strong></td></tr>
  </tbody>
  <caption>GNM test split (K = 6 steps). AOE / MAOE: average and worst-case heading error; ADE / MADE: average and worst-case displacement error. Lower is better.</caption>
</table>
</div>

<div>
{% include figure.liquid path="assets/img/publications/latent-world-models/qualitative.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Start and goal images and trajectory comparison of all methods" caption="A held-out example: from the start (a) and goal (b) images, each method plans a trajectory (c). Our MCR model tracks the ground-truth path most closely." %}
</div>

### What each ingredient contributes

Each training stage helps, and MCR gives the largest and most consistent gain, while action-contrastive training hurts. Results with the DINOv2 encoder:

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Training recipe</th><th>AOE (&deg;)</th><th>MAOE (&deg;)</th><th>ADE (m)</th><th>MADE (m)</th></tr>
  </thead>
  <tbody>
    <tr><td>Teacher forcing (TF)</td><td>12.10</td><td>18.55</td><td>3.28</td><td>5.57</td></tr>
    <tr><td>TF + MCR</td><td>10.66</td><td>16.51</td><td>3.23</td><td>5.44</td></tr>
    <tr><td>Rollout loss (Base)</td><td>9.12</td><td>13.29</td><td>1.12</td><td>1.83</td></tr>
    <tr class="ours"><td>Base + MCR</td><td><strong>7.63</strong></td><td><strong>11.11</strong></td><td><strong>0.99</strong></td><td><strong>1.64</strong></td></tr>
    <tr><td>Base + action-contrastive (ACT)</td><td>13.80</td><td>21.08</td><td>1.58</td><td>2.69</td></tr>
    <tr><td>ACT + MCR</td><td>10.33</td><td>15.50</td><td>1.41</td><td>2.31</td></tr>
  </tbody>
</table>
</div>

## Real-robot deployment

We deploy the model **zero-shot** on a Clearpath Husky A200 running ROS 2 Nav2: neither our model nor OmniVLA is trained or fine-tuned on the deployment environments or on data from this robot. Given the current observation and a goal image, the model outputs navigation waypoints. Our world model follows goal-directed paths in unseen indoor and outdoor environments, and its final views match the goal more closely.

<div>
{% include figure.liquid path="assets/img/publications/latent-world-models/real_robot.jpg" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Zero-shot real-world rollouts of OmniVLA and our world model outdoors and indoors" caption="Zero-shot real-world rollouts outdoors and indoors. For each scenario, the top row is OmniVLA and the bottom row is our world model." %}
</div>

**Limitations.** The real-world evaluation is concentrated on static or low-traffic environments; highly dynamic scenes with many moving agents remain future work.
