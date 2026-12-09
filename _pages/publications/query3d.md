---
layout: publication
permalink: /publications/query3d/
title: "Query3D: LLM-Powered Open-Vocabulary Scene Segmentation with Language Embedded 3D Gaussians"
description: "Project page for Query3D (WACV 2025 LLVM-AD Workshop, Best Paper Award): LLM-generated query phrases for open-vocabulary 3D scene segmentation with Language Embedded 3D Gaussians in autonomous driving."
venue_abbr: WACVW
year: 2025
venue: IEEE/CVF Winter Conference on Applications of Computer Vision Workshops (WACVW), LLVM-AD Workshop, 2025
authors: >-
  <span class="me">Amirhosein Chahe</span>, <a href="https://zhourobotics.github.io/">Lifeng Zhou</a>
affiliations: Drexel University, Philadelphia, PA
award: Best Paper Award, LLVM-AD Workshop at WACV 2025
links:
  - name: Paper
    url: https://arxiv.org/pdf/2408.03516
    icon: fa-solid fa-file-pdf
  - name: arXiv
    url: https://arxiv.org/abs/2408.03516
    icon: ai ai-arxiv
  - name: Code
    url: https://github.com/Zhourobotics/Query-3DGS-LLM
    icon: fa-brands fa-github
  - name: Slides
    url: /assets/pdf/slides/query3d_wacvw2025_slides.pdf
    icon: fa-solid fa-person-chalkboard
tldr: >-
  Language Embedded 3D Gaussians can segment a driving scene from a text query, but only with short queries and
  fixed comparison phrases. Query3D lets an LLM turn contextual questions into the right query, helping and
  canonical phrases, and shows that small fine-tuned LLMs come close to GPT-3.5 Turbo for on-device use.
bibtex: |
  @inproceedings{chahe2025query3d,
    title     = {Query3D: LLM-Powered Open-Vocabulary Scene Segmentation with Language Embedded 3D Gaussians},
    author    = {Chahe, Amirhosein and Zhou, Lifeng},
    booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision Workshops (WACVW)},
    year      = {2025}
  }
---

## Overview

- A new approach that combines **Language Embedded 3D Gaussians** (LE3DGS) with **large language models** for open-vocabulary scene querying in autonomous driving.
- LLMs generate **contextual query phrases and helping words** for segmentation and scene interpretation.
- A **fine-tuning strategy** that lets small LLMs run on the vehicle.

## The problem with fixed phrases

LE3DGS embeds a language feature map $$\mathcal{M}$$ in the 3D Gaussians. To segment a query such as "traffic signs", it computes a relevancy score between the query embedding $$p_{\text{quer}}$$ and a small set of predefined canonical phrases $$p_{\text{canon}}$$ ("object", "things", "stuff", "texture"):

$$
\text{relevancy} = \min_i \frac{\exp(\mathcal{M} \cdot p_{\text{quer}})}{\exp(\mathcal{M} \cdot p^{i}_{\text{canon}}) + \exp(\mathcal{M} \cdot p_{\text{quer}})}
$$

This has two limitations. The CLIP text encoder behind it shows **bag-of-words behavior**, losing the relations between words, and it has only about **20 effective tokens**, so long or complex queries do not work.

<div>
{% include figure.liquid path="assets/img/publications/query3d/le3dgs_limitation.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="LE3DGS relevancy score with predefined canonical phrases, highlighting unrelated regions for the query traffic signs" caption="With predefined canonical phrases, the query &quot;traffic signs&quot; also lights up large unrelated parts of the scene." %}
</div>

## LLM-powered query processing

LLMs understand the semantic relations between concepts, which addresses the bag-of-words limitation, and they can read long, complicated descriptions and turn them into the right phrases. Given a scene description and an object, the LLM returns the query, up to 3 **helping positives** and up to 6 scene-specific **canonical phrases**. The helping positives are concatenated with the query in the relevancy score:

$$
\text{relevancy} = \min_i \frac{\exp\big(\mathcal{M} \cdot (p_{\text{quer}} \Vert p_{\text{help}})\big)}{\exp(\mathcal{M} \cdot p^{i}_{\text{canon}}) + \exp\big(\mathcal{M} \cdot (p_{\text{quer}} \Vert p_{\text{help}})\big)}
$$

<div>
{% include figure.liquid path="assets/img/publications/query3d/llm_query.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="An LLM prompt with scene description and object query producing helping positives and canonical phrases" caption="For &quot;traffic signs&quot; on an overcast residential-commercial street, the LLM adds the helping positive &quot;warning signs&quot; and the canonical phrases &quot;cars&quot; and &quot;trees&quot;, and the segmentation focuses on the signs." %}
</div>

## System pipeline

The user can ask a high-level, contextual question. In the example below, "Driving through an intersection in an urban area on a sunny day, what objects should the driver pay attention to?", the LLM picks the relevant objects (cars, traffic lights and pedestrians) and generates the phrases for each. Their relevancy scores against the 3D language field segment every object consistently across camera views.

<div>
{% include figure.liquid path="assets/img/publications/query3d/pipeline.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Query3D pipeline from a contextual question to LLM-generated phrases, relevancy scores and multi-view segmentation" caption="Query3D answers a contextual query with cars (yellow), traffic lights (red) and pedestrians (purple) in the left, front and right views of the same 3D scene." %}
</div>

## Experiments

- **Dataset:** with GPT-3.5 Turbo as the expert model, we generate helping positives and canonical phrases for each query object on a subset of the WayveScenes101 dataset.
- **Fine-tuning:** we fine-tune instruction-tuned Qwen and Llama models on this data with LoRA.
- **Models:** GPT-3.5 Turbo (expert), Qwen2.5 (0.5B, 1.5B, 3B, 7B) and Llama 3.2 (1B, 3B).

<div>
{% include figure.liquid path="assets/img/publications/query3d/finetuning_qualitative.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Segmentation results for Qwen and Llama models before and after fine-tuning" caption="Segmentation with phrases from each model before (top) and after (bottom) fine-tuning. Fine-tuning improves every model." %}
</div>

## Results

GPT-3.5 Turbo performs best overall, and with helping positives it reaches an IoU of 0.32, accuracy of 0.94 and precision of 0.50. Fine-tuned small models approach the expert: Qwen2.5-1.5B-Finetuned reaches an IoU of 0.28 and Llama3.2-3B-Finetuned 0.26, clear gains over their instruction-tuned versions. The value of helping positives grows with model scale: larger models write more meaningful helping words, while those from smaller models can hurt segmentation.

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th rowspan="2">Model</th><th colspan="4">Without helping positives</th><th colspan="4">With helping positives</th></tr>
    <tr><th>IoU</th><th>Acc.</th><th>Prec.</th><th>mAP</th><th>IoU</th><th>Acc.</th><th>Prec.</th><th>mAP</th></tr>
  </thead>
  <tbody>
    <tr><td>Qwen2.5-0.5B-Instruct</td><td>0.16</td><td>0.68</td><td>0.22</td><td>0.42</td><td>0.08</td><td>0.75</td><td>0.13</td><td>0.32</td></tr>
    <tr><td>Qwen2.5-1.5B-Instruct</td><td>0.19</td><td>0.78</td><td>0.23</td><td>0.46</td><td>0.07</td><td>0.88</td><td>0.10</td><td>0.38</td></tr>
    <tr><td>Qwen2.5-3B-Instruct</td><td>0.18</td><td>0.75</td><td>0.24</td><td>0.47</td><td>0.05</td><td>0.77</td><td>0.15</td><td>0.34</td></tr>
    <tr><td>Qwen2.5-7B-Instruct</td><td>0.25</td><td>0.83</td><td>0.32</td><td>0.53</td><td>0.15</td><td>0.88</td><td>0.24</td><td>0.47</td></tr>
    <tr class="ours"><td>Qwen2.5-0.5B-Finetuned</td><td>0.17</td><td>0.86</td><td>0.24</td><td>0.51</td><td>0.15</td><td>0.87</td><td>0.22</td><td>0.42</td></tr>
    <tr class="ours"><td>Qwen2.5-1.5B-Finetuned</td><td><strong>0.28</strong></td><td>0.81</td><td><strong>0.37</strong></td><td>0.54</td><td>0.17</td><td>0.81</td><td>0.28</td><td>0.43</td></tr>
    <tr class="ours"><td>Qwen2.5-3B-Finetuned</td><td>0.27</td><td>0.86</td><td>0.35</td><td><strong>0.56</strong></td><td>0.17</td><td>0.86</td><td>0.24</td><td>0.45</td></tr>
    <tr class="ours"><td>Qwen2.5-7B-Finetuned</td><td>0.24</td><td>0.86</td><td>0.33</td><td>0.53</td><td>0.23</td><td>0.89</td><td>0.34</td><td>0.47</td></tr>
    <tr><td>Llama3.2-1B-Instruct</td><td>0.18</td><td>0.71</td><td>0.20</td><td>0.46</td><td>0.16</td><td>0.73</td><td>0.19</td><td>0.42</td></tr>
    <tr><td>Llama3.2-3B-Instruct</td><td>0.21</td><td>0.79</td><td>0.27</td><td>0.51</td><td>0.12</td><td>0.86</td><td>0.24</td><td>0.41</td></tr>
    <tr class="ours"><td>Llama3.2-1B-Finetuned</td><td>0.18</td><td>0.76</td><td>0.24</td><td>0.49</td><td>0.12</td><td>0.81</td><td>0.22</td><td>0.40</td></tr>
    <tr class="ours"><td>Llama3.2-3B-Finetuned</td><td>0.26</td><td>0.84</td><td>0.32</td><td>0.53</td><td>0.18</td><td>0.87</td><td>0.26</td><td>0.43</td></tr>
    <tr><td>GPT-3.5 Turbo (expert)</td><td>0.27</td><td><strong>0.90</strong></td><td>0.37</td><td>0.54</td><td><strong>0.32</strong></td><td><strong>0.94</strong></td><td><strong>0.50</strong></td><td><strong>0.54</strong></td></tr>
    <tr><td>Base (predefined phrases)</td><td>0.18</td><td>0.64</td><td>0.19</td><td>0.50</td><td>0.18</td><td>0.64</td><td>0.19</td><td>0.50</td></tr>
  </tbody>
  <caption>Open-vocabulary segmentation on WayveScenes101. Shaded rows are our fine-tuned models; bold is the best in each column.</caption>
</table>
</div>

## Conclusion

Integrating LLMs with Language Embedded 3D Gaussians improves open-vocabulary object segmentation in complex driving scenes, and fine-tuned small language models can match the larger expert model, which makes on-device deployment practical. Next, we want to connect this semantic understanding to driving planners and turn it into actionable information for decision-making.

## Talk slides

Presented at the LLVM-AD Workshop, WACV 2025 (Tucson, Arizona). Scroll or use the buttons to move between slides; click a slide to enlarge it.

<div class="pub-carousel-wrap">
<div class="pub-carousel" id="query3d-slides">
{% for i in (1..12) %}
  {% if i < 10 %}{% assign slide_num = i | prepend: '0' %}{% else %}{% assign slide_num = i | append: '' %}{% endif %}
  {% assign slide_path = 'assets/img/publications/query3d/slides/slide-' | append: slide_num | append: '.jpg' %}
  {% capture slide_caption %}Slide {{ i }} of 12{% endcapture %}
  {% capture slide_alt %}Query3D WACV 2025 talk, slide {{ i }}{% endcapture %}
  <div class="pub-slide">
  {% include figure.liquid path=slide_path class="img-fluid rounded z-depth-1" zoomable=true alt=slide_alt caption=slide_caption %}
  </div>
{% endfor %}
</div>
<div class="pub-carousel-nav">
  <button type="button" aria-label="Previous slide" onclick="var c = document.getElementById('query3d-slides'); c.scrollBy({ left: -c.clientWidth, behavior: 'smooth' });"><i class="fa-solid fa-chevron-left"></i> Previous</button>
  <button type="button" aria-label="Next slide" onclick="var c = document.getElementById('query3d-slides'); c.scrollBy({ left: c.clientWidth, behavior: 'smooth' });">Next <i class="fa-solid fa-chevron-right"></i></button>
</div>
</div>
<div class="pub-poster-actions">
  <a href="{{ '/assets/pdf/slides/query3d_wacvw2025_slides.pdf' | relative_url }}"><i class="fa-solid fa-file-pdf"></i> Download slides (PDF)</a>
</div>
