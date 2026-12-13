---
permalink: /
title: ""
excerpt: "Haoxiang Yin, incoming PhD student at HKUST (Spring 2027), researching electrolyte design, molecular simulation, and AI for materials discovery."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I studied applied chemistry at Sichuan University and stayed on for a master’s in chemistry. My graduate research focused on electrolytes for rechargeable batteries. In spring 2027, I’ll begin my PhD at the Hong Kong University of Science and Technology (HKUST), returning to Prof. Lixue Cheng’s AI4PhysSci Lab, where I worked as a research assistant.

My research focuses on electrolyte design and electrode–electrolyte interfaces, combining molecular simulations, high-throughput screening, and machine learning. I am also interested in physics-informed AI for materials discovery.


# 🔥 News
- *2026.11.30*: &nbsp;🎉 Our [work on solid polymer electrolytes for 4.6 V lithium metal batteries](https://doi.org/10.1002/adfm.79930) was published in *Advanced Functional Materials*.
- *2026.11*: &nbsp;🎉 Our [FLEX preprint](https://arxiv.org/abs/2611.40689) is now on arXiv, with a public molecule library, [code](https://github.com/AI4QC/FLEX), and an [interactive website](https://flex.qcatlab.com/).
- *2026.11*: &nbsp;🏆 Presented a poster at **RSC FIRST 2026: AI in Chemistry** in Xiamen (19–21 November) and received a **Poster Prize**.
- *2026.11*: &nbsp;🎉 I will begin my PhD at **HKUST in Spring 2027** under the supervision of **Prof. Lixue Cheng**!
- *2026.08.20*: &nbsp;🎉 Our [work on supramolecular electrolyte additives](https://doi.org/10.1039/D6CC04662B) was published in *Chemical Communications*.
- *2026.05.26*: &nbsp;🎓 Successfully completed my M.S. thesis defense at Sichuan University.


# 📝 Publications 

## Journal Articles

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AFM</div><a href="images/AFM.jpg" style="display: block; padding-top: 2em"><img src="images/AFM.jpg" alt="Scheme 1. Hollow SnO₂@TiO₂ nanofibers in a PEO electrolyte and their effects on ion transport and electrode interfaces" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[A Trinity Nanoarchitecture for High-Safety 4.6 V-Class PEO-Based Solid-State Lithium Metal Batteries](https://doi.org/10.1002/adfm.79930)

Ying-Ying Zhang<sup>†</sup>, Canpei Wang<sup>†</sup>, **Hao-Xiang Yin**, Ding Hu, Guo-Rui Zhu<sup>&#42;</sup>, Xiu-Li Wang, Jun Lu<sup>&#42;</sup>, Yu-Zhong Wang, Gang Wu<sup>&#42;</sup>

<small>† Equal contribution; * Corresponding authors.</small>

*Advanced Functional Materials* (2026), e79930 · Published online 30 November 2026

- Hollow SnO₂@TiO₂ nanofibers improved Li⁺ transport and stabilized electrode interfaces in poly(ethylene oxide) (PEO) electrolytes, enabling lithium metal cells to cycle at up to 4.6 V.
- Performed all theoretical calculations and molecular dynamics (MD) simulations and worked with experimental collaborators to interpret the results.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CC</div><img src='images/CC.png' alt="Thiophanate-methyl regulates lithium solvation through hydrogen bonding and promotes an anion-derived SEI" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A bifunctional supramolecular modulator regulating solvation and interfacial chemistry for stable lithium metal batteries](https://doi.org/10.1039/D6CC04662B)

Zhi Wang, **Hao-Xiang Yin**, Guo-Rui Zhu, Gang Wu

*Chemical Communications* (2026), published online 20 August 2026

- Identified thiophanate-methyl (TM) as a bifunctional additive that regulates Li⁺ solvation through hydrogen bonding with anions and promotes an anion-derived solid electrolyte interphase (SEI).
- Performed all theoretical calculations and MD simulations and contributed to the analysis and mechanistic discussions, linking molecular interactions to improved lithium metal battery stability.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">JEC</div><img src='images/JEC.png' alt="Journal of Energy Chemistry paper" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Weakly solvated functional additive-mediated rapid intra-phase and cross-interface Na⁺ transport kinetics to enable fast-charging and long-life sodium metal batteries](https://doi.org/10.1016/j.jechem.2026.02.042)

**Hao-Xiang Yin**, Guo-Rui Zhu, Ying-Ying Zhang, Zhi Wang, Xiu-Li Wang, Gang Wu

*Journal of Energy Chemistry* 117 (2026) 622–634

- Proposed a weakly solvated functional additive (DMTFOS) strategy that synchronizes bulk-electrolyte transport, SEI migration, and interfacial desolvation in sodium metal batteries.
- Revealed that DMTFOS weakens Na⁺ solvation and promotes a robust NaF/Na₂O-rich SEI, reducing key kinetic barriers and enabling Na₃V₂(PO₄)₃ full cells paired with Na metal to retain ~100% capacity after 1000 cycles at 1 C and 81.5% capacity after 2000 cycles at 8 C.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Small</div><img src='images/small.png' alt="Small paper" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Multipaths Li⁺ Migration and In Situ Interfacial Alloying of Composite Solid‑State Electrolyte Enables High‑Performance All‑Solid‑State Lithium Metal Batteries](https://onlinelibrary.wiley.com/doi/full/10.1002/smll.202509107)

Ying‑Ying Zhang, Xin‑Rui Xiao, **Hao‑Xiang Yin**, Qing‑Song Liu, Xiu‑Li Wang, Guo‑Rui Zhu, Gang Wu, Yu‑Zhong Wang

*Small* 22 (2026), e09107

- Introduced porous BiF₃ fillers into PEO-based solid electrolytes to facilitate Li⁺ transport and form a protective interphase containing LiF and lithium–bismuth alloys.
- Performed all theoretical calculations and MD simulations to investigate ion binding and Li⁺ diffusion, and contributed to the analysis and mechanistic discussions.
</div>
</div>


## Conference Papers

[ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research](https://arxiv.org/abs/2606.07591)

Wanghan Xu, Shuo Li, Tianlin Ye, Qinglong Cao, Yixin Chen, Hengjian Gao, Yiheng Wang, Qi Li, Kun Li, Sheng Xu, Shengdu Chai, Fangchen Yu, Xiangyu Zhao, Zhangrui Zhao, Weijie Ma, Zijie Guo, Koutian Wu, Haoyu Zhou, **Haoxiang Yin**, Lixue Cheng, Chaofan Hu, Haoxuan Li, Lu Mi, et al.

Accepted at the **AAAI Conference on Artificial Intelligence (AAAI 2027)** · [arXiv:2606.07591](https://arxiv.org/abs/2606.07591)

- ResearchClawBench evaluates autonomous research agents on 40 tasks across 10 scientific domains. Each task asks agents to reproduce findings from a paper they cannot see.
- Helped align the chemistry tasks and evaluation criteria with research practice.


## Preprints

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">FLEX · arXiv</div><a href="images/FLEX.png"><img src='images/FLEX.png' alt="Closed-loop workflow from FLEX Figure 1: molecular-space expansion, LLM screening, blinded expert review, experiments, and feedback" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Closed-loop discovery of fluorinated electrolyte additives for high-voltage lithium-metal batteries with expert-guided large language models](https://arxiv.org/abs/2611.40689)

**Haoxiang Yin**<sup>†</sup>, Liwen Zhang<sup>†</sup>, Gang Wu<sup>&#42;</sup>, Lixue Cheng<sup>&#42;</sup>

<small>† Equal contribution; * Corresponding authors.</small>

*arXiv:2611.40689* (2026)

[arXiv](https://arxiv.org/abs/2611.40689) · [Website](https://flex.qcatlab.com/) · [Code](https://github.com/AI4QC/FLEX)

- Combines five LLMs, expert review blinded to model identity, and experimental feedback through prompt updates without retraining.
- Identifies two fluorinated cyclic anhydrides as the top-performing additives among those tested, improving lithium reversibility and high-voltage cycling, with further evaluation in pouch cells.
</div>
</div>

# 🔬 Research Experience

### FLEX: Closed-Loop Discovery of Fluorinated Electrolytes

*Co-first Author · 2025–present · arXiv preprint (2026)*

[arXiv](https://arxiv.org/abs/2611.40689) · [Website](https://flex.qcatlab.com/) · [Code](https://github.com/AI4QC/FLEX)

- Co-developed and implemented a closed-loop discovery workflow built on a 24,327-molecule library expanded from 822 literature-derived structures, linking LLM screening, blinded expert review, and experiments.
- Integrated experimental feedback into screening prompts without retraining. The study identified two fluorinated cyclic anhydrides with the best overall performance among the tested additives in high-voltage lithium-metal cells, followed by pouch-cell evaluation.
- Co-analyzed experimental and computational results: across the tested additives, Coulombic-efficiency gains tracked Li⁺-coordinated reduction potentials more closely than LUMO energies, suggesting two molecular design routes.

### Ion Transport in High-Voltage Solid Polymer Electrolytes

*Theory and Simulation Lead · [Advanced Functional Materials](https://doi.org/10.1002/adfm.79930), 2026*

- Used density functional theory (DFT) to study charge redistribution at the SnO₂/TiO₂ interface and how strongly the nanofibers bind TFSI⁻ anions.
- MD simulations showed that Li⁺ accumulated near the nanofibers. The calculated Li⁺ diffusion coefficient was about twice that in the unfilled PEO electrolyte.
- Worked with experimental collaborators to relate these findings to surface potential measurements and spectroscopic evidence of weaker Li⁺–TFSI⁻ pairing.

### Supramolecular Regulation of Lithium Battery Electrolytes

*Theory and Simulation Lead · [Chemical Communications](https://doi.org/10.1039/D6CC04662B), 2026*

- Performed all theoretical calculations and MD simulations to investigate thiophanate-methyl (TM) as a bifunctional additive in ether-based electrolytes.
- Analyzed molecular binding, frontier orbitals, and Li⁺ coordination to connect TM–anion hydrogen bonding with changes in solvation and interfacial reduction tendencies.
- Contributed to data analysis and mechanistic discussions, integrating computational and experimental evidence to explain the formation of a protective SEI enriched in LiF, Li₂S, and Li₃N.

### Weakly Solvated Functional Additives for Sodium Batteries

*Master’s Research Project, Lead Researcher · 2023–2026 · [Journal of Energy Chemistry](https://doi.org/10.1016/j.jechem.2026.02.042), first author*

- Proposed DMTFOS as a weakly solvated functional additive to improve Na⁺ transport in the bulk electrolyte, through the SEI, and across the electrode–electrolyte interface.
- Combined DFT and MD with spectroscopy, electrochemical kinetics, and distribution of relaxation times (DRT) analysis to relate Na⁺ solvation, NaF/Na₂O-rich SEI chemistry, and interfacial stability.
- Demonstrated long-life Na₃V₂(PO₄)₃ full cells paired with Na metal, retaining ~100% capacity after 1000 cycles at 1 C and 81.5% after 2000 cycles at 8 C.

### Ion Transport and Interfacial Stability in Composite Solid Electrolytes

*Theory and Simulation Lead · [Small](https://doi.org/10.1002/smll.202509107), 2026*

- Performed all theoretical calculations and MD simulations for BiF₃-filled PEO composite solid electrolytes for all-solid-state lithium metal batteries.
- Used DFT to examine Li⁺ and TFSI⁻ binding and MD to quantify Li⁺ diffusion, supporting the role of BiF₃ in promoting salt dissociation and ion transport.
- Contributed to data analysis and mechanistic discussions, connecting enhanced bulk transport with experimental evidence for a protective interphase containing LiF and lithium–bismuth alloys.


# 🎖 Honors and Awards
- **AFCONA Social Scholarship, First Prize**, 2025–2026.
- **Academic Scholarship, Second Prize**, for three consecutive undergraduate years.
- **Outstanding Student Leader**, Sichuan University.
- **Outstanding Graduate Student** and **Excellent Master’s Graduate**, Sichuan University.

### Service and Leadership
- Served as Class President at Sichuan University.
- Managed the laboratory’s micro-FTIR instrument and led the theoretical calculations group.


<span class='anchor' id='-educations'></span>

# 📖 Education

<ul class="education-list">
  <li>
    <span class="education-date">Starting Spring 2027</span>
    <div><strong>PhD (incoming)</strong><br>Hong Kong University of Science and Technology<br>Supervisor: Prof. Lixue Cheng</div>
  </li>
  <li>
    <span class="education-date">Sep 2023 – Jun 2026</span>
    <div><strong>M.S. in Chemistry</strong><br>Sichuan University<br>State Key Laboratory of Advanced Polymer Materials</div>
  </li>
  <li>
    <span class="education-date">Sep 2019 – Jun 2023</span>
    <div><strong>B.S. in Applied Chemistry</strong><br>Sichuan University</div>
  </li>
</ul>


# 💬 Talks
- *2026.11*, Poster presentation at **RSC FIRST 2026: AI in Chemistry**, Xiamen, China (19–21 November) — **Poster Prize**. [Award photo](images/POSTER_RSC_PRIZE.jpg)
- *2025.11*, Oral presentation at **NCEC 2025 (National Chemical Engineering Conference)**, Shanghai, China – *Weakly Solvated Functional Additive Design for Sodium Battery Electrolytes*. [Photo](images/NCEC2025.png)


# 💻 Technical Expertise

**Languages**
- Mandarin Chinese; English (IELTS 7.0; Listening: 7.5, Reading: 6.5, Speaking: 6.5, Writing: 6.5).

**Experimental Chemistry**
- Spectroscopy, materials characterization, cell assembly, electrochemical testing, and data analysis.

**Computational Chemistry**
- First-principles calculations with Gaussian and VASP.
- Molecular dynamics simulations with GROMACS, Materials Studio, and LAMMPS.

**Computing & AI**
- Python, Pandas, NumPy, Matplotlib, and LaTeX for scientific computing, visualization, and writing.
- Machine learning, multi-agent systems, and AI-assisted software development with Codex, Claude Code, and Hermes.


# 🎯 Hobbies

**Road trips and sim racing.** I enjoy driving and have completed solo trips around Qinghai–Gansu (~2,000 km, 2023) and Yunnan–Guizhou–Sichuan (2022). I also play *Le Mans Ultimate* and *Assetto Corsa Competizione*.

**Football and Formula 1.** I enjoy playing and watching football, and follow F1—especially Max Verstappen and Charles Leclerc.

**Gaming.** I play *Teamfight Tactics*, have reached Master rank on the Chinese server, and have participated in local open qualifiers.
