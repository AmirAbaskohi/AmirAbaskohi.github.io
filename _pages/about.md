---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Greetings! I'm Amir, short for Amirhossein Abaskohi (امیرحسین عباسکوهی). Feel free to call me Amir 😄.

I am currently embarking on my journey as a second-year PhD student at the University of British Columbia, under the supervision of [Prof. Giuseppe Carenini](https://www.cs.ubc.ca/~carenini) and [Prof. Peter West](https://peterwestai.notion.site/). I am part of the [UBC Natural Language Processing Group](https://nlp.cs.ubc.ca).

My current research sits at the intersection of two lines of work. The first is the efficiency and accuracy of deep research agents, especially for enterprise systems: how we build, evaluate, and improve agents that can carry out long-horizon, evidence-grounded investigations reliably. This includes better benchmarking of deep research agents ([DRBench](https://arxiv.org/abs/2510.00172)) and efficient retrieval-augmented generation systems ([MCompassRAG](https://arxiv.org/abs/2606.18508) and [SproutRAG](https://arxiv.org/abs/2606.18381)). Within this line, I am currently exploring how such agents prematurely commit to conclusions before enough evidence is available, and how to predict and repair these premature commitments; this is the focus of my recent work [DeepRewind](https://aclanthology.org/2026.realm-1.73/), which treats the agent's evolving epistemic state as a typed graph of sources, evidence, claims, hypotheses, and commitments, and uses a world model and consistency monitor to block risky conclusions and roll them back when later evidence invalidates them. The second line of work is homogeneity in language models, i.e., how a lack of diversity in model outputs limits performance in creative, open-ended agent settings such as deep research, where the exploration plan itself needs to be diverse to be effective; this is what I explore in [UnpredictaBench](https://unpredictabenchmark.github.io/), which characterizes the unpredictability and randomness of different agents.

Beyond these two lines, I am also broadly interested in inference-time scaling and adaptation of world models, computer-use agents, and multi-agent debate systems — directions I see as closely tied to making agentic systems both more efficient and more reliably diverse in how they reason and plan. I also remain interested in natural language inference and reasoning, long multimodal document reasoning, controlled generation, and information retrieval — threads from my earlier work that continue to inform how I approach agentic design today.

I earned my Master of Science in Computer Science from UBC with distinction (A+), supervised by [Prof. Giuseppe Carenini](https://www.cs.ubc.ca/~carenini) and [Prof. Issam H. Laradji](https://issamlaradji.github.io/). My research centered on reasoning over long, multimodal documents, spanning both how such documents are represented and how they are queried. My thesis, [*Multimodal Understanding of Long Documents: From Topic Modeling to Question Answering*](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0449900), develops this in two directions: **CEMTM**, a topic modeling technique for long documents that combines contextual embeddings with cross-modal alignment, and **FM²DS**, a synthetic-data-generation pipeline for multimodal, multi-hop question answering in low-resource settings.

Prior to that, I earned my BSc in Computer Engineering from the University of Tehran. During my undergraduate studies, I had the privilege of collaborating with [Prof. Azadeh Shakeri](https://ece.ut.ac.ir/en/~shakery), [Prof. Yadollah Yaghoobzadeh](https://yyaghoobzadeh.github.io/), and [Prof. Behnam Bahrak](https://ece.ut.ac.ir/en/~bahrak/network), enriching my academic experience.

Throughout this journey, I have completed internships at **Microsoft Research**, and **ServiceNow Research**, and collaborated with researchers at **Google**, **Meta AI**, **Huawei Research**, and **Salesforce AI**. These experiences have enriched my research perspective and broadened my understanding of cutting-edge developments in natural language processing.
 
Beyond academia, I am enthusiastic about knowledge dissemination and community engagement. I share insights and discoveries through [Medium](https://medium.com/@amirhossein.abaskohi) and [YouTube](https://www.youtube.com/@amirhossein_abaskohi), fostering dialogue and knowledge exchange. I have also honed my software engineering skills through practical work, contributing to back-end development at [System Group](https://en.systemgroup.net/) in Summer 2022 and [MateMachine](https://matemachine.com/) for a year starting November 2022.
 
When I'm not working or studying, I love getting lost in the world of novels and comics 📚. They spark my imagination and give me a fun break from my busy life 🌟. I don't spend a lot of time outdoors, but I really enjoy it when I do. Living in Vancouver, with its amazing natural beauty, gives me plenty of chances to explore. Whether it's a quiet hike in the forest, a walk along the beach, or watching a colorful sunset, being in nature always makes me feel calm and refreshed. Even though life can be hectic, these little moments in nature remind me to slow down and appreciate the world around me. 🌿✨

I am happy to answer any questions and chat about research/collboration! Reach me at <a href="mailto:aabaskoh@cs.ubc.ca">aabaskoh@cs.ubc.ca</a>.

## News
- 2026.12: Our paper [*ReMAS: Cross-Scenario Reusable Workflow Design for Multi-Agent Systems*](https://arxiv.org/pdf/2612.03298) has been accepted to [AAAI 2027](https://aaai.org/conference/aaai/aaai-27/).
- 2026.11: We have 2 papers accepted to [EACL 2027](https://2027.eacl.org/): 🧠 [**HEDGE**](https://arxiv.org/abs/2610.38902) on efficient memory for multi-agent debate, and 🔍 [**Dual-Confidence Contrastive Decoding for Retrieval-Augmented Generation**](https://arxiv.org/abs/2607.00570) on resolving conflicting evidence in RAG.
- 2026.09: Our paper [*SEDIMA: Cross-Run Hierarchical Insight Memory for Evolutionary Search Agents*](https://aclanthology.org/2026.realm-1.62/) is recognized as a **Spotlight Paper** at [REALM Workshop at EMNLP 2026](https://realm-workshop.github.io/).
- 2026.09: We have 2 papers accepted to [REALM Workshop at EMNLP 2026](https://realm-workshop.github.io/): [**DeepRewind**](https://aclanthology.org/2026.realm-1.73/) on predicting and repairing premature commitments in deep research agents, and [**SEDIMA**](https://aclanthology.org/2026.realm-1.62/) on cross-run hierarchical insight memory for evolutionary search agents.
- 2026.08: We have 4 papers accepted to [EMNLP 2026](https://2026.emnlp.org/): 🏥 [**CLARUS**](https://aclanthology.org/2026.emnlp-main.2067/) on medical discharge summarization, 🔍 [**MCompassRAG**](https://aclanthology.org/2026.findings-emnlp.2169/) and [**SproutRAG**](https://aclanthology.org/2026.findings-emnlp.2175/) on efficient rag, and 🖥️ [**ReVision**](https://aclanthology.org/2026.findings-emnlp.2180/) on efficient CUA agents.
- 2026-06: I have started my internship at Microsoft Research Redmond (3 months).
- 2026.04: Our paper [*Improving Topic Modeling by Distilling Soft Labels from Language Models*](https://arxiv.org/abs/2602.17907) was accepted to [ICML 2026](https://icml.cc/Conferences/2026).
- 2026.04: I will be attending ICLR 2026 in Rio and would be delighted to meet and connect with you there!
- 2026.01: I have started my internship at Microsoft Research Asia - Vancouver (3 months).
- 2026.01: Our paper [*DRBench: A Realistic Benchmark for Enterprise Deep Research*](https://arxiv.org/abs/2510.00172) was accepted to [ICLR 2026](https://iclr.cc/Conferences/2026).
- 2026.01: Our paper [*StarFlow: Generating Structured Workflow Outputs From Sketch Images*](https://arxiv.org/abs/2503.21889) was accepted to [EACL 2026](https://2026.eacl.org/).
- 2025.11: I will be attending EMNLP 2025 in Suzhou and would be delighted to meet and connect with you there!
- 2025.09: I have started my internship at ServiceNow Research (4 months).
- 2025.08: I graduated with a Master’s degree in Computer Science from UBC 🥳🥳. I will start my PhD at UBC starting September 2025.
- 2025.08: Three papers accepted to [EMNLP 2025](https://2025.emnlp.org/): [**CEMTM**](https://arxiv.org/abs/2509.11465) and [**ChartGaze**](https://www.arxiv.org/abs/2509.13282) (main proceedings), and [**FM²DS**](https://arxiv.org/abs/2412.07030) (Findings).
- 2025.08: Our paper [*AgentAda: Skill-Adaptive Data Analytics for Tailored Insight Discovery*](https://arxiv.org/abs/2504.07421) received the **Outstanding Paper Award** at [REALM@ACL 2025](https://realm-workshop.github.io/). 
- 2025.07: I will be attending ICML 2025 in Vancouver and would be delighted to meet and connect with you there!
- 2025.05: [*AgentAda: Skill-Adaptive Data Analytics for Tailored Insight Discovery*](https://arxiv.org/abs/2504.07421) accepted to [REALM@ACL 2025](https://realm-workshop.github.io/) with an **oral presentation**.
- 2025.04: I will be attending ICLR 2025 in Singapore and would be delighted to meet and connect with you there!
- 2025.01: I have started my internship at ServiceNow Research (8 months).
- 2025.01: 2/2 of my papers: [*BigDocs*](https://openreview.net/forum?id=b1ivBPLb1n) and [*InsightBench*](https://arxiv.org/abs/2407.06423) were accepted for [ICLR 2025](https://iclr.cc/Conferences/2025).
- 2024.11: I will be attending NeurIPS 2024 in Vancouver and would be delighted to meet and connect with you there!
- 2024.10: I’m excited to serve as a publicity chair for the [Future of NLP Workshop](https://nlp.cs.ubc.ca/future-of-nlp-workshop), where I’ll also present my recent research. I look forward to sharing it with you!
- 2024.10: Our paper entitled "[BigDocs: An Open and Permissively-Licensed Dataset for Training Multimodal Models on Document and Code Tasks](https://openreview.net/forum?id=b1ivBPLb1n)" has been accepted by [RBFM@NeurIPS2024](https://asu-apg.github.io/rbfm/).
- 2024.05: I have started my internship at ServiceNow Research (8 months).
- 2024.03: Our paper entitled "[BCAmirs at SemEval-2024 Task 4: Beyond Words: A Multimodal and Multilingual Exploration of Persuasion in Memes](https://arxiv.org/abs/2404.03022)" has been accepted by [SemEval@NAACL2024](https://semeval.github.io/SemEval2024/).
- 2024.03: Our paper entitled "[uTeBC-NLP at SemEval-2024 Task 9: Can LLMs be Lateral Thinkers?](https://arxiv.org/abs/2404.02474)" has been accepted by [SemEval@NAACL2024](https://semeval.github.io/SemEval2024/).
- 2024.02: Our paper titled [*Benchmarking Large Language Models for Persian: A Preliminary Study Focusing on ChatGPT*](https://arxiv.org/abs/2404.02403) has been accepted for presentation at [LREC-CoLing 2024](https://lrec-coling-2024.org/).
- 2023.09: I started my Master's degree at UBC's CS Department 🥳🥳.
- 2023.05: Our paper with the title [*LM-CPPF: Paraphrasing-Guided Data Augmentation for Contrastive Prompt-Based Few-Shot Fine-Tuning*](https://aclanthology.org/2023.acl-short.59.pdf) has been accepted for [ACL 2023](https://2023.aclweb.org/).

## Misc
- My path into natural language processing began with a broader fascination: the origins of human language and how tongues have formed, spread, and transformed across history. That curiosity still shapes how I approach NLP, which sits at the intersection of linguistics, computer science, and AI. Two books capture this interest especially well for me, Guy Deutscher's *The Unfolding of Language*, on how grammatical structure emerges and evolves over time, and Nicholas Ostler's *Empires of the Word*, a sweeping history of how languages have risen and spread across civilizations.

- In my free time, I enjoy cooking. I am far from an expert, but I love experimenting in the kitchen and playing with flavors until something turns out just right.

- Whenever I get the chance to step outside, I take it. Vancouver's landscapes make that easy, and a bit of time in the forest or by the water is usually all I need to reset and slow down. 🌿

- I am a devoted horror fan, most of all in fiction. I have made my way through nearly all of Stephen King's books, and I am always happy to talk shop about them 📚. I am also deep into the Marvel universe, following it across both the films and the comics.

- I am a big fan of gaming, especially story-driven titles that pull you into a rich narrative. Survival horror is my particular soft spot, where the tension and puzzles keep me hooked. If you are a gamer too, feel free to check out my [Steam](https://steamcommunity.com/profiles/76561199162754559) and [PSN](https://psnprofiles.com/therealrondond79) profiles!
