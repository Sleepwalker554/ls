---
layout: archive
title: "CV"
hide_title: true
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="event pdf-panel">
<div class="pdf-viewer pdf-viewer--document" data-pdf="{{ base_path }}/Luqi_CV.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="CV"><p>Loading…</p></div>
<p class="link-buttons">{% include link-button.html name="Download CV" url="/Luqi_CV.pdf" %}</p>
</div>

{% include pdf-viewer.html %}

{% comment %}
Previous text-based CV, hidden while the PDF viewer above is in use.
To roll back: delete the panel and the pdf-viewer include above
and remove this comment wrapper.

Education
======
* Master of Science in Engineering (M.S.E.) in Electrical and Computer Engineering, **Johns Hopkins University**, Aug 2025 – Present
  * GPA: 3.47/4.0
* **Dalian University of Technology**, Bachelor’s degree in Digital Media Technology, Sep 2021 – Jun 2025
  * Major GPA: 88.49/100

Research Experience
======
* **Aug 2025 – Present: Research Assistant, Johns Hopkins University**
  * [SMILE Lab](https://sites.google.com/view/jhusmile/homepage/members?authuser=0), affiliated with the [Center for Language and Speech Processing (CLSP)](https://www.clsp.jhu.edu/)
  * Advisor: Prof. [Berrak Sisman](https://engineering.jhu.edu/faculty/berrak-sisman/)
  * Research focus: Deep learning based speech and language processing

* **Feb 2024 – May 2025: Research Assistant, Dalian University of Technology**
  * Advisor: Prof. [Qiufen Xia](https://faculty.dlut.edu.cn/qfx/zh_CN/index.htm)
  * Research focus: Cold start latency optimization in serverless computing

Publications & Patents
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endcomment %}
