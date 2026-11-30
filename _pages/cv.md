---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /cv-json/
  - /resume-json
---

**Sunkai LYU** · Ph.D. student, HKUST IEDA<br>
[{{ site.author.email }}](mailto:{{ site.author.email }}) · [GitHub](https://github.com/{{ site.author.github }})

## Education

**Hong Kong University of Science and Technology**<br>
Ph.D. student, Department of Industrial Engineering and Decision Analytics · Current

**Peking University**<br>
B.Sc. in Biostatistics, School of Mathematical Sciences · 2026

## Research interests

Optimization, large language models, statistical learning, and AI for science. I am particularly interested in work with clear mathematical foundations and interpretability.

## Selected projects & contributions

{% for work in site.data.recent_work %}
### {{ work.title }}

{{ work.date | date: "%B %Y" }} · {{ work.status }}

{{ work.summary }} [{{ work.link_label }}]({{ work.url }})
{% endfor %}

## Academic background

Statistics, computer science, and mathematics.

## Contact

I welcome opportunities for research discussion and collaboration. Please reach out at [{{ site.author.email }}](mailto:{{ site.author.email }}).

<button class="academic-button cv-print" type="button" onclick="window.print()">Print / Save as PDF <span aria-hidden="true">↗</span></button>
