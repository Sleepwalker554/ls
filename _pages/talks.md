---
layout: single
title: "Conference & Talk"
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

## Conferences

### <img class="event-logo" src="{{ base_path }}/images/logos/slt-2026.png" alt=""> IEEE SLT 2026

*December 13–16, 2026, Palermo, Italy*

At the [2026 IEEE Workshop on Spoken Language Technology](https://attend.ieee.org/slt-2026/), I presented a poster on our paper [Emotion Across Speech and Faces: Shared Affective Mechanisms in Multimodal Foundation Models](https://arxiv.org/abs/2608.17102).

[Poster]({{ base_path }}/Conference/SLT/SLT_Poster.pdf)

<div class="poster-viewer" data-pdf="{{ base_path }}/Conference/SLT/SLT_Poster.pdf" tabindex="0" role="region" aria-label="IEEE SLT 2026 poster"><p>Loading poster…</p></div>

<figure class="third">
{% for photo in page.slt_photos %}<a href="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</figure>

### <img class="event-logo" src="{{ base_path }}/images/logos/aacl-ijcnlp-2026.png" alt=""> AACL-IJCNLP 2026

*November 6–10, 2026, Hengqin, China*

At the [5th AACL & 15th IJCNLP](https://2026.aaclnet.org/), I gave an oral presentation of our main conference paper [Cleaner Speech, Weaker Generalization: Revisiting Pitt-Derived Benchmarks for Alzheimer's Disease Detection](https://aclanthology.org/2026.aacl-long.62/).

[Slides]({{ base_path }}/Conference/AACL/AACL_Presentation.pdf), [Poster]({{ base_path }}/Conference/AACL/AACL_Poster.pdf)

<div class="poster-viewer" data-pdf="{{ base_path }}/Conference/AACL/AACL_Poster.pdf" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 poster"><p>Loading poster…</p></div>

<figure class="third">
{% for photo in page.aacl_photos %}<a href="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</figure>

## Talks

### CLSP Student Seminar, Johns Hopkins University

*April 24, 2026, Baltimore, MD*

I gave a talk at the [Center for Language and Speech Processing (CLSP)](https://www.clsp.jhu.edu/) titled [Improving Cross-Domain Robustness of Speech-Based Alzheimer's Disease Detection with Unsupervised Domain Adaptation](https://www.clsp.jhu.edu/events/improving-cross-domain-robustness-of-speech-based-alzheimers-disease-detection-with-unsupervised-domain-adaptation-luqi-sun-april-24-2026/).

[Slides]({{ base_path }}/Conference/Talk/CLSP_Seminar.pdf)

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script>
(function () {
  if (window.pdfjsLib) {
    pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
  }
  document.querySelectorAll(".poster-viewer").forEach(function (viewer) {
    function fail() {
      viewer.innerHTML = '<p>The poster could not be displayed here. <a href="' + viewer.dataset.pdf + '">Open poster</a></p>';
    }
    if (!window.pdfjsLib) { fail(); return; }
    pdfjsLib.getDocument(viewer.dataset.pdf).promise.then(function (doc) {
      return doc.getPage(1);
    }).then(function (page) {
      // Render at a fixed high resolution; CSS scales the canvas to the box width
      var viewport = page.getViewport({ scale: 1800 / page.getViewport({ scale: 1 }).width });
      var canvas = document.createElement("canvas");
      canvas.width = Math.floor(viewport.width);
      canvas.height = Math.floor(viewport.height);
      return page.render({ canvasContext: canvas.getContext("2d"), viewport: viewport }).promise.then(function () {
        viewer.innerHTML = "";
        viewer.appendChild(canvas);
      });
    }).catch(fail);
  });
})();
</script>
