---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **M.S.**, Huazhong University of Science and Technology
* **B.S.**, Wuhan University of Technology

Work Experience
======
* **Apr 2026 – Present**: Xense Robotics Technology (Shanghai)
* **Jun 2024 – Mar 2026**: Huawei Technologies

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
* **xense-openpi** — π₀ / π₀-FAST / π₀.₅ vision-language-action models adapted to Xense platforms; fine-tuning and real-world deployment on BiARX5, BiFlexiv and XTac-UMI dual-arm rigs. [GitHub](https://github.com/Hubo1231/xense-openpi)
* **xense-tac-encoder** — Tactile encoder for robot manipulation. [GitHub](https://github.com/Hubo1231/xense-tac-encoder)

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
