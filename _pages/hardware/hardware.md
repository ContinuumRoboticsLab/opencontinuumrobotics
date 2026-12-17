---
permalink: /hardware/
layout: default
---

{% capture opentdcr_content %}
## OpenTDCR
Versatile Hardware for Tendon-Driven Continuum Robots

[Blog Post]({% post_url /2026-12-17-openTDCR %}){: .btn .btn--success}
[Project Page](https://continuumroboticslab.github.io/OpenTDCR/){: .btn .btn--info} 
[GitHub](https://github.com/ContinuumRoboticsLab/OpenTDCR){: .btn .btn--danger}
{% endcapture %}

<div style="display:flex; gap:1rem; align-items:flex-start; flex-wrap:wrap; margin-bottom:1rem;">
  <img src="/assets/images/openTDCR_wFranka_teaser.png"
       alt="OpenTDCR"
       style="width:400px; max-width:45%%; height:auto; flex:0 0 auto;" />
  <div style="flex:1 1 320px; min-width:280px;">
{{ opentdcr_content | markdownify }}
  </div>
</div> 

{% capture craft_content %}
## CRAFT - A Modular Design Library

<div style="display:flex; gap:0.6rem; flex-wrap:wrap; margin:0.6rem 0;">
  <img src="/assets/images/CRAFT_robot.gif" alt="CRAFT Robot" style="width:180px; height:auto;" />
  <img src="/assets/images/CRAFT_crawling.gif" alt="Crawling" style="width:220px; height:auto;" />
  <img src="/assets/images/CRAFT_hand.gif" alt="Hand" style="width:220px; height:auto;" />
</div>

[Paper](https://www.nature.com/articles/s44182-026-00107-x){: .btn .btn--info} 
[GitHub](https://github.com/ContinuumRoboticsLab/CRAFT){: .btn .btn--danger}
<!-- [Blog Post]({% post_url /2026-06-26-openCRMuJoCo %}){: .btn .btn--success} -->
{% endcapture %}

<div style="display:flex; gap:1rem; align-items:flex-start; flex-wrap:wrap; margin-bottom:1rem;">
  <img src="/assets/images/craft.png"
       alt="CRAFT"
       style="width:400px; max-width:45%%; height:auto; flex:0 0 auto;" />
  <div style="flex:1 1 320px; min-width:280px;">
{{ craft_content | markdownify }}
  </div>
</div>

![](/assets/images/posts/hands-on/openCR_actuationModule.jpg){: .align-left style="width:400px;max-width:45%;height:auto;"}
## OpenCR Actuation Module

CAD design, component lists, assembly instructions, and software for you to create your continuum robot.

[Paper](https://arxiv.org/pdf/2304.11850.pdf){: .btn .btn--info} 
[Blog Post]({% post_url /2023-04-28-one-actuation-module %}){: .btn .btn--info}
[GitHub](https://github.com/ContinuumRoboticsLab/OpenCR-Hardware){: .btn .btn--danger} 
[Video](https://youtu.be/0MefE64Gw0U){: .btn .btn--success}

