---
layout: publication
permalink: /publications/game-theoretic-racing/
title: Combining Deep Learning and Game Theory for Path Planning in Autonomous Racing Cars
description: "Project page for Combining Deep Learning and Game Theory for Path Planning in Autonomous Racing Cars (ICRoM 2022): LSTM opponent prediction and game-theoretic decisions for overtaking and blocking in CARLA."
venue_abbr: ICRoM
year: 2022
venue: RSI International Conference on Robotics and Mechatronics (ICRoM), 2022
authors: >-
  A. Ardekani, <span class="me">A. Chahe</span>, M. Hairi Yazdi
links:
  - name: IEEE Xplore
    url: https://ieeexplore.ieee.org/document/10025073
    icon: fa-solid fa-book-open
tldr: >-
  A racing car has to plan around an opponent that reacts to it. We predict the opponent's behavior with LSTMs and
  choose our own maneuver with game theory, so the car can decide when to overtake and when to block.
bibtex: |
  @inproceedings{ardekani2022combining,
    title     = {Combining Deep Learning and Game Theory for Path Planning in Autonomous Racing Cars},
    author    = {Ardekani, A. and Chahe, A. and Hairi Yazdi, M.},
    booktitle = {RSI International Conference on Robotics and Mechatronics (ICRoM)},
    year      = {2022}
  }
---

## Overview

Racing is a competitive multi-agent problem: the best path depends on what the opponent will do, and the opponent's choice depends on ours. This work brings learning and strategic reasoning together for path planning in autonomous racing.

- **Opponent behavior prediction** with LSTM networks.
- **Game-theoretic decision making** with payoff matrices over the two cars' options.
- **Simulation in CARLA.**

The same ideas apply to competitive multi-agent scenarios and strategic path planning in general.

## Overtaking and blocking

<div class="pub-row">
  <figure>
    <video src="{{ '/assets/video/publications/racing_overtaking.mp4' | relative_url }}" autoplay muted loop playsinline class="rounded z-depth-1" style="width: 100%;"></video>
    <figcaption>Overtaking.</figcaption>
  </figure>
  <figure>
    <video src="{{ '/assets/video/publications/racing_blocking.mp4' | relative_url }}" autoplay muted loop playsinline class="rounded z-depth-1" style="width: 100%;"></video>
    <figcaption>Blocking.</figcaption>
  </figure>
</div>
