---
layout: publication
permalink: /publications/whats-hidden-matters/
title: "What's Hidden Matters: Identifying Planning-Critical Occluded Agents using Vision-Language Models"
description: "Project page for What's Hidden Matters (IROS 2026): ranking occluded agents by their impact on the ego plan with Planning KL-divergence and training vision-language models to find and explain them."
venue_abbr: IROS
year: 2026
venue: IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2026
authors: >-
  <span class="me">Amirhosein Chahe</span><sup>1,2</sup>, Tyler Naes<sup>1</sup>, Jovin D'sa<sup>1</sup>,
  Faizan M. Tariq<sup>1</sup>, Sangjae Bae<sup>1</sup>, <a href="https://zhourobotics.github.io/">Lifeng Zhou</a><sup>2</sup>,
  David Isele<sup>1</sup>
affiliations: >-
  <sup>1</sup>Honda Research Institute USA, San Jose, CA &nbsp;&nbsp; <sup>2</sup>Drexel University, Philadelphia, PA
links:
  - name: Paper
    url: https://arxiv.org/pdf/2607.00283
    icon: fa-solid fa-file-pdf
  - name: arXiv
    url: https://arxiv.org/abs/2607.00283
    icon: ai ai-arxiv
  - name: Video
    url: "#video"
    icon: fa-solid fa-video
  - name: Poster
    url: /assets/pdf/posters/whats_hidden_matters_iros2026_poster.pdf
    icon: fa-solid fa-image
  - name: Slides
    url: /assets/pdf/slides/whats_hidden_matters_iros2026_slides.pdf
    icon: fa-solid fa-person-chalkboard
  - name: Project website
    url: https://amirhoseinch.github.io/whats-hidden-matters/
    icon: fa-solid fa-globe
tldr: >-
  Not every occlusion matters. We rank hidden agents by how much they would change the ego vehicle's plan
  (Planning KL-divergence), use GPT-5 to annotate the ones that matter most on nuScenes, and fine-tune
  vision-language models to find and explain them. Small fine-tuned models beat much larger zero-shot ones.
bibtex: |
  @inproceedings{chahe2026whats,
    title     = {What's Hidden Matters: Identifying Planning-Critical Occluded Agents using Vision-Language Models},
    author    = {Chahe, Amirhosein and Naes, Tyler and D'sa, Jovin and Tariq, Faizan M. and Bae, Sangjae and Zhou, Lifeng and Isele, David},
    booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
    year      = {2026}
  }
---

## The hidden agent problem

Autonomous vehicles constantly drive past regions their sensors cannot see, and the actor that matters most for the next few seconds may be hidden in one of them. Current approaches either treat every occlusion with the same worst-case conservatism, which makes the car needlessly defensive, or they reason about hidden space without asking how much it would change the plan.

Our key insight is that **occlusions are not equally important**. A truck about to pull out of a construction gate behind a parked flatbed is very different from one parked behind a barrier. We bridge perception and planning by teaching vision-language models (VLMs) to find and reason about the specific hidden agents that matter for the ego vehicle's trajectory.

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/hidden_agent_problem.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Front-left and front camera views of a truck hidden behind a parked flatbed, with the bird's-eye view of the scene" caption="A truck hidden behind a parked flatbed, seen from the front-left and front cameras, and the same scene in bird's-eye view." %}
</div>

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/occlusion_context.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Two camera views of a construction zone with partially visible vehicles" caption="Context decides how much an occlusion matters: a vehicle that may merge into the ego path is not the same as one parked behind a barrier." %}
</div>

<div id="video">
<figure>
  <video src="{{ '/assets/video/publications/whats_hidden_matters.mp4' | relative_url }}" poster="{{ '/assets/img/publications/whats-hidden-matters/video_poster.jpg' | relative_url }}" controls preload="metadata" playsinline class="rounded z-depth-1" style="width: 100%;"></video>
  <figcaption>Project video.</figcaption>
</figure>
</div>

## Approach

The work has three parts:

1. **Planning-based critical agent identification.** We use Planning KL-divergence (PKL) to systematically rank the hidden agents in nuScenes by their impact on the ego plan, so that we focus on occlusions that actually change the trajectory.
2. **A planning-aware occlusion dataset.** For the most important hidden agents, GPT-5 writes structured annotations that capture the visual evidence, spatial reasoning and predicted action.
3. **VLM fine-tuning and benchmark.** We fine-tune and benchmark a wide range of VLMs on identifying and reasoning about the most critical hidden agents.

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/pipeline.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Pipeline from nuScenes and Occ3D visibility to PKL ranking in bird's-eye view to a GPT-5 structured annotation" caption="PKL-guided dataset generation. Visibility from Occ3D tells us which agents are hidden; PKL ranks them by planning impact (colour in the bird's-eye view); GPT-5 receives the multi-camera clip of the top-ranked agent and returns a structured annotation: the visual cue, agent and action hypotheses, occlusion analysis and a priority, sector and reason." %}
</div>

### Planning-based ranking

Planning KL-divergence measures how differently the ego vehicle would plan if it only saw the visible objects instead of all the objects in the scene, visible and hidden:

$$
\mathrm{PKL}(\mathcal{V}) = D_{\mathrm{KL}}\big(\, p(\tau \mid \text{all agents}) \;\big\Vert\; p(\tau \mid \mathcal{V}) \,\big)
$$

where $$\tau$$ is the ego trajectory and $$\mathcal{V}$$ the set of visible agents.

The **planning gain** of a hidden agent $$h_i$$ is how much revealing it reduces that divergence, which gives a natural importance ranking that ties perception directly to planning:

$$
\mathrm{Gain}(h_i) = \mathrm{PKL}(\mathcal{V}) - \mathrm{PKL}(\mathcal{V} \cup \{h_i\})
$$

The distribution is long-tailed: most hidden agents barely change the plan, while a small fraction are real safety risks. About 20% of scenes contain a safety-critical hidden agent, and revealing just the single most important hidden agent recovers about **64%** of the planning divergence on average.

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/pkl_distribution.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Histograms of PKL across samples and of the divergence recovered by revealing a single hidden object" caption="Left: PKL is long-tailed (mean 1.6, median 0.1). Right: share of the planning divergence recovered by revealing the single most important hidden agent (mean 63.5%, median 64.5%)." %}
</div>

### What the model must output

Every answer is one structured JSON record per timestep, so it is both interpretable and directly usable downstream. The example below is the hidden truck from the pipeline figure:

<div class="pub-table-wrap">
<table class="pub-table">
  <thead><tr><th>Field</th><th>Example</th></tr></thead>
  <tbody>
    <tr><td>Visual cue</td><td style="white-space: normal; text-align: left;">Partial visibility: <em>white cab edges and mirror peek between the slats of a nearer flatbed</em></td></tr>
    <tr><td>Camera</td><td style="text-align: left;">FRONT</td></tr>
    <tr><td>Agent class</td><td style="text-align: left;">Truck</td></tr>
    <tr><td>Action hypothesis</td><td style="text-align: left;"><em>Preparing to pull out from the gate</em></td></tr>
    <tr><td>Occlusion type</td><td style="text-align: left;">Occluded by agent</td></tr>
    <tr><td>Priority</td><td style="text-align: left;"><strong>High</strong></td></tr>
    <tr><td>Sector (BEV)</td><td style="text-align: left;">Ahead-Left</td></tr>
    <tr><td>Reasoning</td><td style="white-space: normal; text-align: left;"><em>Truck emerging from a construction gate on the left, hidden by a parked flatbed and site structures, directly impacts the ego path</em></td></tr>
  </tbody>
</table>
</div>

## Benchmark and training

<div class="pub-stats">
  <div class="pub-stat"><span class="num">1,250</span><span class="label">nuScenes video clips (1,000 train / 250 val)</span></div>
  <div class="pub-stat"><span class="num">22,500</span><span class="label">camera frames</span></div>
  <div class="pub-stat"><span class="num">3,750</span><span class="label">GPT-5 JSON labels</span></div>
  <div class="pub-stat"><span class="num">17+</span><span class="label">base and fine-tuned VLMs benchmarked</span></div>
</div>

- **General-purpose VLMs:** Qwen2.5-VL (3B to 72B), InternVL3.5 (1B to 38B), Gemma-3 (4B to 27B) and MiniCPM-V 4.5 (7B).
- **Driving VLMs:** DriveMM, DriveLM and DriveGPT4.
- **Metrics:** agent class, camera view (localization), occluder, priority (high / medium / low) and predicted action.
- **Training:** LoRA with rank 16 for 3 epochs on 4 H100 GPUs, the same recipe for every model.

## Results

Fine-tuning on our PKL-guided data improves **every** model, with gains of 47% to 480% from task-specific training. Models learn to infer intentions from partial visual evidence, with a gain of +0.34 in action prediction. And efficiency beats scale: a fine-tuned 3B model outperforms the zero-shot 72B model.

<div class="pub-figure-medium">
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/main_results.png" class="img-fluid rounded z-depth-1 pub-figure-white" zoomable=true alt="Bar chart of average accuracy for zero-shot and fine-tuned VLMs" caption="Average accuracy over the 7 categorical fields, zero-shot (grey) versus fine-tuned on our data (blue). The dashed line is zero-shot Qwen2.5-VL-72B." %}
</div>

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Model</th><th>Avg. class accuracy</th><th>Avg. class F1</th><th>Action (hybrid)</th><th>Overall hamming acc.</th></tr>
  </thead>
  <tbody>
    <tr><td>Qwen2.5-VL-72B, zero-shot</td><td>0.440</td><td>0.406</td><td>0.093</td><td>0.385</td></tr>
    <tr class="ours"><td>Qwen2.5-VL-3B, fine-tuned (ours)</td><td>0.478</td><td>0.436</td><td>0.410</td><td>0.458</td></tr>
  </tbody>
  <caption>A 24&times; smaller model fine-tuned on PKL-guided data beats the largest zero-shot model on every metric.</caption>
</table>
</div>

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/examples.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Two examples of fine-tuned Qwen2.5-VL-7B predictions compared with ground truth" caption="Fine-tuned Qwen2.5-VL-7B. Top: a success, where every field matches the ground truth. Bottom: a failure, where a car that is moving forward is predicted as stopped at the curb and placed in the wrong camera." %}
</div>

### Ablation: PKL-guided versus random selection

Same models, same validation set; the only difference is which hidden agent is annotated for training. Selecting agents by planning impact gives a consistent improvement of about 30%.

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Model</th><th>Selection</th><th>Avg. accuracy</th><th>Avg. precision</th><th>Avg. F1</th><th>Action (hybrid)</th><th>Hamming acc.</th></tr>
  </thead>
  <tbody>
    <tr><td>Qwen2.5-VL-7B</td><td>Random</td><td>0.405</td><td>0.446</td><td>0.350</td><td>0.410</td><td>0.394</td></tr>
    <tr class="ours"><td></td><td>PKL</td><td>0.543 (+0.138)</td><td>0.533 (+0.087)</td><td>0.514 (+0.164)</td><td>0.435 (+0.025)</td><td>0.516 (+0.122)</td></tr>
    <tr><td>InternVL3.5-8B</td><td>Random</td><td>0.429</td><td>0.419</td><td>0.382</td><td>0.406</td><td>0.413</td></tr>
    <tr class="ours"><td></td><td>PKL</td><td>0.565 (+0.136)</td><td>0.486 (+0.067)</td><td>0.496 (+0.114)</td><td>0.440 (+0.034)</td><td>0.533 (+0.120)</td></tr>
  </tbody>
</table>
</div>

## Limitations and next steps

- **Limitations:** the dataset is limited to nuScenes, with its urban bias and long tail, and GPT-5 annotations may carry the annotator's biases.
- **Applications:** allocating perception and multi-agent resources where they matter, and safer, more natural driving behavior.
- **Next:** multi-agent occlusion reasoning, integrating the VLM with a planner, and generalization across datasets.

## Talk slides

Slides from the 3-minute talk at IROS 2026 (slides 8 to 11 are backup slides). Scroll or use the buttons to move between slides; click a slide to enlarge it.

<div>
{% include slide_gallery.liquid id="iros-slides" dir="assets/img/publications/whats-hidden-matters/slides" count=11 title="What's Hidden Matters IROS 2026 talk" pdf="/assets/pdf/slides/whats_hidden_matters_iros2026_slides.pdf" %}
</div>

## Poster

Presented at IROS 2026.

<div>
{% include figure.liquid path="assets/img/publications/whats-hidden-matters/poster.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="IROS 2026 poster for What's Hidden Matters" %}
</div>
<div class="pub-poster-actions">
  <a href="{{ '/assets/pdf/posters/whats_hidden_matters_iros2026_poster.pdf' | relative_url }}"><i class="fa-solid fa-file-pdf"></i> Download poster (PDF)</a>
</div>
