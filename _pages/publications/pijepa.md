---
layout: publication
permalink: /publications/pijepa/
title: Policy-Guided World Model Planning for Language-Conditioned Visual Navigation
description: "Project page for PiJEPA (CVPR 2026 Workshops): warm-starting MPPI planning in a JEPA world model with the action distribution of a fine-tuned Octo policy for instruction-following visual navigation."
venue_abbr: CVPRW
year: 2026
venue: IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), WDFM-EAI Workshop, 2026
authors: >-
  <span class="me">Amirhosein Chahe</span>, <a href="https://zhourobotics.github.io/">Lifeng Zhou</a>
affiliations: Drexel University, Philadelphia, PA
links:
  - name: Paper
    url: https://arxiv.org/pdf/2603.25981
    icon: fa-solid fa-file-pdf
  - name: CVF Open Access
    url: https://openaccess.thecvf.com/content/CVPR2026W/WDFM-EAI/html/Chahe_Policy-Guided_World_Model_Planning_for_Language-Conditioned_Visual_Navigation_CVPRW_2026_paper.html
    icon: fa-solid fa-book-open
  - name: arXiv
    url: https://arxiv.org/abs/2603.25981
    icon: ai ai-arxiv
  - name: Code
    url: https://github.com/AmirhoseinCh/PiJEPA
    icon: fa-brands fa-github
  - name: Poster
    url: /assets/pdf/posters/pijepa_cvprw2026_poster.pdf
    icon: fa-solid fa-image
tldr: >-
  Reactive navigation policies follow instructions but cannot look ahead; latent world models can plan but start
  from an uninformed guess. PiJEPA uses a fine-tuned Octo policy as the planner's prior: its action distribution
  warm-starts MPPI over a JEPA world model, which gives the best positional accuracy on CAST for only 14% extra latency.
bibtex: |
  @inproceedings{chahe2026policy,
    title     = {Policy-Guided World Model Planning for Language-Conditioned Visual Navigation},
    author    = {Chahe, Amirhosein and Zhou, Lifeng},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
    year      = {2026}
  }
---

## The problem

Given the current camera view $$o_t$$, a goal image $$o_g$$ and a language instruction $$\ell$$ such as "move forward curving slightly to the left", the robot must produce actions that reach the goal while respecting the instruction. Two families of methods exist, and both fall short:

- **Reactive policies** (Octo, NoMaD, CAST) are fast and follow instructions, but they are greedy: one forward pass, no look-ahead.
- **Latent world models** (JEPA world models) can plan, but MPPI starts from an uninformed Gaussian, so it converges slowly and gets stuck in local minima in a high-dimensional action space.

**Our idea:** use the policy as the planner's **prior**, not as its replacement.

## PiJEPA

PiJEPA is a two-stage framework that combines a learned navigation policy with latent world model planning:

1. **Policy prior.** We fine-tune an Octo generalist policy, with a frozen pretrained vision encoder (DINOv2 or V-JEPA-2), on the CAST navigation dataset. Its diffusion head turns the current observation and instruction into action-chunk samples, whose mean and standard deviation $$(\mu_\pi, \sigma_\pi)$$ form an informed action distribution.
2. **Policy-guided MPPI.** We warm-start Model Predictive Path Integral (MPPI) planning from that distribution instead of an uninformed Gaussian. Each candidate action sequence is rolled out in a separately trained **JEPA world model** that predicts future latent states in the embedding space of the same frozen encoder, and is scored by the distance between the predicted final embedding and the goal embedding.

The language instruction enters only through the policy; the world model is language-agnostic and models visual-action dynamics, and the goal image enters through the planning cost. The policy supplies instruction-aware structure, and MPPI supplies goal-aware correction in latent space.

<div>
{% include figure.liquid path="assets/img/publications/pijepa/overview.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="PiJEPA overview: the Octo policy produces a policy prior that initializes MPPI resampling over a JEPA world model unrolled in latent space toward the goal embedding" caption="Overview of PiJEPA. The fine-tuned Octo policy produces a policy prior from the start image and instruction; PiJEPA refines it with temperature-weighted resampling, scoring each candidate by unrolling the JEPA predictor and comparing the final latent to the goal embedding." %}
</div>

We also study systematically how the choice of vision encoder, **DINOv2 ViT-S** (image features) or **V-JEPA-2 ViT-L** (video features), affects both the policy and the world model.

## Results

We compare four planners on the CAST validation set: the reactive **Octo** policy; **MPPI** over the world model with an uninformed prior; **Octo-WM**, which scores Octo's samples with the world model and picks the best without optimizing; and **PiJEPA**. PiJEPA has the best positional accuracy with both encoders.

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th rowspan="2">Method</th><th colspan="4">DINOv2 ViT-S</th><th colspan="4">V-JEPA-2 ViT-L</th></tr>
    <tr><th>ATE XY RMSE (m)</th><th>ATE XY mean (m)</th><th>ATE XY final (m)</th><th>ATE heading RMSE (&deg;)</th><th>ATE XY RMSE (m)</th><th>ATE XY mean (m)</th><th>ATE XY final (m)</th><th>ATE heading RMSE (&deg;)</th></tr>
  </thead>
  <tbody>
    <tr><td>Octo</td><td>1.98</td><td>1.65</td><td>3.19</td><td>20.08</td><td>1.72</td><td>1.36</td><td>3.02</td><td><strong>18.72</strong></td></tr>
    <tr><td>MPPI</td><td>1.85</td><td>1.48</td><td>3.23</td><td><strong>18.79</strong></td><td>1.87</td><td>1.50</td><td>3.29</td><td>19.15</td></tr>
    <tr><td>Octo-WM</td><td>1.80</td><td>1.43</td><td>3.15</td><td>22.16</td><td>1.67</td><td>1.35</td><td><strong>2.87</strong></td><td>20.63</td></tr>
    <tr class="ours"><td>PiJEPA (ours)</td><td><strong>1.78</strong></td><td><strong>1.42</strong></td><td><strong>3.12</strong></td><td>19.89</td><td><strong>1.65</strong></td><td><strong>1.32</strong></td><td>2.88</td><td>19.13</td></tr>
  </tbody>
  <caption>Absolute trajectory error on CAST validation episodes; lower is better, best in bold. The paper also reports relative pose error.</caption>
</table>
</div>

- **Warm starts beat uninformed search.** Uninformed MPPI does well on heading but is the weakest on position with V-JEPA-2; starting from the policy fixes this. With the richer V-JEPA-2 encoder, the ATE XY final gap between PiJEPA and uninformed MPPI grows from 0.11 m (DINOv2) to 0.41 m.
- **World model scoring already helps.** Octo-WM improves a lot over raw Octo (with V-JEPA-2, ATE XY final drops from 3.02 m to 2.87 m), and refinement with MPPI adds trajectory-level accuracy on top.
- **V-JEPA-2 is the stronger encoder overall:** even its Octo baseline (1.72 m ATE XY RMSE) beats the best DINOv2 method (1.78 m).
- **Planning is practically free.** For an 8-step plan on one H200 GPU, Octo's diffusion sampling takes about 2.13 s and the MPPI planner only 0.35 s, so planning adds 14% to the total of 2.48 s.

<div>
{% include figure.liquid path="assets/img/publications/pijepa/qualitative.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Start and goal images with trajectory plots for GT, MPPI, Octo, Octo-WM and PiJEPA under DINOv2 and V-JEPA-2" caption="Instruction: &quot;Move forward with minor course correction&quot;. PiJEPA (green) tracks the ground truth (black) most closely with both encoders, while uninformed MPPI (red) deviates and Octo (blue) drifts over longer horizons." %}
</div>

### Failure mode

Ambiguous instructions remain hard. With "follow the building", several buildings are visible: Octo veers toward the wrong one, and the world model's predicted latents barely change across the horizon, so MPPI cannot tell the candidates apart. PiJEPA partly recovers through the policy anchor but still falls short of the ground truth.

<div>
{% include figure.liquid path="assets/img/publications/pijepa/failure_case.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Ground-truth frames and world model predictions for the instruction follow the building, with trajectory comparison" caption="Failure case: ground-truth frames (top), world model predictions (bottom) and the resulting trajectories." %}
</div>

Promising directions are diversity-promoting rollouts, waypoint costs and closed-loop replanning.

## Poster

Presented at the WDFM-EAI Workshop, CVPR 2026 (Denver).

<div>
{% include figure.liquid path="assets/img/publications/pijepa/poster.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="CVPR 2026 workshop poster for PiJEPA" %}
</div>
<div class="pub-poster-actions">
  <a href="{{ '/assets/pdf/posters/pijepa_cvprw2026_poster.pdf' | relative_url }}"><i class="fa-solid fa-file-pdf"></i> Download poster (PDF)</a>
</div>
