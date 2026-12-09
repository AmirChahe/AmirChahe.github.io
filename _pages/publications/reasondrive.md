---
layout: publication
permalink: /publications/reasondrive/
title: "ReasonDrive: Efficient Visual Question Answering for Autonomous Vehicles with Reasoning-Enhanced Small Vision-Language Models"
description: "Project page for ReasonDrive (CVPR 2025 Workshops): fine-tuning small vision-language models on GPT-4o reasoning chains for driving question answering."
venue_abbr: CVPRW
year: 2025
venue: IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), WDFM-AD Workshop, 2025
authors: >-
  <span class="me">Amirhosein Chahe</span>, <a href="https://zhourobotics.github.io/">Lifeng Zhou</a>
affiliations: Drexel University, Philadelphia, PA
links:
  - name: Paper
    url: https://arxiv.org/pdf/2504.10757
    icon: fa-solid fa-file-pdf
  - name: arXiv
    url: https://arxiv.org/abs/2504.10757
    icon: ai ai-arxiv
  - name: Code
    url: https://github.com/Zhourobotics/ReasonDrive
    icon: fa-brands fa-github
  - name: Dataset
    url: https://huggingface.co/datasets/ac4462/DriveLM-reasoning
    icon: fa-solid fa-database
  - name: Poster
    url: /assets/pdf/posters/reasondrive_cvprw2025_poster.pdf
    icon: fa-solid fa-image
tldr: >-
  Large VLMs are impractical to run in a car, and small ones rarely explain their decisions. We add GPT-4o reasoning
  chains to DriveLM and show that fine-tuning small VLMs on reasoning, rather than on answers alone, consistently
  improves their driving answers: Llama 3.2 11B with reasoning scores 2.6&times; higher accuracy than its answer-only version.
bibtex: |
  @inproceedings{chahe2025reasondrive,
    title     = {ReasonDrive: Efficient Visual Question Answering for Autonomous Vehicles with Reasoning-Enhanced Small Vision-Language Models},
    author    = {Chahe, Amirhosein and Zhou, Lifeng},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
    year      = {2025}
  }
---

## Research question

Vision-language models are promising for autonomous driving, but they often lack the transparent reasoning that safety-critical decisions need, and the large ones are too expensive to run on the vehicle. We ask: **does explicitly modeling reasoning during fine-tuning make small VLMs better at driving question answering and decisions?**

<div>
{% include figure.liquid path="assets/img/publications/reasondrive/parking_example.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Six camera views of a parking area and a comparison of reasoning from three Llama 3.2 11B variants" caption="A parking-area scene from DriveLM. The model fine-tuned with reasoning links the parked vehicles and pedestrians to braking gently to a stop, matching the ground truth; the answer-only model keeps going at the same speed." %}
</div>

## Approach

### Reasoning generation

We prompt **GPT-4o** with the six camera images, the original DriveLM question and its ground-truth answer, and ask it for structured, step-by-step reasoning that leads to that answer. The prompt depends on the question category:

<div class="pub-table-wrap">
<table class="pub-table">
  <thead><tr><th>Category</th><th>The reasoning should</th><th>Length</th></tr></thead>
  <tbody>
    <tr><td>Perception</td><td style="text-align: left;">identify objects, their positions and visual cues</td><td>1 sentence</td></tr>
    <tr><td>Prediction</td><td style="text-align: left;">forecast motion, interactions and traffic rules</td><td>1 to 2 sentences</td></tr>
    <tr><td>Planning</td><td style="text-align: left;">assess safety, options and their consequences</td><td>2 to 3 sentences</td></tr>
    <tr><td>Behavior</td><td style="text-align: left;">analyze patterns, the environment and intent</td><td>1 to 2 sentences</td></tr>
  </tbody>
  <caption>Category-specific prompting. Each reasoning chain is written inside &lt;think&gt; tags.</caption>
</table>
</div>

This produces a reasoning-enhanced version of DriveLM with reasoning for 5,280 question-answer pairs. It is available on Hugging Face as [ac4462/DriveLM-reasoning](https://huggingface.co/datasets/ac4462/DriveLM-reasoning).

<div>
{% include figure.liquid path="assets/img/publications/reasondrive/reasoning_generation.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Six camera views go to GPT-4o, which produces reasoning for perception, prediction, planning and behavior questions" caption="GPT-4o turns the multi-camera input, question and answer into category-specific reasoning for perception, prediction, planning and behavior questions." %}
</div>

### Fine-tuning

We compare three training variants on the same examples:

1. **Reason:** fine-tuned to produce the reasoning chain and then the answer.
2. **Simple:** fine-tuned on the answer only.
3. **Instruct:** the original instruction-tuned model, without domain fine-tuning.

We test small VLMs from three families: **Llama 3.2** (11B), **LLaVA 1.5** (7B) and **Qwen 2.5 VL** (3B, 7B), fine-tuned with LoRA.

## Results

Reasoning-based fine-tuning consistently beats the alternatives, and **Llama3.2-11B-reason** performs best overall. Reasoning also improves text quality across the board, which suggests that it shapes better internal representations for driving decisions.

<div class="pub-stats">
  <div class="pub-stat"><span class="num">2.6&times;</span><span class="label">accuracy, Llama 3.2 11B (0.68 vs 0.26 answer-only)</span></div>
  <div class="pub-stat"><span class="num">2.1&times;</span><span class="label">accuracy, Qwen 2.5 VL 7B (0.67 vs 0.32)</span></div>
  <div class="pub-stat"><span class="num">3.2&times;</span><span class="label">ROUGE-L, Llama 3.2 11B (0.70 vs 0.22)</span></div>
</div>

<div class="pub-table-wrap">
<table class="pub-table">
  <thead>
    <tr><th>Model</th><th>Accuracy</th><th>ChatGPT</th><th>Match</th><th>BLEU-1</th><th>BLEU-2</th><th>BLEU-3</th><th>BLEU-4</th><th>ROUGE-L</th><th>CIDEr</th><th>Final</th></tr>
  </thead>
  <tbody>
    <tr class="group"><td colspan="11">Not fine-tuned (Instruct)</td></tr>
    <tr><td>Qwen2.5-3B-Instruct</td><td>0.00</td><td>0.73</td><td>0.26</td><td>0.02</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.12</td><td>0.00</td><td>0.35</td></tr>
    <tr><td>Qwen2.5-7B-Instruct</td><td>0.00</td><td>0.62</td><td>0.25</td><td>0.00</td><td>0.00</td><td>0.00</td><td>0.00</td><td>0.10</td><td>0.00</td><td>0.30</td></tr>
    <tr><td>Llava1.5-7B-Instruct</td><td>0.00</td><td>0.54</td><td>0.11</td><td>0.02</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.12</td><td>0.00</td><td>0.25</td></tr>
    <tr><td>Llama3.2-11B-Instruct</td><td>0.00</td><td>0.71</td><td>0.22</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.16</td><td>0.00</td><td>0.34</td></tr>
    <tr class="group"><td colspan="11">Fine-tuned without reasoning (simple)</td></tr>
    <tr><td>Qwen2.5-3B-simple</td><td>0.32</td><td>0.53</td><td>0.43</td><td>0.02</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.17</td><td>0.00</td><td>0.37</td></tr>
    <tr><td>Qwen2.5-7B-simple</td><td>0.32</td><td>0.46</td><td>0.34</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.01</td><td>0.13</td><td>0.01</td><td>0.33</td></tr>
    <tr><td>Llava1.5-7B-simple</td><td>0.61</td><td>0.63</td><td>0.37</td><td>0.75</td><td>0.68</td><td>0.62</td><td>0.55</td><td>0.71</td><td>0.18</td><td>0.54</td></tr>
    <tr><td>Llama3.2-11B-simple</td><td>0.26</td><td>0.48</td><td>0.38</td><td>0.10</td><td>0.07</td><td>0.05</td><td>0.04</td><td>0.22</td><td>0.00</td><td>0.34</td></tr>
    <tr class="group"><td colspan="11">Fine-tuned with reasoning (ours)</td></tr>
    <tr class="ours"><td>Qwen2.5-3B-reason</td><td>0.47</td><td>0.56</td><td>0.37</td><td>0.46</td><td>0.38</td><td>0.32</td><td>0.26</td><td>0.55</td><td>0.11</td><td>0.45</td></tr>
    <tr class="ours"><td>Qwen2.5-7B-reason</td><td>0.67</td><td>0.62</td><td>0.36</td><td>0.70</td><td>0.64</td><td>0.58</td><td>0.52</td><td>0.69</td><td>0.18</td><td>0.54</td></tr>
    <tr class="ours"><td>Llava1.5-7B-reason</td><td>0.66</td><td>0.56</td><td>0.33</td><td>0.70</td><td>0.64</td><td>0.58</td><td>0.52</td><td>0.68</td><td>0.16</td><td>0.51</td></tr>
    <tr class="ours"><td>Llama3.2-11B-reason</td><td><strong>0.68</strong></td><td><strong>0.62</strong></td><td>0.36</td><td>0.73</td><td>0.67</td><td>0.60</td><td>0.54</td><td>0.70</td><td>0.17</td><td><strong>0.55</strong></td></tr>
  </tbody>
  <caption>DriveLM evaluation. ChatGPT is the GPT-judged score; Final is the combined score.</caption>
</table>
</div>

The reasoning models also make safer calls. On a wet road, the models fine-tuned with reasoning decelerate gradually without braking, as the ground truth says, while the answer-only and instruct variants keep going, brake, or give generic advice:

<div>
{% include figure.liquid path="assets/img/publications/reasondrive/wet_road_example.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Camera views of a wet road and a table of answers from reason, simple and instruct models" caption="Wet-road scenario: answers from the reason, simple and instruct variants of four models." %}
</div>

## Conclusions

This is the first systematic study of reasoning-based fine-tuning for small VLMs in driving. Explicit reasoning improves performance without needing large models and makes the decision process interpretable, which matters in safety-critical settings. Future directions include larger datasets, safety-oriented metrics, robustness to edge cases, and real-world deployment studies.

## Poster

Presented at the WDFM-AD Workshop, CVPR 2025 (Nashville).

<div>
{% include figure.liquid path="assets/img/publications/reasondrive/poster.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="CVPR 2025 workshop poster for ReasonDrive" %}
</div>
<div class="pub-poster-actions">
  <a href="{{ '/assets/pdf/posters/reasondrive_cvprw2025_poster.pdf' | relative_url }}"><i class="fa-solid fa-file-pdf"></i> Download poster (PDF)</a>
</div>
