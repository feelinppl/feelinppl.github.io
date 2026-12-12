---
title: "CV"
permalink: /cv/
---

<!-- TODO: put your CV PDF at assets/files/cv.pdf and uncomment the next line -->
<!-- [Download CV (PDF)]({{ '/assets/files/cv.pdf' | relative_url }}){: .btn .btn--primary} -->

## Education

- **Ph.D. in Information Systems** (in progress) · Yonsei University, Seoul
- **MSc in Applied Social Data Science** · London School of Economics and Political Science (LSE), London
<!-- TODO: add years and earlier degrees, e.g. - **B.A. in ...** · University, Year -->

## Research interests

{% include interest-tags.html %}

## Journal articles

{% include pub-list.html items=site.data.research.publications %}

## Conference papers

{% include pub-list.html items=site.data.research.conference_papers %}

{% if site.data.research.working_papers.size > 0 %}
## Working papers

{% include pub-list.html items=site.data.research.working_papers %}
{% endif %}

{% if site.data.research.work_in_progress.size > 0 %}
## Work in progress

{% include pub-list.html items=site.data.research.work_in_progress %}
{% endif %}

<!-- TODO: add sections such as Research experience, Teaching, Awards, Skills
## Skills
- Python, PyTorch, R, SQL
-->
