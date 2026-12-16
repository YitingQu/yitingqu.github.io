---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
I am an incoming assistant professor in the [School of Artificial Intelligence](https://sai.cuhk.edu.cn/en) at [The Chinese University of Hong Kong, Shenzhen (CUHK-Shenzhen)](https://www.cuhk.edu.cn/en). Previously, I was a postdoctoral researcher at [CISPA Helmholtz Center for Information Security](https://cispa.de/en). I earned my Ph.D. at CISPA in 2025, co-supervised by [Prof. Michael Backes](https://www.michaelbackes.org/en) and [Prof. Yang Zhang](https://yangzhangalmo.github.io/). I obtained my master’s degree from Shanghai Jiao Tong University in 2021 and my bachelor’s degree from Shandong University in 2018.

<div class="notice--warning" style="font-size: 0.9em !important;">
  <p><strong>I'm recruiting!</strong> I am looking for self-motivated <strong>research assistants (RAs), master's students, and Ph.D. students</strong> to work on AI security and privacy. To apply, please email <a href="mailto:yiting.qu.dr@gmail.com">yiting.qu.dr@gmail.com</a> and <strong>attach your CV</strong>.</p>
</div>

My research focuses on **AI security and privacy**, with particular interests in  **generative AI safety** and **agentic AI security**. My work has been published at leading security conferences, including IEEE S&P, ACM CCS, and USENIX Security. It has been cited in government policy documents from [U.S. NIST](https://nvlpubs.nist.gov/nistpubs/AI/NIST.AI.600-1.pdf#page=61), [Germany's BSI](https://arxiv.org/pdf/2406.04734v2#page=63), and [UK DSIT](https://arxiv.org/pdf/2412.05282v2#page=102). UnsafeBench has also been adopted by [Promptfoo](https://www.promptfoo.dev/docs/red-team/plugins/unsafebench/), (a red-teaming platform under [OpenAI](https://www.promptfoo.dev/about/)). I serve on the program committees of USENIX Security, IEEE EuroS&P, and PETS.

My previous work spans three directions on generative AI models and agentic systems:

- **Understanding Safety Risks:** [unsafe image generation](https://arxiv.org/abs/2305.13873) and [AI-generated hateful visual content](https://arxiv.org/abs/2507.22617).
- **Investigating Security Threats:** [prompt stealing](https://www.usenix.org/conference/usenixsecurity24/presentation/shen-xinyue) and [reasoning extraction attacks](https://arxiv.org/abs/2608.20055).
- **Mitigating Harm from Synthetic Media** via [image safety benchmarks](https://unsafebench.github.io/) and [meme tracing](https://arxiv.org/abs/2610.19267).


## Selected Research

<div class="selected-publications">
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://arxiv.org/abs/2507.22617">Hate in Plain Sight: On the Risks of Moderating AI-Generated Hateful Illusions</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors"><strong>Yiting Qu</strong>, Ziqing Yang, Yihan Ma, Michael Backes, Savvas Zannettou, Yang Zhang</span><span class="selected-publication__venue">ICCV 2025</span></p>
  </article>
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://arxiv.org/abs/2405.03486">UnsafeBench: Benchmarking Image Safety Classifiers on Real-World and AI-Generated Images</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors"><strong>Yiting Qu</strong>, Xinyue Shen, Yixin Wu, Michael Backes, Savvas Zannettou, Yang Zhang</span><span class="selected-publication__venue">ACM CCS 2025</span></p>
    <p class="selected-publication__note">{% include evidence-icon.html %}<span>Integrated into <a class="impact-entity" href="https://www.promptfoo.dev/docs/red-team/plugins/unsafebench/">Promptfoo</a> (<a class="impact-entity" href="https://www.promptfoo.dev/about/">under OpenAI</a>) as a multimodal red-teaming plugin.</span></p>
  </article>
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://www.usenix.org/system/files/usenixsecurity25-qu-yiting.pdf">Bridging the Gap in Vision Language Models in Identifying Unsafe Concepts Across Modalities</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors"><strong>Yiting Qu</strong>, Michael Backes, Yang Zhang</span><span class="selected-publication__venue">USENIX Security 2025</span></p>
  </article>
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://www.usenix.org/conference/usenixsecurity24/presentation/shen-xinyue">Prompt Stealing Attacks Against Text-to-Image Generation Models</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors">Xinyue Shen, <strong>Yiting Qu</strong>, Michael Backes, Yang Zhang</span><span class="selected-publication__venue">USENIX Security 2024</span></p>
    <p class="selected-publication__note">{% include evidence-icon.html %}<span>Cited in <a class="impact-entity" href="https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2023.pdf#page=87">US NIST</a>’s adversarial machine learning taxonomy.</span></p>
  </article>
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://arxiv.org/abs/2305.13873">Unsafe Diffusion: On the Generation of Unsafe Images and Hateful Memes From Text-To-Image Models</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors"><strong>Yiting Qu</strong>, Xinyue Shen, Xinlei He, Michael Backes, Savvas Zannettou, Yang Zhang</span><span class="selected-publication__venue">ACM CCS 2023</span></p>
    <p class="selected-publication__note">{% include evidence-icon.html %}<span>Cited in AI safety reports from <a class="impact-entity" href="https://nvlpubs.nist.gov/nistpubs/AI/NIST.AI.600-1.pdf#page=61">US NIST</a>, <a class="impact-entity" href="https://arxiv.org/pdf/2406.04734v2#page=63">Germany BSI</a>, and <a class="impact-entity" href="https://arxiv.org/pdf/2412.05282v2#page=102">UK DSIT</a>.</span></p>
  </article>
  <article class="selected-publication">
    <h3 class="selected-publication__title"><a href="https://arxiv.org/abs/2212.06573">On the Evolution of (Hateful) Memes by Means of Multimodal Contrastive Learning</a></h3>
    <p class="selected-publication__meta"><span class="selected-publication__authors"><strong>Yiting Qu</strong>, Xinlei He, Shannon Pierson, Michael Backes, Yang Zhang, Savvas Zannettou</span><span class="selected-publication__venue">IEEE S&amp;P 2023</span></p>
  </article>
</div>

[View all publications](/publications/)

## What's New

- [2026.11] I have been invited to serve as a PC member for EuroS&P 2027.
- [2026.08] Our paper [MemeTrace: A Multimodal LLM-Based Agent for Safety-Aware Meme Provenance Analysis](https://arxiv.org/abs/2610.19267) was accepted to Findings of EMNLP 2026.
- [2026.08] Our reasoning trace extraction work is now available: [EchoCoT: Extracting Hidden Chain-of-Thought from Large Reasoning Models](https://arxiv.org/pdf/2608.20055)
- [2026.06] I have been invited to serve as a PC member for USENIX 2027.
- [2026.04] I have been invited to serve as a PC member for PETS 2027.

[View all news](/news/)
