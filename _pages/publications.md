---
layout: page
permalink: /publications/
title: Publications
description: ""

nav: true
nav_order: 2
---

{% capture pub_stats %}
<span class="ph-stat s1"><span class="num">80+</span> Papers</span>
<span class="ph-stat s2"><span class="num">33</span> NLP <span style="color:#888;font-weight:500;">· ACL/EMNLP/NAACL</span></span>
<span class="ph-stat s4"><span class="num">9</span> CV <span style="color:#888;font-weight:500;">· ICCV/CVPR</span></span>
<span class="ph-stat s3"><span class="num">27</span> ML <span style="color:#888;font-weight:500;">· NeurIPS/ICLR/ICML/AAAI</span></span>
<span class="ph-stat s5"><span class="num">19</span> DM <span style="color:#888;font-weight:500;">· KDD/SIGMOD/WWW</span></span>
{% endcapture %}
{% include page_hero.html
   eyebrow="Research Output"
   title="Publications & Preprints"
   subtitle="We publish in high-impact CS conferences and journals, collaborating with leading industry labs including AWS AI Labs, Meta, and NAVER AI Lab. Our work spans NLP, CV, ML, and Data Mining."
   stats=pub_stats
   orb_a="#4285f4"
   orb_b="#ea4335"
   eyebrow_color="#4285f4" %}

<p style="font-size: 0.8rem; color: #888; margin: -1rem 0 1.5rem 0; font-style: italic;">
  * denotes corresponding authors &nbsp;|&nbsp; {} denotes co-first authorship
</p>

<style>
.project-block {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  gap: 1.5rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
  padding: 1.2rem;
  border-radius: 12px;
  background: #fff;
  border: 1px solid #f0f0f0;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.project-block:hover {
  box-shadow: 0 8px 25px rgba(0,0,0,0.08), 0 2px 10px rgba(0,0,0,0.04);
  border-color: #e0e0e0;
  transform: translateY(-2px);
}

.project-block .img-col {
  flex: 1 1 10%;
  max-width: 280px;
  overflow: hidden;
  border-radius: 8px;
}

.project-block .text-col {
  flex: 1 1 60%;
}

.project-block img {
  width: 100%;
  height: auto;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition: transform 0.4s ease;
}

.project-block:hover img {
  transform: scale(1.03);
}

/* 모바일: 이미지 위, 텍스트 아래 */
@media (max-width: 768px) {
  .project-block {
    flex-direction: column;
    padding: 0.8rem;
  }

  .project-block .img-col,
  .project-block .text-col {
    flex: 1 1 100%;
    max-width: 100%;
  }
}
</style>

<h2 style="margin-bottom: 1.5rem; font-size: 1.4rem; font-weight: 700; color: #333; border-left: 4px solid #4285f4; padding-left: 0.8rem;">Preprint</h2>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/27-arXiv-r2b.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        arXiv
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Ready2Blend: From Natural-Language Instructions to Composable Alignment Prompts
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jeesu Jung, Hwan Chang, Juseon Do, Jeonghwan Choi, Jinho Choo, Sungwoo Nam, S. K. Hong, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Samsung SDS)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     arXiv preprint arXiv:2609.39365, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-arXiv-solar.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
   <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        arXiv
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Solar Open 2 Technical Report
    </h3>
    <!-- Full author list (53): Sungrae Park, Sanghoon Kim, Gyoungjin Gim, Jungho Cho, Hyunwoong Ko, Minbyul Jeong, Minjeong Kim, Keunwoo Choi, Chaehun Shin, Chanwoong Yoon, Dongjun Kim, Eunwon Kim, Gyungin Shin, Hyeonju Lee, Hyungkyu Kang, Inseo Song, Jisu Bae, Jiyoon Han, Jiyun Lee, Joonkee Kim, Junyeop Lee, Mikyoung Cha, Sangwon Yu, Sehwan Joo, Seokyoon Kang, Seonghoon Yang, Seung Shin, Seunghyun Lee, Seungseop Lim, Seungyoun Shin, Sukyung Lee, Taegyeong Eo, Taehwan Oh, Taewhoo Lee, Wonho Song, Wonjun Oh, Wonseok Hwang, Yunsu Kim, Yura Shim, Hwalsuk Lee, Sunghun Kim, Du-Seong Chang, Kyunghyun Cho, Seungju Han, Yejin Choi, Junsuk Choe, Hwaran Lee, Minjeong Ban, Taewon Yun, Hwanjun Song, Jae-Gil Lee, KyungTae Lim, Alice Oh -->
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Sungrae Park, Sanghoon Kim, Gyoungjin Gim, <i>et al.</i>, Minjeong Ban, Taewon Yun, Hwanjun Song, Jae-Gil Lee, KyungTae Lim, and Alice Oh <span style="color:#888;">(53 authors)</span>
      <span style="color: #1a73e8; font-weight: bold;">(with Upstage)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     arXiv preprint arXiv:2607.20062, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/27-arXiv-socrat.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        arXiv
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      SoCRATES: Towards Reliable Automated Evaluation of Proactive LLM Mediation across Domains and Socio-cognitive Variations
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Taewon Yun, Hyeonseong Park, Jeonghwan Choi, Hayoon Park, Yeeun Choi, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     arXiv preprint arXiv:2606.05563, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-eccv-vaex.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
   <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        arXiv
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Video
    </span>
      Reasoning over Video: Evaluating How MLLMs Extract, Integrate, and Reconstruct Spatiotemporal Evidence
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Seunghwan Bang, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     arXiv preprint arXiv:2603.13091, 2026
    </p>
  </div>
</div>


<h2 style="margin-top: 3.5rem; margin-bottom: 0.5rem; font-size: 1.4rem; font-weight: 700; color: #333; border-left: 4px solid #4285f4; padding-left: 0.8rem;">International Conferences and Journals</h2>
<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2027
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/27-KDD-Retail.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Toward Agentic Retrieval-Augmented Generation for Enterprise Retail Workflows over Heterogeneous Data Sources
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Jeonghwan Choi, Jibin Hwang}, HaYoon Park, Hyeonjae Cheon, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Knowledge Discovery and Data Mining, 2027
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-NeurIPS-VRAG.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
   <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Video
    </span>
      Rethinking RAG in Long Videos: What to Retrieve and How to Use It?
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Yuho Lee, Jisu Shin, Hee-Yeon Kim, Jihwan Bang, Juntae Lee, Kyuwoong Hwang, Fatih Porikli, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Qualcomm)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Learning Representations, 2027
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/27-arXiv-play.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Video
    </span>
      PlaylistEval: Can Video-Language Judges Be Trusted at Day Scale and Beyond?
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Shayekh Bin Islam and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Learning Representations, 2027
    </p>
  </div>
</div>

<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2026
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-NeurIPS-Tutor.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      LLM-as-a-Tutor: Policy-Aware Prompt Adaptation for Non-Verifiable RL
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Yujin Kim, Namgyu Ho, Sangmin Hwang, Joonkee Kim, Yongjin Yang, Sangmin Bae, Seungone Kim, Jaehun Jung, Se-Young Yun*, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Upstage, UofT, CMU, NVIDIA)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-NeurIPS-PRISMIC.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      PRISMIC: Reconstructing User Preference via Intent Decomposition and Consolidation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Jiwon Jeong, Hwanjun Song*, and Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-NeurIPS-VLM.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Training-Free Active Test-Time Adaptation for Vision-Language Models
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jihwan Bang, Sumyeong Ahn, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-cite.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Show Me How You Cite: Citation Fidelity, Usage, and Topology in the Evidence Behavior of AI Scientific Writing
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Jihwan Oh, Gyeonghun Sun}, Jisoo Kim, Yuho Lee, Taewon Yun, Jisu Shin, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Main), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-gearec.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      Illuminating the Path: Reachability-Aware Supervision Curation for LLM-Based Recommendation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Jiwon Jeong, Hwanjun Song*, and Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Main), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-taccot.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      TAC-CoT: Tool-Empowered Implicit Chain-of-Thought via Interleaving Explicit Tokens
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Juseon Do, Sangmin Bae, Jeesu Jung*, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Main), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-scroll.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Don’t Scroll Back: Missing-Evidence Memory for Streaming Dialogue Summarization
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hyangsuk Min and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-robustrag.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Towards Robust Retrieval-Augmented Generation via Reliability-Aware Adaptive Evidence Selection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Minkyu Che, Jihwan Oh, Jeonghwan Choi, Jeesu Jung*, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-emnlp-timelyrag.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Youngeun Nam, Joeun Kim, Hwanjun Song, Susik Yoon, Jae-Gil Lee*, and Byung Suk Lee
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-cikm-tagrec.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      TAG-Rec: Grounding LLM-based Recommendation via Trigger-Anchored GRPO
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Jiwon Jeong, Hwanjun Song*, and Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Information and Knowledge Management, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-cikm-nologs.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      No Logs, Only Catalogs: Catalog-to-Supervision Training for Recommendation with LLM-Simulated Preferences
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Jiwon Jeong, Hwanjun Song*, and Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Information and Knowledge Management, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-colm-retailsim.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      What Makes a Sale? Rethinking End-to-End Seller–Buyer Retail Dynamics with LLM Agents
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jeonghwan Choi, Jibin Hwang, Gyeonghun Sun, Minjeong Ban, Taewon Yun, Hyeonjae Cheon, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with GS Retail)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Conference on Language Modeling, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-COLM-SPICE.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Quality of Rejections Matters: Preference Data Construction for Faithful Summarization
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jihwan Oh, Taewon Yun, Minkyu Che, Sundong Kim, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Conference on Language Modeling, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-COLM-RaQE.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      RAQE: Reranker-Aligned Query Expansion via Label-Free Group-Relative Policy Optimization
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Gyeonghun Sun, Jeonghwan Choi, Sundong Kim, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Conference on Language Modeling, 2026
    </p>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-COLM-QCaRE.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Towards Query-Agnostic RAG Evaluation via Query Coverage and Claim Verifiability
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jeonghwan Choi, Taewon Yun, Minjeong Ban, Jae-Gil Lee, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Conference on Language Modeling, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-ECCV-CURE.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ECCV
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(9, 120, 124);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      CURE: Cumulative Knowledge Reuse for Efficient Device-Server Hybrid Inference in Vision-Language Models
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Youngjun Lee, Doyoung Kim, Junhyeok Kang, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on European Conference on Computer Vision, 2026
    </p>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-icml-doyoung.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Breaking the Reference Bottleneck via Learning to Rewrite Conversational Queries without Gold Reference Passages
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Doyoung Kim, Youngjun Lee, Joeun Kim, Jihwan Bang, Hwanjun Song, Susik Yoon, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Machine Learning, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-icml-soyoung.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Graph
    </span>
      Quantile-Free Uncertainty Quantification in Graph Neural Networks
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Soyoung Park, Hwanjun Song, and Sungsu Lim*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Machine Learning, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-acl-alignment.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Alignment Tuning for Large Language Models: A Data-Centric Lens on Alignment Data Pipelines
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Hwanjun Song*
    <span style="color: #1a73e8; font-weight: bold;"> (Sole-authored!)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Findings), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-acl-qudar.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      QuDAR: Query-Wise Dual-Perspective Adaptive Retrieval
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Joeun Kim, Seunghyouk Yoon, Xuan-Bach Le, Youngeun Nam, Doyoung Kim, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Main), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-acl-cord.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Distilling Long-CoT Reasoning through Collaborative Step-wise Multi-Teacher Decoding
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Taewon Yun, Jisu Shin, Jeonghwan Choi, Seunghwan Bang, Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Findings), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-aclr2end.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Distilling LLM Reasoning into Dense Encoders: Bridging the Accuracy-Efficiency Gap in Recommendation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Daeyoung Roh, A Young Kim, Hwanjun Song*, Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Findings), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-acl-tracing.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Tracing Logit Trajectories Across Layer Depth: Dataset-Level Explainability for Language Models
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Jeesu Jung, Sangkeun Jung*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Main), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-acl-empirical.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Empirical Analysis of Task Mixture Effects in Instruction Tuning: A Statistical Approach
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Jeesu Jung, Sangkeun Jung*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Findings), 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/26-iclr-ban.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Completing Missing Annotation: Multi-Agent Debate for Accurate and Scalable Relevant Assessment for IR Benchmarks
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Minjeong Ban, Jeonghwan Choi, Hyangsuk Min}, Nicole Hee-Yeon Kim, Minseok Kim, Jae-Gil Lee, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Meta)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Learning Representations, 2026
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-cikm-song.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        WSDM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Aligning Extraction and Generation for Robust Retrieval-Augmented Generation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song*, Jeonghwan Choi, and Minseok Kim
      <span style="color: #1a73e8; font-weight: bold;">(with Meta)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Web Search and Data Mining, 2026
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/abs/2503.04789" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    [<a href="https://huggingface.co/DISLab/Ext2Gen-8B-R2" style="text-decoration: none; color: #1a73e8;">Model</a>] 
    </div>
  </div>
</div>


<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2025
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-emnlp-hamlet.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Towards a Holistic and Automated Evaluation Framework for Multi-Level Comprehension of LLMs in Book-Length Contexts
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Yuho Lee, Jiaqi Deng}, Nicole Hee-yeon Kim, Hyangsuk Min, Taewon Yun, Minjeong Ban, Yul Kim, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Main), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-emnlp-han.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      Rethinking LLM-Based Recommendations: A Personalized Query-Driven Parallel Integration
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Hwanjun Song*, and Mun Young Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2025
    </p>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-colm-yun.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      ReFeed: Multi-Dimensional Summarization Refinement with Reflective Reasoning on Feedback
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Taewon Yun, Jihwan Oh, Hyangsuk Min, Yuho Lee, Jihwan Bang, Jason Cai, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Conference on Language Modeling, 2025
    </p>
    [<a href="https://arxiv.org/abs/2503.21332" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25_iccv_gcm.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICCV
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Robust Dataset Condensation using Supervised Contrastive Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Nicole Hee-Yeon Kim and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Computer Vision, 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-dmkd-han.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(47, 91, 211);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        DMKD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Fine-Grained Multi-Prompt Essay Scoring with Multi-Level Disentanglement
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Donghee Han, Daeyoung Roh, Euihwan Han, Hwanjun Song*, and Mun Yong Yi*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      Data Mining and Knowledge Discovery (SCIE, IF=5.3), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-sigir-bang.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        SIGIR (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(130, 60, 14);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      LLM-based User Profile Management for Recommender System
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Seunghwan Bang, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      International ACM SIGIR Conference on Research and Development in Information Retrieval (GENNEXT Workshop), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/abs/2502.14541" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-acl-min.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Towards Multi-dimensional Evaluation of LLM Summarization across Domains and Languages
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Hyangsuk Min, Yuho Lee}, Minjeong Ban, Jiaqi Deng, Nicole Hee-Yeon Kim, Taewon Yun, Hang Su, Jason Cai, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      Annual Meeting of the Association for Computational Linguistics (Main), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-w2p-choi.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Word2Passage : Word-level Importance Re-weighting for Query Expansion
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jeonghwan Choi, Minjeong Ban, Minseok Kim, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Meta)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Findings), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-kdd-nam.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
      Bi-Modal Learning for Networked Time Series
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Youngeun Nam, Jihye Na, Susik Yoon, Hwanjun Song, Jae-Gil Lee*, and Byung Suk Lee
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Knowledge Discovery and Data Mining, 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-icwsm-na.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICWSM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
      Mobility Networked Time-Series Forecasting Benchmark Datasets
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jihye Na, Youngeun Nam, Susik Yoon, Hwanjun Song, Byung Suk Lee, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International AAAI Conference on Web and Social Media, 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-naacl-song.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NAACL (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Learning to Summarize from LLM-generated Feedback
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song*, Taewon Yun, Yuho Lee, Jihwan Oh, Gihun Lee, Jason Cai, and Hang Su
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon, HyperConnect)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Conference of the North American Chapter of the Association for Computational Linguistics (Main), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://aclanthology.org/2025.naacl-long.38.pdf" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    [<a href="https://huggingface.co/DISLab/SummLlama3-8B" style="text-decoration: none; color: #1a73e8;">Data</a>] 
    [<a href="https://huggingface.co/datasets/DISLab/FeedSum" style="text-decoration: none; color: #1a73e8;">Model</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-naacl-manaz.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NAACL (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Faithful, Unfaithful or Ambiguous? Multi-Agent Debate with Initial Stance for Summary Evaluation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Mahnaz Koupaee, Jake W. Vincent, Saab Mansour, Igor Shalyminov, Han He, Hwanjun Song, Raphael Shu, Jianfeng He, Yi Nian, Amy Wing-mei Wong, and Kyu J. Han, Hang Su*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Conference of the North American Chapter of the Association for Computational Linguistics (Main), 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/pdf/2502.08514" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-iclr-lee.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(9, 120, 124);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Multimodal
    </span>
      RA-TTA: Retrieval-Augmented Test-Time Adaptation for Vision-Language Models
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Youngjun Lee, Doyoung Kim, Junhyeok Kang, Jihwan Bang, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Learning Representations, 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=V3zobHnS61" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/25-coling-oh.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        COLING (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Learning to Verify Summary Facts with Fine-Grained LLM Feedback
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Jihwan Oh, Jeonghwan Choi, Nicole Hee-Yeon Kim, Taewon Yun, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Computational Linguistics, 2025
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/pdf/2412.10689" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2024
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-emnlp-lee.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      UniSumEval: Towards Unified, Fine-grained, Multi-dimensional Summarization Evaluation for LLMs
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Yuho Lee, Taewon Yun}, Jason Cai, Hang Su, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/pdf/2409.19898" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    [<a href="https://github.com/disl-lab/unisumeval-v1.0" style="text-decoration: none; color: #1a73e8;">Data</a>] 
    </div>
    </div>
  </div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-neurips-shin.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>    
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
      Exploiting Representation Curvature for Boundary Detection in Time Series
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Yooju Shin, Jaehyun Park, Susik Yoon, Hwanjun Song, Byung Suk Lee, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Advances in Neural Information Processing Systems, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=WK2KxPAMQv" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-eccv-ma.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ECCV
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(9, 120, 124);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Multimodal
    </span>
      Controllable Contextualized Image Captioning: Directing the Visual Narrative through User-Defined Highlights
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Shunqi Mao, Chaoyi Zhang, Hang Su, Hwanjun Song, Igor Shalyminov, and Weidong Cai*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon, USYD)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on European Conference on Computer Vision, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://arxiv.org/pdf/2407.11449" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-pr-prompt.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        PR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Prompt-Guided DETR with RoI-Pruned Masked Attention for Open-Vocabulary Object Detection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     {Hwanjun Song* and Jihwan Bang}
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      Pattern Recognition (SCIE, IF=8.0), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-iot-qhyvit.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(8, 103, 138);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        IoT
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Q-HyViT: Post-Training Quantization of Hybrid Vision Transformers with Bridge Block Reconstruction for IoT Systems
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Jemin Lee, Yongin Kwon, Sihyeong Park, Misun Yu, Jeman Park, and Hwanjun Song*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      IEEE Internet of Things Journal (SCIE, IF=10.6), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-acl-finesure.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      FineSurE: Fine-grained Summarization Evaluation using LLMs
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Hwanjun Song*, Hang Su, Igore Shalyminov, Jason Cai, and Saab Mansour
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Main), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-acl-negate.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      Can Your Model Tell a Negation from an Implicature? Unravelling Challenges With Intent Encoders
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Yuwei Zhang, Siffi Singh, Sailik Sengupta, Igor Shalyminov, Hwanjun Song, and Saab Mansour
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In Annual Meeting of the Association for Computational Linguistics (Main), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-icml-onesize.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      One Size Fits All for Semantic Shifts: Adaptive Prompt Tuning for Continual Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Doyoung Kim, Susik Yoon, Dongmin Park, Youngjun Lee, Hwanjun Song, Jihwan Bang, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Machine Learning, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=WK2KxPAMQv" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-naacl-magid.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NAACL (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
      MAGID: An Automated Pipeline for Generating Synthetic Multi-modal Datasets
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Hossein Aboutalebi, Hwanjun Song*, Yusheng Xie, Arshit Gupta, Justin Sun, Hang Su, Igor Shalyminov, Nikolaos Pappas, Siffi Singh, and Saab Mansour
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Annual Conference of the North American Chapter of the Association for Computational Linguistics (Main), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-naacl-tofu.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NAACL
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
     TofuEval: Evaluating Hallucinations of LLMs on Topic-Focused Dialogue Summarization
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Liyan Tang, Igor Shalyminov, Amy Wing-mei Wong, Jon Burnsky, Jake W Vincent, Yu’an Yang, Siffi Singh, Song Feng, Hwanjun Song, Hang Su, Lijia Sun, Yi Zhang, Saab Mansour, and Kathleen McKeown
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Annual Conference of the North American Chapter of the Association for Computational Linguistics (Main), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-naacl-ssds.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NAACL (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
     Semi-Supervised Dialogue Abstractive Summarization via High-Quality Pseudolabel Selection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Jianfeng He, Hang Su, Jason Cai, Igor Shalyminov, Hwanjun Song, and Saab Mansour
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Annual Conference of the North American Chapter of the Association for Computational Linguistics (Main), 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-www-time.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        WWW
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
      Breaking the Time-Frequency Granularity Discrepancy in Time-Series Anomaly Detection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Youngeun Nam, Susik Yoon, Yooju Shin, Minyoung Bae, Hwanjun Song, Jae-Gil Lee*, and Byung Suk Lee
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Proceedings of The Web Conference, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-aaai-cl.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
       background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        AAAI
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Adaptive Shortcut Debiasing for Online Continual Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Doyoung Kim, Dongmin Park, Yooju Shin, Jihwan Bang, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In AAAI Conference on Artificial Intelligence, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/24-aaai-balancemix.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
       background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        AAAI
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Toward Robustness in Multi-label Classification: A Data Augmentation Strategy against Imbalance and Noise
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song*, Minseok Kim, and Jae-Gil Lee
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In AAAI Conference on Artificial Intelligence, 2024
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>



<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2023
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-emnlp-discal.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
     Enhancing Abstractiveness of Summarization Models through Calibrated Distillation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Hwanjun Song*, Igor Shalyminov, Hang Su, Siffi Singh, Kaisheng Yao, and Saab Mansour
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Findings), 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://aclanthology.org/2023.findings-emnlp.468/" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    [<a href="https://github.com/amazon-science/discal" style="text-decoration: none; color: #1a73e8;">Code</a>] 
    </div>
    </div>
  </div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-emnlp-free.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(7, 95, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        EMNLP
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(197, 38, 179);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NLP
    </span>
     Fast and Robust Early-Exiting Framework for Autoregressive Language Models with Synchronized Parallel Decoding
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     {Sangmin Bae, Jongwoo Ko}, Hwanjun Song*, and Se-Young Yun*
      <span style="color: #1a73e8; font-weight: bold;">(with Amazon)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Empirical Methods in Natural Language Processing (Main), 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>]
    </div>
    </div>
  </div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-neurips-robust.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Robust Data Pruning under Label Noise via Maximizing Re-labeling Accuracy
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Dongmin Park, Seola Choi, Doyoung Kim, Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-iccv-dap.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICCV (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Generating instance-level prompts for rehearsal-free continual learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Dahuin Jung, Dongyoon Han, Jihwan Bang, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, Amazon, SNU)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Computer Vision, 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-icml-corssmatch.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
     Context Consistency Regularization for Label Sparsity in Time Series
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Yooju Shin, Susik Yoon, Hwanjun Song, Dongmin Park, Byunghyun Kim, Jae-Gil Lee*, and Byung Suk Lee
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Machine Learning, 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-cvpr-logo.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CVPR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
    Re-thinking Federated Active Learning based on Inter-class Diversity
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     {SangMook Kim, Sangmin Bae}, Hwanjun Song*, and Se-Young Yun*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Computer Vision and Pattern Recognition, 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-iclr-online.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Online Boundary-Free Continual Learning by Scheduled Data Prior
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hyunseo Koh, Minhyuk Seo, Jihwan Bang, Hwanjun Song, Deokki Hong, Seulki Park, Jung-Woo Ha, and Jonghyun Choi*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, GIST)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Learning Representations, 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/23-vldb-survey.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(47, 91, 211);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        VLDB
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(12, 88, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Survey
    </span>
     Data Collection and Quality Challenges in Deep Learning: A Data-centric AI Perspective
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Steven Euijong Whang, Yuji Roh, Hwanjun Song, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      The VLDB Journal (SCIE, IF=4.2), 2023
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
     <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 500 citations</span>
    </div>
  </div>
</div>


<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2022
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-neurips-mqnet.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Meta-Query-Net: Resolving Purity-Informativeness Dilemma in Open-set Active Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Dongmin Park, Yooju Shin, Jihwan Bang, Youngjun Lee, Hwanjun Song*, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=WK2KxPAMQv" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-neurips-ssl.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Understanding Cross-Domain Few-Shot Learning: An Experimental Study
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Jaehoon Oh, Sungnyun Kim, Namgyu Ho}, Jin-Hwa Kim, Hwanjun Song*, and Se-Young Yun*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Advances in Neural Information Processing Systems, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=WK2KxPAMQv" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-icdm-pincet.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICDM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
     Multi-View POI-level Cellular Trajectory Reconstruction for Digital Contact Tracing of Infectious Diseases
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Dongmin Park, Junhyeok Kang, Hwanjun Song, Susik Yoon, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Data Mining, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-cikm-eclip.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     E-CLIP: Large-Scale Vision-Language Representation Learning in E-Commerce
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Wonyoung Shin, Jonghun Park, Taekang Woo, Yongwoo Cho, Kwangjin Oh, and Hwanjun Song*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Information and Knowledge Management, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-cikm-fedrn.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
    FedRN: Exploiting k-Reliable Neighbors Towards Robust Federated Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Sangmook Kim, Wonyoung Shin, Soohyuk Jang, Hwanjun Song*, and Se-Young Yun*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Information and Knowledge Management, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-cikm-refine.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
   ReFine: Re-randomization before Fine-tuning for Cross-domain Few-shot Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      {Jaehoon Oh, Sungnyun Kim, Namgyu Ho}, Jin-Hwa Kim, Hwanjun Song*, and Se-Young Yun*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Information and Knowledge Management, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-tnnls-noisy.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        TNNLS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(12, 88, 41);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Survey
    </span>
      Learning from Noisy Labels with Deep Neural Networks: A Survey
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, Minseok Kim, Dongmin Park, Yooju Shin, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     IEEE Transactions on Neural Networks and Learning Systems (SCIE, IF=14.255), 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 1,000 citations</span>
    </div>
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-icml-time.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Time Is MattEr: Temporal Self-supervision for Video Transformers
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Sukmin Yun, Jaehyung Kim, Dongyoon Han, Hwanjun Song, Jung-Woo Ha, and Jinwoo Shin*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Machine Learning, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-icml-condense.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Dataset Condensation via Efficient Synthetic-Data Parameterization
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Jang-Hyun Kim, Jinuk Kim, Seong Joon Oh, Sangdoo Yun, Hwanjun Song, Joonhyun Jeong, Jung-Woo Ha, and Hyun Oh Song*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, SNU)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Machine Learning, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
     <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 200 citations</span>
    </div>
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-iclr-time.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
      Coherence-based Label Propagation over Time Series for Accelerated Active Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Yooju Shin, Susik Yoon, Sundong Kim, Hwanjun Song, Jae-Gil Lee*, and Byung Suk Lee
      <span style="color: #1a73e8; font-weight: bold;">(with UVM)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
   In International Conference on Learning Representations, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-iclr-vidt.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICLR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      VIDT: An Efficient and Effective Fully Transformer-based Object Detector
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Hwanjun Song*, Deqing Sun, Sanghyuk Chun, Varun Jampani, Dongyoon Han, Byeongho Heo, Wonjae Kim, and Ming-Hsuan Yang
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, Google)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
  In International Conference on Learning Representations, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 100 citations</span>
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-aaai-melon.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        AAAI
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(130, 60, 14);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
      Meta-Learning for Online Update of Recommender Systems
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Minseok Kim, Hwanjun Song, Yooju Shin, Dongmin Park, Kijung Shin, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
  In AAAI Conference on Artificial Intelligence, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-aaai-covidee.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        AAAI (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
     Covid-EENet: Predicting Fine-Grained Impact of COVID-19 on Local Economies
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Doyoung Kim, Hyangsuk Min, Youngeun Nam, Hwanjun Song, Susik Yoon, Minseok Kim, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
 In AAAI Conference on Artificial Intelligence, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/22-cvpr-puridiver.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CVPR
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
   Online Continual Learning on A Contaminated Data Stream with Blurry Task Boundaries
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Jihwan Bang, Hyunseo Koh, Seulki Park, Hwanjun Song, Jung-Woo Ha, and Jonghyun Choi*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, GIST)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
   In International Conference on Computer Vision and Pattern Recognition, 2022
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>



<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2021
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/21-neurips-taufe.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        NeurIPS
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Task-agnostic undesirable feature deactivation using out-of-distribution data
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
   Dongmin Park, Hwanjun Song, MinSeok Kim, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
 In Advances in Neural Information Processing Systems, 2021
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>]
    </div>
  </div>
</div>



<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/21-bmvc-medusa.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(163, 19, 176);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        BMVC
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
   Exploiting Scene Depth for Object Detection with Multimodal Transformers
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Hwanjun Song*, Eunyoung Kim, Varun Jampan, Deqing Sun, Jae-Gil Lee, and Ming-Hsuan Yang
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER, Google)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In British Machine Vision Conference, 2021
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/21-kdd-morph.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Robust Learning by Self-Transition for Handling Noisy Labels
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, Minseok Kim, Dongmin Park, Yooju Shin, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Knowledge Discovery and Data Mining, 2021
     </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 100 citations</span>
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/21-kdd-tutorial.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(14, 74, 57);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Tutorial
    </span>
     Machine Learning Robustness, Fairness, and their Convergence
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Jae-Gil Lee, Yuji Roh, Hwanjun Song, and Steven Euijong Whang*
      <span style="color: #1a73e8; font-weight: bold;">(with NAVER)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Knowledge Discovery and Data Mining (Tutorial), 2021
     </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    [<a href="#" style="text-decoration: none; color: #1a73e8;">Video</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/21-aaai-premere.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(27, 42, 109);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        AAAI
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(130, 60, 14);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Recommendation
    </span>
     Premere: Meta-Reweighting via Self-Ensembling for Point-of-Interest Recommendation
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Minseok Kim, Hwanjun Song, Doyoung Kim, Kijung Shin, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
 In AAAI Conference on Artificial Intelligence, 2021
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div style="display: flex; align-items: center; margin-top: 1rem; margin-bottom: 1rem;">
  <div style="flex: 1; height: 2px; background: linear-gradient(to right, transparent, #d0d0d0, transparent);"></div>
  <div style="margin: 0 1rem; font-size: 1.6rem; font-weight: 700; color: #bbb; letter-spacing: 0.1em;">
    2017-2020
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/20-cikm-carpe.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(0, 109, 119);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        CIKM (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     Carpe Diem, Seize the Samples Uncertain" at the Moment" for Adaptive Batch Selection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, Minseok Kim, Sundong Kim, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with IBS)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    In International Conference on Information and Knowledge Management, 2020
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/20-ml-adabound.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ML
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      Ada-Boundary: Accelerating DNN Training via Adaptive Boundary Batch Selection
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
   Hwanjun Song, Sundong Kim, Minseok Kim, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with IBS)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
    Machine Learning (SCIE, IF=5.414), 2020
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>]
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/20-kdd-hicovid.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
     Hi-COVIDNet: Deep Learning Approach to Predict Inbound COVID-19 Patients and Case Study in South Korea
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
    Minseok Kim, Junhyeok Kang, Doyoung Kim, Hwanjun Song, Hyangsuk Min, Youngeun Nam, Dongmin Park, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In International Conference on Knowledge Discovery and Data Mining, 2020
     </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/20-pakdd-survival.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        PAKDD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(163, 163, 9);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Time Series
    </span>
     Revisit Prediction by Deep Survival Analysis
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
   Sundong Kim, Hwanjun Song, Sejin Kim, Beomyoung Kim, and Jae-Gil Lee*
      <span style="color: #1a73e8; font-weight: bold;">(with IBS)</span>
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Pacific-Asia Conference on Knowledge Discovery and Data Mining, 2020
     </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/20-www-trap.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        WWW (Oral)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
      TRAP: Two-level regularized autoencoder-based embedding for power-law distributed data
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
     Dongmin Park, Hwanjun Song, Minseok Kim, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
     In Proceedings of The Web Conference, 2020
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>


<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/19-icml-selfie.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(225, 132, 33);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        ICML (Spotlight)
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(80, 13, 114);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Vision
    </span>
     SELFIE: Refurbishing Unclean Samples for Robust Deep Learning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, Minseok Kim, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Machine Learning, 2019
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="https://openreview.net/pdf?id=WK2KxPAMQv" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    <span style="color:rgb(255, 11, 11); font-weight: bold;">Over 500 citations</span>
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/18-sigmod-rpdbscan.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(47, 91, 211);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        SIGMOD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(6, 68, 78);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Database
    </span>
    RP-DBSCAN: A Superfast Parallel DBSCAN Algorithm based on Random Partitioning
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, and Jae-Gil Lee*
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Management of Data, 2018
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>

<div class="project-block">
  <div class="img-col">
    <img src="/assets/img/paper/17-kdd-pamae.png" alt="Project 1">
  </div>
  <div class="text-col">
    <h3 style="font-size: 0.9rem; margin-bottom: 0.2rem; font-weight: bold;">
    <span style="
        display: inline-block;
        background-color:rgb(196, 138, 4);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        KDD
    </span>
    <span style="
        display: inline-block;
        background-color:rgb(6, 68, 78);  /* 원하는 색으로 변경 가능 */
        color: white;
        font-weight: bold;
        font-size: 0.75rem;
        padding: 0.2rem 0.6rem;
        border-radius: 6px;
        margin-right: 0.1rem;
    ">
        Database
    </span>
      PAMAE: Parallel k-Medoids Clustering with High Accuracy and Efficiency
    </h3>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; font-family: 'Roboto', monospace; color: #111;">
      Hwanjun Song, Jae-Gil Lee*, and Wook-Shin Han
    </p>
    <p style="font-size: 0.9rem; margin-bottom: 0.2rem; color:rgb(2, 4, 6); font-style: italic">
      In International Conference on Knowledge Discovery and Data Mining, 2017
    </p>
    <div style="font-size: 0.8rem; color: #555; margin-top: 0.0rem;">
    [<a href="#" style="text-decoration: none; color: #1a73e8;">PDF</a>] 
    </div>
  </div>
</div>