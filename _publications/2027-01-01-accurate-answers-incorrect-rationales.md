---
title: 'Accurate Answers, Incorrect Rationales: Checking Chains of Thought in LLM-Based Dementia Detection'
collection: publications
category: conferences
publication_order: 1
permalink: /publication/2027-01-01-accurate-answers-incorrect-rationales
date: 2027-01-01
venue: 'Submitted to ARR January 2027 (Preferred Venue: ACL 2027) [Under Review]'
submitted: true # shown without the "Published in" prefix
venue_url: 'https://aclrollingreview.org/' # linked in the enlarged card
venue_link_text: 'ARR January 2027' # only this part of the venue is linked
figure: publications/rationales.png # main figure shown on the Publications page
abstract: 'Large language models are often trained to write a chain of thought (CoT) when they detect dementia from speech transcripts, so that a clinician can see the reasons behind the predicted diagnosis. Yet these rationales are usually judged by plausibility, not by whether each statement is factually correct. We design a checkable CoT format, in which each evidence statement gives the level of a feature and is compared with the level measured from the transcript, and use it to examine fine-tuned models of three families, Gemma-4, Qwen3.5 and Llama-3.1, on two corpora, Pitt and PROCESS-2. We find that an accurate answer does not make the rationale beside it correct: on Pitt, the answers reach an AUC of 0.885 ∼ 0.903 when read apart from the rationale, yet only about half of the statements in the rationales name the measured level. Two reasons emerge: the model encodes more of the evidence than its rationale reports, and an answer read after the rationale copies its conclusion, not its evidence. On Pitt, such an answer also has a lower AUC; training without the conclusion nearly closes this gap, whereas correct levels do not. To further test these two explanations, we propose estimate-then-write, which changes only how the model is trained: the answer is given on its own, and the rationale is written in two steps, first the level of each feature, then the sentences. As predicted, the estimated levels are more accurate than those stated in the original rationales, by 14 to 20 points in every setting. The answer and the rationale of a dementia detection model should therefore be evaluated and improved separately.' # shown in the enlarged card
---

Authors: <b>Luqi Sun</b>, Shreeram Suresh Chandra, Xiutian Zhao, Siqing Qin, Zihan Zhang, Hao Zhang, Berrak Sisman
