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

<h2 class="section-heading">Conferences</h2><hr />

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/slt-2026.png" alt=""> IEEE SLT 2026

*December 13–16, 2026, Palermo, Italy*

At the [2026 IEEE Workshop on Spoken Language Technology](https://attend.ieee.org/slt-2026/), I presented a poster on our paper [Emotion Across Speech and Faces: Shared Affective Mechanisms in Multimodal Foundation Models](https://arxiv.org/abs/2608.17102).

<p class="link-buttons">{% include link-button.html name="Poster" url="/Conference/SLT/SLT_Poster.pdf" %}</p>

<div class="pdf-viewer" data-pdf="{{ base_path }}/Conference/SLT/SLT_Poster.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="IEEE SLT 2026 poster"><p>Loading…</p></div>

<div class="photo-strip" tabindex="0" role="region" aria-label="IEEE SLT 2026 photos">
{% for photo in page.slt_photos %}<a href="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" title="{{ photo.alt }}"><img src="{{ base_path }}/Conference/SLT/image/{{ photo.file }}" alt="{{ photo.alt }}"></a>
{% endfor %}</div>

{% include event-paper.html paperurl="https://arxiv.org/abs/2608.17102" %}

</section>

<section class="event" markdown="1">

### <img class="event-logo" src="{{ base_path }}/images/logos/aacl-ijcnlp-2026.png" alt=""> AACL-IJCNLP 2026

*November 6–10, 2026, Hengqin, China*

At the [5th AACL & 15th IJCNLP](https://2026.aaclnet.org/), I gave an oral presentation of our main conference paper [Cleaner Speech, Weaker Generalization: Revisiting Pitt-Derived Benchmarks for Alzheimer's Disease Detection](https://aclanthology.org/2026.aacl-long.62/).

<p class="link-buttons">{% include link-button.html name="Poster" url="/Conference/AACL/AACL_Poster.pdf" %}{% include link-button.html name="Slides" url="/Conference/AACL/AACL_Presentation.pdf" %}</p>

<div class="pdf-viewer" data-pdf="{{ base_path }}/Conference/AACL/AACL_Poster.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="AACL-IJCNLP 2026 poster"><p>Loading…</p></div>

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

<p class="link-buttons">{% include link-button.html name="Slides" url="/Conference/Talk/CLSP_Seminar.pdf" %}</p>

<div class="pdf-viewer pdf-viewer--slides" data-pdf="{{ base_path }}/Conference/Talk/CLSP_Seminar.pdf?v={{ site.time | date: '%s' }}" tabindex="0" role="region" aria-label="CLSP Seminar slides"><p>Loading…</p></div>

{% include event-paper.html paperurl="https://arxiv.org/abs/2609.14139" %}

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
          var width = viewer.renderWidth || 1800;
          if (holder.busy || (holder.firstChild && holder.drawnWidth >= width)) return;
          holder.busy = true;
          doc.getPage(holder.pageNumber).then(function (page) {
            var viewport = page.getViewport({ scale: width / page.getViewport({ scale: 1 }).width });
            var canvas = document.createElement("canvas");
            canvas.width = Math.floor(viewport.width);
            canvas.height = Math.floor(viewport.height);
            return page.render({ canvasContext: canvas.getContext("2d"), viewport: viewport }).promise.then(function () {
              page.cleanup();
              if (!holder.wanted) return;
              holder.replaceChildren(canvas);
              holder.drawnWidth = width;
            });
          }).catch(function (error) { console.error(error); }).then(function () { holder.busy = false; });
        }
        viewer.redraw = function () {
          Array.from(viewer.children).forEach(function (holder) { if (holder.wanted) draw(holder); });
        };
        viewer.style.setProperty("--page-ratio", size.width / size.height);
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

{% include photo-viewer.html %}

<dialog id="pdf-dialog" class="photo-viewer pdf-dialog" aria-label="Enlarged poster or slides">
  <div class="pdf-dialog__box"></div>
  <p class="photo-viewer__caption"></p>
  <button type="button" class="photo-viewer__prev" aria-label="Previous page">&#8249;</button>
  <button type="button" class="photo-viewer__next" aria-label="Next page">&#8250;</button>
</dialog>
{% comment %}
On the page, the poster and slides boxes scroll, and a click opens the event card. Inside an event card, clicking one moves the box itself into the dialog, and back again on closing,
so the pages already loaded and the reading position are kept.
{% endcomment %}
<script>
(function () {
  var dialog = document.getElementById("pdf-dialog");
  if (!dialog.showModal) return;
  var box = dialog.querySelector(".pdf-dialog__box"), caption = dialog.querySelector("p");
  var previous = dialog.querySelector(".photo-viewer__prev"), next = dialog.querySelector(".photo-viewer__next");
  var viewer = null, position = 0, placeholder = document.createElement("div");
  function pageHeight() { return viewer.scrollHeight / viewer.children.length; }
  function current() { return Math.min(viewer.children.length - 1, Math.round(viewer.scrollTop / pageHeight())); }
  function label() {
    if (!dialog.open) return;
    position = viewer.scrollTop / viewer.scrollHeight;
    var many = viewer.children.length > 1;
    previous.hidden = next.hidden = !many;
    caption.textContent = viewer.getAttribute("aria-label") + (many ? " (" + (current() + 1) + "/" + viewer.children.length + ")" : "");
  }
  function move(step) {
    var n = Math.max(0, Math.min(viewer.children.length - 1, current() + step));
    viewer.scrollTop = viewer.children[n].offsetTop - viewer.children[0].offsetTop;
  }
  function open(target) {
    var start = target.scrollTop / target.scrollHeight;
    viewer = target;
    placeholder.style.height = viewer.offsetHeight + "px";
    viewer.replaceWith(placeholder);
    box.appendChild(viewer);
    dialog.showModal();
    viewer.scrollTop = start * viewer.scrollHeight;
    viewer.renderWidth = Math.max(1800, Math.min(3200, Math.round(viewer.children[0].clientWidth * (window.devicePixelRatio || 1))));
    viewer.redraw();
    viewer.addEventListener("scroll", label);
    viewer.focus({ preventScroll: true });
    label();
  }
  document.querySelectorAll(".pdf-viewer").forEach(function (item) {
    item.addEventListener("click", function (event) {
      if (!viewer && item.closest("#event-dialog") && event.target.closest(".pdf-viewer__page")) open(item);
    });
    item.addEventListener("keydown", function (event) {
      if (!viewer && item.closest("#event-dialog") && event.key === "Enter" && item.redraw) { event.preventDefault(); open(item); }
    });
  });
  previous.addEventListener("click", function () { move(-1); });
  next.addEventListener("click", function () { move(1); });
  dialog.addEventListener("click", function (event) {
    var onSlides = viewer && viewer.children.length > 1 && event.target.closest(".pdf-viewer, button");
    if (!onSlides) dialog.close();
  });
  dialog.addEventListener("keydown", function (event) {
    if (event.key !== "ArrowLeft" && event.key !== "ArrowRight") return;
    event.preventDefault();
    move(event.key === "ArrowLeft" ? -1 : 1);
  });
  dialog.addEventListener("close", function () {
    var item = viewer;
    item.removeEventListener("scroll", label);
    viewer = null;
    placeholder.replaceWith(item);
    item.scrollTop = position * item.scrollHeight;
    item.focus({ preventScroll: true });
  });
})();
</script>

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
    var viewer = panel.querySelector(".pdf-viewer"), photos = panel.querySelector(".photo-strip"), paper = panel.querySelector(".event__paper");
    body.replaceChildren();
    var title = document.createElement("h2");
    title.id = "event-dialog-title";
    title.innerHTML = panel.querySelector("h3").innerHTML;
    body.appendChild(title);
    panel.querySelectorAll(":scope > p").forEach(function (p) { body.appendChild(p.cloneNode(true)); });
    dialog.showModal();
    if (viewer) {
      heading(viewer.classList.contains("pdf-viewer--slides") ? "Slides" : "Poster");
      borrow(viewer);
    }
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
