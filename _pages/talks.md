---
layout: single
title: "Conferences & Talk"
hide_title: true # the page starts with its first section heading
permalink: /talks/
author_profile: true
slt_photos:
  - file: "1.jpg"
    alt: "SLT 2026 sign at the entrance, Palermo"
  - file: "2.jpg"
    alt: "SLT 2026 conference badge"
  - file: "3.jpg"
    alt: "Our poster at SLT 2026"
  - file: "4.jpg"
    alt: "The poster session at SLT 2026"
  - file: "5.jpg"
    alt: "The terrace at the conference venue, Palermo"
  - file: "6.jpg"
    alt: "View of the sea and mountains from the conference venue, Palermo"
aacl_photos:
  - file: "1.jpg"
    alt: "AACL-IJCNLP 2026 conference badge"
  - file: "2.jpg"
    alt: "AACL-IJCNLP 2026 banner, Hengqin"
  - file: "3.jpg"
    alt: "AACL-IJCNLP 2026 conference bag"
---

{% include base_path %}

<h2 class="section-heading">Conference Attendance</h2><hr />

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/slt-2026.png" alt=""> IEEE SLT 2026

*December 13–16, 2026, Palermo, Italy*

At the [2026 IEEE Workshop on Spoken Language Technology](https://attend.ieee.org/slt-2026/), I presented a poster on our paper [Emotion Across Speech and Faces: Shared Affective Mechanisms in Multimodal Foundation Models](https://arxiv.org/abs/2608.17102).
{: .event__card-only}

<p class="event__type">Poster Presentation</p>

<p class="link-buttons event__card-only">{% include link-button.html name="Poster" url="/Conference/SLT/SLT_Poster.pdf" %}</p>

{% comment %} An image made from the PDF: drawing the PDF itself on every visit is slow. If the PDF changes, make the image again. {% endcomment %}
<div class="pdf-viewer" style="--page-ratio: 2600 / 2600" tabindex="0" role="region" aria-label="IEEE SLT 2026 poster"><div class="pdf-viewer__page"><img src="{{ base_path }}/Conference/SLT/SLT_Poster.webp" width="2600" height="2600" alt="IEEE SLT 2026 poster"></div></div>

<div class="photo-strip" tabindex="0" role="region" aria-label="IEEE SLT 2026 photos">
{% for photo in page.slt_photos %}<a href="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</div>

{% include event-paper.html paperurl="https://arxiv.org/abs/2608.17102" %}

</section>

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/aacl-ijcnlp-2026.png" alt=""> AACL-IJCNLP 2026

*November 6–10, 2026, Hengqin, China*

At the [5th AACL & 15th IJCNLP](https://2026.aaclnet.org/), I gave an oral presentation of our main conference paper [Cleaner Speech, Weaker Generalization: Revisiting Pitt-Derived Benchmarks for Alzheimer's Disease Detection](https://aclanthology.org/2026.aacl-long.62/).
{: .event__card-only}

<p class="event__type">Oral Presentation</p>

<p class="link-buttons event__card-only">{% include link-button.html name="Slides" url="/Conference/AACL/AACL_Presentation.pdf" %}{% include link-button.html name="Poster" url="/Conference/AACL/AACL_Poster.pdf" %}</p>

<div class="pdf-viewer pdf-viewer--slides event__card-only" data-pdf="{{ base_path }}/Conference/AACL/AACL_Presentation.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 slides"><p>Loading…</p></div>

{% comment %} An image made from the PDF: drawing the PDF itself on every visit is slow. If the PDF changes, make the image again. {% endcomment %}
<div class="pdf-viewer" style="--page-ratio: 2600 / 3676" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 poster"><div class="pdf-viewer__page"><img src="{{ base_path }}/Conference/AACL/AACL_Poster.webp" width="2600" height="3676" alt="AACL-IJCNLP 2026 poster"></div></div>

<div class="photo-strip" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 photos">
{% for photo in page.aacl_photos %}<a href="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</div>

{% include event-paper.html paperurl="https://aclanthology.org/2026.aacl-long.62/" %}

</section>

<h2 class="section-heading">Talks</h2><hr />

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/clsp.png" alt=""> CLSP Seminar, Johns Hopkins University

*April 24, 2026, Baltimore, MD*

I gave a talk at the [Center for Language and Speech Processing (CLSP)](https://www.clsp.jhu.edu/) titled [Improving Cross-Domain Robustness of Speech-Based Alzheimer's Disease Detection with Unsupervised Domain Adaptation](https://www.clsp.jhu.edu/events/improving-cross-domain-robustness-of-speech-based-alzheimers-disease-detection-with-unsupervised-domain-adaptation-luqi-sun-april-24-2026/).
{: .event__card-only}

<p class="event__type">Speaker</p>

<p class="link-buttons event__card-only">{% include link-button.html name="Slides" url="/Conference/Talk/CLSP_Seminar.pdf" %}</p>

<div class="pdf-viewer pdf-viewer--slides" data-pdf="{{ base_path }}/Conference/Talk/CLSP_Seminar.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="CLSP Seminar slides"><p>Loading…</p></div>

</section>

{% include photo-viewer.html %}

{% include pdf-viewer.html %}

{% include gallery-script.html %}

<dialog id="event-dialog" class="publication-dialog event-dialog" aria-labelledby="event-dialog-title">
  <div class="publication-dialog__body" tabindex="-1"></div>
</dialog>
{% comment %}
Clicking an event anywhere except its links and buttons opens a card with all its details.
The poster or slides box and the photos are moved into the card and back again on closing, so they still open enlarged from there.
{% endcomment %}
<script>
(function () {
  var dialog = document.getElementById("event-dialog");
  if (!dialog.showModal) return;
  var body = dialog.querySelector(".publication-dialog__body"), moved = [], stopGallery = null;
  function heading(text) {
    var h = document.createElement("h3");
    h.textContent = text;
    body.appendChild(h);
  }
  function borrow(item) {
    var placeholder = document.createElement("div");
    placeholder.style.margin = getComputedStyle(item).margin;
    placeholder.hidden = !item.offsetHeight;
    placeholder.style.height = item.offsetHeight + "px";
    var position = item.scrollTop / item.scrollHeight;
    item.replaceWith(placeholder);
    body.appendChild(item);
    moved.push({ item: item, placeholder: placeholder, position: position });
  }
  function open(panel) {
    var photos = panel.querySelector(".photo-strip"), paper = panel.querySelector(".event__paper");
    body.replaceChildren();
    var title = document.createElement("h2");
    title.id = "event-dialog-title";
    title.innerHTML = panel.querySelector("h3").innerHTML;
    body.appendChild(title);
    panel.querySelectorAll(":scope > p").forEach(function (p) { body.appendChild(p.cloneNode(true)); });
    dialog.showModal();
    panel.querySelectorAll(".pdf-viewer").forEach(function (viewer) {
      heading(viewer.classList.contains("pdf-viewer--slides") ? "Slides" : "Poster");
      borrow(viewer);
    });
    if (paper) {
      heading("Paper");
      Array.from(paper.children).forEach(function (p) { body.appendChild(p.cloneNode(true)); });
    }
    if (photos) {
      heading("Photos");
      borrow(photos);
      stopGallery = startGallery(photos);
    }
    moved.forEach(function (m) { m.item.scrollTop = m.position * m.item.scrollHeight; });
    body.scrollTop = 0;
    body.focus({ preventScroll: true });
  }
  document.querySelectorAll(".event").forEach(function (panel) {
    panel.classList.add("event--clickable");
    panel.tabIndex = 0;
    panel.addEventListener("click", function (event) {
      if (event.target.closest("a, button") || String(window.getSelection())) return;
      open(panel);
    });
    panel.addEventListener("keydown", function (event) {
      if (event.key === "Enter" && !event.target.closest("a, button")) { event.preventDefault(); open(panel); }
    });
  });
  dialog.addEventListener("click", function (event) { if (event.target === dialog) dialog.close(); });
  /* Closing an enlarged photo puts the focus back on it, which would keep the gallery paused. */
  document.getElementById("photo-viewer").addEventListener("close", function () {
    if (dialog.open) body.focus({ preventScroll: true });
  });
  dialog.addEventListener("close", function () {
    if (stopGallery) stopGallery();
    stopGallery = null;
    moved.forEach(function (m) {
      m.placeholder.replaceWith(m.item);
      if (m.position) m.item.scrollTop = m.position * m.item.scrollHeight;
    });
    moved = [];
  });
})();
</script>
