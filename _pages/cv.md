---
layout: default
title: "CV"
permalink: /cv/
redirect_from:
  - /resume
---

<h1 class="page-title">Curriculum Vitae</h1>

<p><strong>Yuhao He | 何宇浩</strong><br>
Ph.D. Student in Artificial Intelligence (expected graduation: June 2028)<br>
Macau University of Science and Technology · Macau, China<br>
<a href="mailto:3250004430@student.must.edu.mo">3250004430@student.must.edu.mo</a></p>

<p><a href="{{ '/files/Yuhao_He_CV.pdf' | relative_url }}?v=e2d9c05908">[Download CV (English)]</a> · <a href="{{ '/files/Yuhao_He_CV_CN.pdf' | relative_url }}?v=ffd9ac86f1" lang="zh-CN">[下载中文简历]</a></p>

<p><strong>Research focus:</strong> Secure and trustworthy AI, with a particular interest in protecting visual content from malicious generative editing. Current directions include Adversarial Machine Learning, Data Poisoning, and Generative AI Security.</p>

## Education

<div class="timeline">
  <div class="timeline__item">
    <p><strong>Macau University of Science and Technology</strong><span>Sep. 2025 – Jun. 2028 (Expected)</span></p>
    <p>Ph.D. in Artificial Intelligence, Faculty of Innovation Engineering</p>
    <p>GPA: 3.85/4.0</p>
    <p>Supervisor: Assistant Professor <a href="https://jinyutian.github.io/">Jinyu Tian</a></p>
  </div>
  <div class="timeline__item">
    <p><strong>Macau University of Science and Technology</strong><span>Sep. 2023 – Jun. 2025</span></p>
    <p>M.S. in Intelligent Technology, Faculty of Innovation Engineering</p>
    <p>GPA: 3.71/4.0</p>
    <p>Supervisor: Assistant Professor <a href="https://jinyutian.github.io/">Jinyu Tian</a></p>
  </div>
  <div class="timeline__item">
    <p><strong>Foshan University</strong><span>Sep. 2019 – Jun. 2023</span></p>
    <p>B.S. in Mathematics and Applied Mathematics (AI Innovation Class), Department of Mathematics and Big Data</p>
    <p>Average Score: 86.8/100 · Rank: 5/72</p>
    <p>Supervisor: Prof. <a href="https://www.researchgate.net/profile/Xianwei-Zheng-2">Xianwei Zheng</a></p>
  </div>
</div>

## Publications

<ol class="cv-publications">
{% assign sorted_publications = site.publications | sort: "date" | reverse %}
{% for post in sorted_publications %}
  {% unless post.visible == false %}
  <li>{{ post.citation }} {% for link in post.links %}{% assign link_label = link.label | downcase %}{% if link_label == "paper" or link_label == "code" %}<a href="{{ link.url }}">[{{ link.label }}]</a>{% endif %}{% endfor %}</li>
  {% endunless %}
{% endfor %}
</ol>

## Honors & Awards

<ul class="honors-list">
  <li><span>[2023]</span> Outstanding Graduate, Foshan University.</li>
  <li><span>[2023]</span> Recipient of the Foshan Specialty Medical Catheters Innovation and Entrepreneurship Scholarship.</li>
  <li><span>[2021]</span> <strong>National Scholarship for Undergraduates.</strong></li>
  <li><span>[2021]</span> National Second Prize, China Undergraduate Mathematical Contest in Modeling.</li>
  <li><span>[2020]</span> Second Prize, “GBA Cup” Guangdong–Hong Kong–Macao Financial Mathematics Modeling Competition.</li>
</ul>

## Internship Experience

<div class="experience-list">
  <div class="experience-row">
    <a class="experience-row__logo" href="https://lib-services.um.edu.mo/streaming/co_vod/LIB_CO_2019_071" aria-label="Zhuhai UM Science &amp; Technology Research Institute">
      <span aria-hidden="true" style="display: block; width: 100%; height: 100%; background: url('{{ '/images/institutions/zumri-logo.jpg' | relative_url }}') 2% center / 425% no-repeat"></span>
    </a>
    <div class="experience-row__content">
      <p><strong>Zhuhai UM Science &amp; Technology Research Institute</strong><span>Jul. 2023 – Sep. 2023</span></p>
      <p><em>Research Assistant</em></p>
      <p>Built a virtual fashion model system using SAM and Stable Diffusion to generate images of models wearing specified garments. Deployed it as a Flask web service so e-commerce clients could showcase products with fewer photoshoots.</p>
    </div>
  </div>
  <div class="experience-row">
    <a class="experience-row__logo" href="https://www.joyy.com/" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/companies/joyy-logo.jpg' | relative_url }}" alt="JOYY logo" width="112" height="64" loading="lazy">
    </a>
    <div class="experience-row__content">
      <p><strong>JOYY, Guangzhou</strong><span>Feb. 2023 – Jun. 2023</span></p>
      <p><em>Algorithm Intern</em></p>
      <p>Analyzed social media data and refined risk control rules to detect prohibited promotional content, reducing the false-negative rate from <b>12% to 5%</b>.</p>
    </div>
  </div>
  <div class="experience-row">
    <a class="experience-row__logo" href="https://dayandata.cn/" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/companies/dayan-data-logo.png' | relative_url }}" alt="Foshan Dayan Data logo" width="88" height="88" loading="lazy">
    </a>
    <div class="experience-row__content">
      <p><strong>Foshan Dayan Data Technology Co., Ltd.</strong><span>Jun. 2021 – Aug. 2021</span></p>
      <p><em>Algorithm and Development Intern</em></p>
      <ul>
        <li>Helped develop a deep learning system that identified strawberry pests and diseases with <b>89% accuracy across 14 categories</b>. I am a co-inventor on the resulting Chinese invention patent (ZL202210536421.0).</li>
        <li>Led the development of a WeChat mini-program deployed on local strawberry farms. The software received copyright registration in 2021.</li>
      </ul>
    </div>
  </div>
</div>

## Patents & Copyrights

<ul class="copyright-list">
  <li><strong>[Granted Patent]</strong> Chuntao Jiang, Guanshou Gan, Xuncan Xiao, <strong>Yuhao He</strong>, et al., “A Method and Device for Pest and Disease Identification Based on a Residual Network,” Chinese Invention Patent No. ZL202210536421.0, Foshan University, Grant Publication No. CN115035511B, granted Nov. 3, 2026. <a href="https://patents.google.com/patent/CN115035511A/zh">[Application publication]</a></li>
  <li><strong>[Software Copyright]</strong> Foshan Dayan Data Technology Co., Ltd., <strong>Yuhao He</strong>, et al., “Strawberry Pest and Disease Identification Mini Program V1.0,” Software Copyright Registration No. 2022SRA003183, National Copyright Administration of the People’s Republic of China, Nov. 7, 2021.</li>
</ul>

## Academic Service

<p class="service-role">Journal Reviewer</p>
<ul class="service-list">
  <li><a href="https://ieee-cas.org/publication/tcsvt">IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)</a></li>
  <li><a href="https://www.sciencedirect.com/journal/pattern-recognition">Pattern Recognition (PR)</a></li>
</ul>

## Academic Profiles

[Google Scholar](https://scholar.google.com/citations?user=Ug6Zp5IAAAAJ) · [OpenReview](https://openreview.net/profile?id=~Yuhao_He2) · [GitHub](https://github.com/Anson-He)
