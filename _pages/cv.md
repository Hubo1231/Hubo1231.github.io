---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Research Interests
======
* Robotic Manipulation
* Vision-Language-Action (VLA) Foundation Models
* Integrating Reinforcement Learning with VLA
* Building Data Collection Pipelines

Skills
======
* Programming: Python
* Deep Learning: PyTorch
* Robot Simulation: Isaac Sim
* Hardware: Parallel-jaw grippers, dual-arm robot platforms

Projects
======

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
