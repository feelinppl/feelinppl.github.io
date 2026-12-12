---
title: "Curriculum Vitae"
permalink: /cv/
---

{% assign r = site.data.research %}
<div class="cv">

<section class="cv-row">
  <h2 class="cv-label">Contact</h2>
  <div class="cv-body">
    <p>
      <a href="{{ '/' | relative_url }}">Website</a> ·
      <a href="https://scholar.google.com/citations?user=rpM3cqgAAAAJ">Google Scholar</a> ·
      <a href="https://github.com/feelinppl">GitHub</a>
      <!-- TODO: add an email address if you want one on the CV -->
    </p>
  </div>
</section>

<section class="cv-row">
  <h2 class="cv-label">Education</h2>
  <div class="cv-body">
    <div class="cv-item">
      <div class="cv-org">Yonsei University</div>
      <div>Ph.D. in Information Systems, in progress</div>
    </div>
    <div class="cv-item">
      <div class="cv-org">London School of Economics and Political Science (LSE)</div>
      <div>MSc in Applied Social Data Science (Merit), 2019</div>
      <ul class="cv-sub">
        <li>Dissertation: sentiment analysis of about 190,000 articles from major Korean news outlets, relating coverage of large business groups to their advertising spending and owner-family ownership (panel regression)</li>
      </ul>
    </div>
    <div class="cv-item">
      <div class="cv-org">Yonsei University</div>
      <div>B.A. in Communication, double major in Business Administration, 2012</div>
    </div>
  </div>
</section>

<section class="cv-row">
  <h2 class="cv-label">Peer-Reviewed Publications</h2>
  <div class="cv-body">
    {% include cv-pubs.html items=r.publications %}
  </div>
</section>

{% if r.conference_papers.size > 0 %}
<section class="cv-row">
  <h2 class="cv-label">Conference Papers</h2>
  <div class="cv-body">
    {% include cv-pubs.html items=r.conference_papers %}
  </div>
</section>
{% endif %}

{% if r.working_papers.size > 0 %}
<section class="cv-row">
  <h2 class="cv-label">Working Papers</h2>
  <div class="cv-body">
    {% include cv-pubs.html items=r.working_papers %}
  </div>
</section>
{% endif %}

{% if r.work_in_progress.size > 0 %}
<section class="cv-row">
  <h2 class="cv-label">Work in Progress</h2>
  <div class="cv-body">
    {% include cv-pubs.html items=r.work_in_progress %}
  </div>
</section>
{% endif %}

<section class="cv-row">
  <h2 class="cv-label">Awards</h2>
  <div class="cv-body">
    <ul class="cv-list">
      <li>1st Place, Beaver Works E-commerce NLP Hackathon, 2023 (team lead)</li>
      <li>Honorable Mention, 2nd ETRI Human Understanding AI Paper Competition (team lead; selected as one of 7 finalist teams)</li>
      <li>Academic Excellence Scholarship, Yonsei University, Spring 2008</li>
      <li>Honorable Mention, Samsung Mobile Display OLED Idea Contest, 2009</li>
    </ul>
  </div>
</section>

<section class="cv-row">
  <h2 class="cv-label">Professional Experience</h2>
  <div class="cv-body">
    <div class="cv-item">
      <div class="cv-org">WePet BioLab (위펫 바이오랩)</div>
      <div>Founder &amp; CEO, 2021–2023</div>
      <ul class="cv-sub"><li>Online commerce and digital content marketing in the pet market; applied text analysis to marketing</li></ul>
    </div>
    <div class="cv-item">
      <div class="cv-org">Richie International</div>
      <div>Founder &amp; CEO, 2013–2018</div>
      <ul class="cv-sub"><li>Online commerce and digital content marketing; one of three official importers of a leading Japanese hobby-tool brand in Korea</li></ul>
    </div>
    <div class="cv-item">
      <div class="cv-org">1Day1Song</div>
      <div>Co-founder, iPhone app planning, 2011</div>
      <ul class="cv-sub"><li>Angel investment from ignite spark; featured several times as an Editor’s Pick in the App Store Music category</li></ul>
    </div>
  </div>
</section>

<section class="cv-row">
  <h2 class="cv-label">Skills &amp; Certifications</h2>
  <div class="cv-body">
    <ul class="cv-list">
      <li><strong>Programming:</strong> Python, R, HTML/CSS</li>
      <li><strong>Methods:</strong> text analysis, sentiment analysis, topic modeling, social network analysis, multimodal deep learning, causal inference</li>
      <li><strong>Certification:</strong> ADsP (Advanced Data Analytics Semi-Professional), Korea Data Agency</li>
      <li><strong>Media tools:</strong> Photoshop, Premiere Pro, Illustrator, After Effects</li>
    </ul>
  </div>
</section>

<section class="cv-row">
  <h2 class="cv-label">Activities</h2>
  <div class="cv-body">
    <ul class="cv-list">
      <li>Mentor, mentoring program for children from multicultural families, Yonsei University</li>
    </ul>
  </div>
</section>

</div>

<p class="cv-updated">Last updated: {{ site.time | date: "%B %-d, %Y" }}</p>
