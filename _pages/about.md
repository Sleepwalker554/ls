---
permalink: /
title: "About Me"
hide_title: true
author_profile: true
# boxes of the timeline below the text, in order of time; "side" is education (above the line) or research (below it); <br> starts a new line on computers, so that the boxes can be narrow
timeline:
  - side: education
    dates: "Sep 2021 – Jun 2025"
    title: "Dalian University of Technology"
    text: "Bachelor of Engineering, <br>Digital Media Technology"
    place: "Dalian, Liaoning, China"
    logo: "dut-seal.png"
    url: "https://en.dlut.edu.cn/"
  - side: research
    shift: true # a little to the right of the box above
    dates: "Feb 2024 – May 2025"
    title: "Research Assistant, <br>Dalian University of Technology"
    text: "Advisor: Prof. Qiufen Xia"
    points: ["Optimize serverless cold-start latency", "First-author paper and a granted patent"]
    logo: "dut-seal.png"
    url: "https://faculty.dlut.edu.cn/qfx/zh_CN/index.htm"
  - side: education
    dates: "Aug 2025 – May 2027 (Expected)"
    title: "Johns Hopkins University"
    text: "Master of Science in Engineering, <br>Electrical and Computer Engineering"
    place: "Baltimore, MD, USA"
    logo: "jhu-shield.png"
    url: "https://engineering.jhu.edu/ece/"
  - side: research
    shift: true
    dates: "Aug 2025 – Present"
    title: "Research Assistant, <br>Johns Hopkins University"
    text: "Center for Language and Speech Processing (CLSP)"
    advisor: "Advisor: Prof. Berrak Sisman"
    points: ["Speech and Language Processing", "AI for Health"]
    logo: "clsp-mark.png"
    url: "https://sites.google.com/view/jhusmile/homepage/members?authuser=0"
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

I am a Master student in Electrical and Computer Engineering at Johns Hopkins University. I work as a Research Assistant at the [SMILE Lab](https://sites.google.com/view/jhusmile/homepage/members?authuser=0), affiliated with the [Center for Language and Speech Processing (CLSP)](https://www.clsp.jhu.edu/), under the supervision of Prof. [Berrak Sisman](https://engineering.jhu.edu/faculty/berrak-sisman/).

My research focuses on speech and language processing and AI for health, including representations and post-training in large language and audio-language models, as well as acoustic and linguistic cues for assessing Alzheimer’s disease and depression. My recent work has led to papers published in the AACL-IJCNLP 2026 Main Conference, Interspeech 2026, and IEEE SLT 2026, with further work submitted to ICASSP 2027 and NAACL 2027.

I received my bachelor's degree from Dalian University of Technology, where I worked with Prof. [Qiufen Xia](https://faculty.dlut.edu.cn/qfx/zh_CN/index.htm) on cold-start latency in serverless computing, resulting in a first-author paper and a granted patent.

{% include timeline.html %}
