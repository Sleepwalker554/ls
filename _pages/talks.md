---
layout: single
title: "Conferences & Talk"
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

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/slt-2026.png" alt=""> IEEE SLT 2026

*December 13–16, 2026, Palermo, Italy*

At the [2026 IEEE Workshop on Spoken Language Technology](https://attend.ieee.org/slt-2026/), I presented a poster on our paper [Emotion Across Speech and Faces: Shared Affective Mechanisms in Multimodal Foundation Models](https://arxiv.org/abs/2608.17102).

[Poster]({{ base_path }}/Conference/SLT/SLT_Poster.pdf)

<div class="pdf-viewer" data-pdf="{{ base_path }}/Conference/SLT/SLT_Poster.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="IEEE SLT 2026 poster"><p>Loading…</p></div>

<div class="photo-strip" tabindex="0" role="region" aria-label="IEEE SLT 2026 photos">
{% for photo in page.slt_photos %}<a href="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</div>

</section>

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/aacl-ijcnlp-2026.png" alt=""> AACL-IJCNLP 2026

*November 6–10, 2026, Hengqin, China*

At the [5th AACL & 15th IJCNLP](https://2026.aaclnet.org/), I gave an oral presentation of our main conference paper [Cleaner Speech, Weaker Generalization: Revisiting Pitt-Derived Benchmarks for Alzheimer's Disease Detection](https://aclanthology.org/2026.aacl-long.62/).

[Slides]({{ base_path }}/Conference/AACL/AACL_Presentation.pdf), [Poster]({{ base_path }}/Conference/AACL/AACL_Poster.pdf)

<div class="pdf-viewer" data-pdf="{{ base_path }}/Conference/AACL/AACL_Poster.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 poster"><p>Loading…</p></div>

<div class="photo-strip" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 photos">
{% for photo in page.aacl_photos %}<a href="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/AACL/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</div>

</section>

## Talks

<section class="event" markdown="1">

### CLSP Student Seminar, Johns Hopkins University

*April 24, 2026, Baltimore, MD*

I gave a talk at the [Center for Language and Speech Processing (CLSP)](https://www.clsp.jhu.edu/) titled [Improving Cross-Domain Robustness of Speech-Based Alzheimer's Disease Detection with Unsupervised Domain Adaptation](https://www.clsp.jhu.edu/events/improving-cross-domain-robustness-of-speech-based-alzheimers-disease-detection-with-unsupervised-domain-adaptation-luqi-sun-april-24-2026/).

[Slides]({{ base_path }}/Conference/Talk/CLSP_Seminar.pdf)

<div class="pdf-viewer pdf-viewer--slides" data-pdf="{{ base_path }}/Conference/Talk/CLSP_Seminar.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="CLSP Student Seminar slides"><p>Loading…</p></div>

</section>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
{% comment %}
Each page is drawn only while it is near the visible part of its box, so long slide decks stay light.
Do not use "//" comments in this script: the production build puts the whole page on one line.
{% endcomment %}
<script>
(function () {
  if (window.pdfjsLib) {
    pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
  }
  document.querySelectorAll(".pdf-viewer").forEach(function (viewer) {
    var url = viewer.dataset.pdf;
    function fail() {
      viewer.innerHTML = '<p>This file could not be displayed here. <a href="' + url + '">Open PDF</a></p>';
    }
    if (!window.pdfjsLib) { fail(); return; }
    pdfjsLib.getDocument({ url: url, disableAutoFetch: true, disableStream: true }).promise.then(function (doc) {
      return doc.getPage(1).then(function (first) {
        var size = first.getViewport({ scale: 1 });
        var observer = new IntersectionObserver(function (entries) {
          entries.forEach(function (entry) {
            var holder = entry.target;
            holder.wanted = entry.isIntersecting;
            if (holder.wanted) { draw(holder); } else { holder.innerHTML = ""; }
          });
        }, { root: viewer, rootMargin: "100% 0px" });
        function draw(holder) {
          if (holder.busy || holder.firstChild) return;
          holder.busy = true;
          doc.getPage(holder.pageNumber).then(function (page) {
            var viewport = page.getViewport({ scale: 1800 / page.getViewport({ scale: 1 }).width });
            var canvas = document.createElement("canvas");
            canvas.width = Math.floor(viewport.width);
            canvas.height = Math.floor(viewport.height);
            return page.render({ canvasContext: canvas.getContext("2d"), viewport: viewport }).promise.then(function () {
              page.cleanup();
              if (holder.wanted) holder.appendChild(canvas);
            });
          }).catch(function (error) { console.error(error); }).then(function () { holder.busy = false; });
        }
        viewer.innerHTML = "";
        for (var n = 1; n <= doc.numPages; n++) {
          var holder = document.createElement("div");
          holder.className = "pdf-viewer__page";
          holder.style.aspectRatio = size.width + " / " + size.height;
          holder.pageNumber = n;
          viewer.appendChild(holder);
          observer.observe(holder);
        }
      });
    }).catch(fail);
  });
})();
</script>

<dialog id="photo-viewer" class="photo-viewer" aria-label="Photo">
  <img src="data:," alt="">
  <p class="photo-viewer__caption"></p>
  <button type="button" class="photo-viewer__prev" aria-label="Previous photo">&#8249;</button>
  <button type="button" class="photo-viewer__next" aria-label="Next photo">&#8250;</button>
  <button type="button" class="photo-viewer__close" aria-label="Close">&#215;</button>
</dialog>
<script>
(function () {
  var dialog = document.getElementById("photo-viewer");
  if (!dialog.showModal) return;
  var image = dialog.querySelector("img"), caption = dialog.querySelector("p"), links = [], index = 0;
  function show(n) {
    index = (n + links.length) % links.length;
    image.src = links[index].href;
    image.alt = links[index].title;
    caption.textContent = links[index].title + " (" + (index + 1) + "/" + links.length + ")";
  }
  document.querySelectorAll(".photo-strip").forEach(function (strip) {
    strip.addEventListener("click", function (event) {
      var link = event.target.closest("a");
      if (!link || event.metaKey || event.ctrlKey || event.shiftKey) return;
      event.preventDefault();
      links = Array.from(strip.querySelectorAll("a"));
      show(links.indexOf(link));
      dialog.showModal();
    });
  });
  dialog.querySelector(".photo-viewer__prev").addEventListener("click", function () { show(index - 1); });
  dialog.querySelector(".photo-viewer__next").addEventListener("click", function () { show(index + 1); });
  dialog.querySelector(".photo-viewer__close").addEventListener("click", function () { dialog.close(); });
  dialog.addEventListener("click", function (event) { if (event.target === dialog) dialog.close(); });
  dialog.addEventListener("keydown", function (event) {
    if (event.key === "ArrowLeft") show(index - 1);
    if (event.key === "ArrowRight") show(index + 1);
  });
})();
</script>
