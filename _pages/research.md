---
title: "Research"
permalink: /research/
---

My work sits between information systems and machine learning. I build models that combine text, audio and visual signals to understand how people engage with digital content, and I use causal inference methods such as difference-in-differences to measure the economic effects of real-world events.
<!-- TODO: edit the paragraph above in your own words -->

{% include interest-tags.html %}

{% assign r = site.data.research %}
{% if r.publications.size > 0 %}
## Journal articles

{% include pub-list.html items=r.publications %}
{% endif %}

{% if r.working_papers.size > 0 %}
## Working papers

{% include pub-list.html items=r.working_papers %}
{% endif %}

{% if r.work_in_progress.size > 0 %}
## Work in progress

{% include pub-list.html items=r.work_in_progress %}
{% endif %}

{% if r.conference_papers.size > 0 %}
## Conference papers

{% include pub-list.html items=r.conference_papers %}
{% endif %}

<p class="pub-note">For the full list and citations, see my <a href="https://scholar.google.com/citations?user=rpM3cqgAAAAJ">Google Scholar profile</a>.</p>
