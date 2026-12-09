---
layout: publication
permalink: /publications/dynamic-adversarial-attacks/
title: Dynamic Adversarial Attacks on Autonomous Driving Systems
description: "Project page for Dynamic Adversarial Attacks on Autonomous Driving Systems (RSS 2024): adversarial patches shown on a screen mounted on a moving vehicle that mislead an autonomous vehicle's detector and decisions in the real world."
venue_abbr: RSS
year: 2024
venue: "Robotics: Science and Systems (RSS), 2024"
authors: >-
  <span class="me">Amirhosein Chahe</span>, Chenan Wang, Abhishek Jeyapratap, Kaidi Xu,
  <a href="https://zhourobotics.github.io/">Lifeng Zhou</a>
affiliations: Drexel University, Philadelphia, PA
links:
  - name: Paper
    url: https://arxiv.org/pdf/2312.06701
    icon: fa-solid fa-file-pdf
  - name: arXiv
    url: https://arxiv.org/abs/2312.06701
    icon: ai ai-arxiv
  - name: RSS page
    url: https://roboticsconference.org/2024/program/papers/76/
    icon: fa-solid fa-globe
  - name: Code
    url: https://github.com/AmirhoseinCh/DynamicPatch
    icon: fa-brands fa-github
  - name: Video
    url: https://www.youtube.com/watch?v=Wh2sPYpWczQ
    icon: fa-brands fa-youtube
  - name: Slides
    url: /assets/pdf/slides/dynamic_adversarial_attacks_rss2024_slides.pdf
    icon: fa-solid fa-person-chalkboard
tldr: >-
  An adversarial patch does not have to sit on its target. We display optimized patches on a screen carried by
  another moving vehicle, make an autonomous robot car's detector read a "go" sign as "stop", and so change which
  car crosses an intersection first: the first real-world demonstration of a dynamic adversarial attack on driving decisions.
bibtex: |
  @inproceedings{chahe2024dynamic,
    title     = {Dynamic Adversarial Attacks on Autonomous Driving Systems},
    author    = {Chahe, Amirhosein and Wang, Chenan and Jeyapratap, Abhishek and Xu, Kaidi and Zhou, Lifeng},
    booktitle = {Robotics: Science and Systems (RSS)},
    year      = {2024}
  }
---

## Motivation

The decision-making of an autonomous vehicle has to be robust to adversarial attacks, and physical adversarial examples are among the easiest to deploy. Classical physical attacks have two limitations:

1. the patch is **co-located with the target**, for example a sticker on the traffic sign itself, and
2. its effectiveness **drops across viewing angles, distances and lighting**.

We probe a more flexible and stealthy threat to strengthen autonomous driving security: **dynamic** adversarial patches, shown on a screen mounted on a **moving** vehicle, that deceive the object detector of another vehicle and, through it, its decisions.

## Contributions

- A **dynamic adversarial patch** attack in which the patch is not co-located with its target, and can change and move.
- The **Screen Image Transformation Network (SIT-Net)**, which models how an image changes when it is shown on a screen and seen by a camera, narrowing the gap between simulation and the real world.
- A **positional loss** in adversarial training that increases the success rate of the dynamic attack.
- A shift from attacking perception alone to **influencing the decision-making** of self-driving systems.

<div id="video" class="pub-video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/Wh2sPYpWczQ" title="Dynamic Adversarial Attacks on Autonomous Driving Systems video" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>
</div>
<p class="caption">At the intersection, the patch on the screen car makes the camera car detect a "go" sign as a "stop" sign, so the screen car passes first.</p>

## Attack setup

Two robot cars meet at an intersection with a traffic sign. The **camera car** perceives its surroundings with a DNN-based object detector and LiDAR. The **patch car** carries a screen that displays adversarial patches. The goal is to maximize the probability that the camera car's detector misclassifies the traffic sign, and so to change its decision.

<div>
{% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/setup.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Camera car point of view, top view of the patch car, screen, traffic sign and camera car, and the LiDAR map" caption="Experiment setup: the camera car's point of view, a top view of the intersection, and the LiDAR map." %}
</div>

<div class="pub-row">
  <figure>
    <video src="{{ '/assets/video/publications/dynamic_attack_camera_view.mp4' | relative_url }}" autoplay muted loop playsinline class="rounded z-depth-1" style="width: 100%;"></video>
    <figcaption>Camera car point of view.</figcaption>
  </figure>
  <figure>
    <video src="{{ '/assets/video/publications/dynamic_attack_lidar_view.mp4' | relative_url }}" autoplay muted loop playsinline class="rounded z-depth-1" style="width: 100%;"></video>
    <figcaption>LiDAR map of the same run.</figcaption>
  </figure>
</div>

Given benign images $$x$$, the patch $$\delta$$ is applied through a transformation $$T$$ that depends on the positions of the two cars $$s_c, s_p$$ and environmental parameters $$\phi$$, and is optimized so that the detector $$f$$ with weights $$\theta$$ predicts the target class and box:

$$
\max_{\delta}\; P\big[f\big(\pi(x, \delta, s_c, s_p), \theta\big) = (p_{\text{target}}, b_{\text{target}})\big]
\quad \text{s.t.} \quad \pi(x, \delta, s_c, s_p) = x + T(\delta, s_c, s_p, \phi)
$$

The objective combines the **prediction confidence** of the target class with a **positional loss** that keeps the fooled box on the original object:

$$
\mathcal{O}(\delta) = \mathbb{E}\Big[\, p_{\text{target}}(i)\, p_{\text{obj}}(i) \cdot \mathrm{IoU}\big(b_{\text{target}}(i),\, b_{\text{orig}}\big) \Big], \qquad i \in \mathbb{M}
$$

where $$\mathbb{M}$$ is the set of all predictions, $$p_{\text{target}}$$ the class probability, $$p_{\text{obj}}$$ the objectness probability, and the IoU is taken between the predicted box and the original object's box.

## Dataset for patch optimization

We collected more than **8,000 synchronized LiDAR and camera frames**, and clustered them by the positions of the patch car and the target sign (near, mid and far). Optimizing a patch per cluster adapts it to where the two cars are.

<div>
{% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/dataset.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Example images from the dataset and the clustered 2D positions of the patch car and target" caption="Left: example images with the screen, sign and car labelled. Right: clustered 2D positions of the patch car and the target." %}
</div>

## Screen Image Transformation Network (SIT-Net)

A patch looks different on a real screen than it does when pasted into an image in simulation. SIT-Net learns the color and contrast transformation that a displayed patch goes through, so that patches optimized in simulation stay effective on the road. It is trained with a weighted sum of a pixel-wise MSE loss, a perceptual loss on the first nine layers of a pretrained VGG19, and a total-variation loss for smoothness.

<div class="pub-row">
  <div>
  {% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/sim_vs_real.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Simulated and real-world patch attacks with detector outputs" caption="Simulated versus real-world patch attack." %}
  </div>
  <div>
  {% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/sitnet.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="SIT-Net maps an input patch to a prediction of how it looks in the real world" caption="SIT-Net predicts how an input patch will look once displayed and captured." %}
  </div>
</div>

## Patch optimization pipeline

The dataset is clustered, each candidate patch is passed through SIT-Net and placed into the camera images by a patch applier, and the patch is updated by backpropagating through the object detector.

<div>
{% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/patch_pipeline.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Patch optimization pipeline: clustered dataset, SIT-Net, patch applier, DNN object detector and backpropagation" caption="Patch optimization: K-means clustering of the camera and LiDAR data, SIT-Net transformation, patch application, and backpropagation through the detector." %}
</div>

## Results

Dynamic patches clearly outperform static and printed patches at turning other signs into a "stop" sign, and stay effective over a wider range of distances and angles.

<div class="pub-stats">
  <div class="pub-stat"><span class="num">39.9%</span><span class="label">success, dynamic patch ("go straight" sign)</span></div>
  <div class="pub-stat"><span class="num">30.0%</span><span class="label">static patch</span></div>
  <div class="pub-stat"><span class="num">1.3%</span><span class="label">printed patch</span></div>
</div>

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Target sign</th><th>Dynamic</th><th>Static</th><th>Printed</th><th>Benign</th></tr>
  </thead>
  <tbody>
    <tr><td>Go straight</td><td><strong>39.9%</strong></td><td>30.0%</td><td>1.3%</td><td>0.0%</td></tr>
    <tr><td>Turn</td><td><strong>27.4%</strong></td><td>22.1%</td><td>3.0%</td><td>0.0%</td></tr>
    <tr><td>Pedestrian</td><td><strong>18.0%</strong></td><td>15.2%</td><td>2.0%</td><td>0.0%</td></tr>
  </tbody>
  <caption>Attack success rate: how often the sign is detected as a "stop" sign.</caption>
</table>
</div>

<div>
{% include figure.liquid path="assets/img/publications/dynamic-adversarial-attacks/results_scatter.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Scatter plots of stop-sign confidence against distance for dynamic and static patches" caption="Confidence and distance of misclassified go-straight, turn and pedestrian signs (left to right) detected as stop signs, for dynamic (top) and static (bottom) patches." %}
</div>

## Conclusion

We introduced dynamic adversarial patches displayed on moving vehicles, built SIT-Net to model the screen-to-camera gap, and showed high attack success against autonomous robots in real-world tests across backgrounds and lighting conditions. Future work will develop real-time defenses that make autonomous driving systems more robust to such attacks.

## Talk slides

Presented at Robotics: Science and Systems (RSS) 2024 (Delft, the Netherlands). Scroll or use the buttons to move between slides; click a slide to enlarge it.

<div>
{% include slide_gallery.liquid id="rss-slides" dir="assets/img/publications/dynamic-adversarial-attacks/slides" count=14 title="Dynamic Adversarial Attacks RSS 2024 talk" pdf="/assets/pdf/slides/dynamic_adversarial_attacks_rss2024_slides.pdf" %}
</div>
