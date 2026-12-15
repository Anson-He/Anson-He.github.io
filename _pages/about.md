---
layout: default
title: "Yuhao He"
description: "Yuhao He (何宇浩) is a Ph.D. student at Macau University of Science and Technology researching trustworthy AI and generative content security."
permalink: /
redirect_from:
  - /about/
  - /about.html
---


<section id="about" class="content-section bio" markdown="1">

<div class="section-head"><h2>About</h2><span class="section-rule" aria-hidden="true"></span></div>

I am a Ph.D. student in Artificial Intelligence in the [Faculty of Innovation Engineering](https://www.must.edu.mo/en/fie) at [Macau University of Science and Technology](https://www.must.edu.mo/en), advised by Prof. [Jinyu Tian](https://jinyutian.github.io/). I expect to graduate in June 2028.

My research focuses on **AI security and privacy**. I study how people can protect the photos they share online from unauthorized editing. In particular, I explore how to prevent generative models from using a reference photo to recreate someone’s likeness in a new scene.

I also study **data poisoning** and how changes to training data can leave a model vulnerable to small input perturbations after deployment, even when its validation accuracy appears normal.

My current research interests include:

- Adversarial Machine Learning
- Data Poisoning and Protection
- Generative AI Security

<div class="callout">I am open to <strong>research internships</strong> and <strong>postdoctoral opportunities</strong>. I am also available for remote collaboration before graduation. Feel free to <a href="mailto:3250004430@student.must.edu.mo">contact me</a>.</div>

</section>

<section id="news" class="content-section" markdown="1">

<div class="section-head"><h2>News</h2><span class="section-rule" aria-hidden="true"></span></div>

<ul class="news-list">
{% assign combined_news = site.data.auto_news | concat: site.data.manual_news | sort: "date" | reverse %}
{% for item in combined_news %}
  <li><span class="date">{{ item.date }}</span><div>{{ item.text | replace: 'Escape the Context Manifold', '<em>Escape the Context Manifold</em>' | replace: 'Deferred Poisoning', '<em>Deferred Poisoning</em>' | replace: 'NeurIPS 2026', '<strong>NeurIPS 2026</strong>' | replace: 'AAAI 2026', '<strong>AAAI 2026</strong>' }}{% if item.url %} <a href="{{ item.url }}">[{{ item.label | default: "Link" }}]</a>{% endif %}</div></li>
{% endfor %}
</ul>

</section>

<section id="publications" class="content-section" markdown="1">

<div class="section-head"><h2>Publications</h2><span class="section-rule" aria-hidden="true"></span><span class="author-note">* Corresponding author</span></div>

<div class="publication-list">
{% assign sorted_publications = site.publications | sort: "date" | reverse %}
{% for post in sorted_publications %}
  {% unless post.visible == false %}
  {% include jemdoc-publication.html publication=post %}
  {% endunless %}
{% endfor %}
</div>

<p class="more-link">Complete publication records: <a href="https://scholar.google.com/citations?user=Ug6Zp5IAAAAJ">Google Scholar</a> · <a href="https://dblp.org/pid/257/8328-1.html">DBLP</a> · <a href="{{ '/publications/' | relative_url }}">Publication archive</a></p>

</section>

<section id="internship-experience" class="content-section" markdown="1">

<div class="section-head"><h2>Internship Experience</h2><span class="section-rule" aria-hidden="true"></span></div>

<div class="experience-list">
  <div class="experience-row">
    <a class="experience-row__logo" href="https://lib-services.um.edu.mo/streaming/co_vod/LIB_CO_2019_071" aria-label="Zhuhai UM Science &amp; Technology Research Institute">
      <span aria-hidden="true" style="display: block; width: 100%; height: 100%; background: url('{{ '/images/institutions/zumri-logo.jpg' | relative_url }}') 2% center / 425% no-repeat"></span>
    </a>
    <div class="experience-row__content">
      <p><strong>Zhuhai UM Science &amp; Technology Research Institute</strong><span>Jul. 2023 – Sep. 2023</span></p>
      <p><em>Research Assistant</em></p>
      <p>Developed an AI-powered virtual fashion model generation system using SAM and Stable Diffusion to generate images of models wearing specified garments, reducing the need for traditional photoshoots. Deployed the system via Flask as a web service for e-commerce product displays.</p>
    </div>
  </div>
  <div class="experience-row">
    <a class="experience-row__logo" href="https://www.joyy.com/" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/companies/joyy-logo.jpg' | relative_url }}" alt="JOYY logo" width="112" height="64" loading="lazy">
    </a>
    <div class="experience-row__content">
      <p><strong>JOYY, Guangzhou</strong><span>Feb. 2023 – Jun. 2023</span></p>
      <p><em>Algorithm Intern</em></p>
      <p>Improved the detection of policy-violating promotional content on social media platforms by optimizing content filtering rules, reducing the false-negative rate from <b>12% to 5%</b>.</p>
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
        <li>Contributed to the development of a deep learning-based strawberry disease and pest recognition system, achieving <b>89% accuracy across 14 categories</b>.</li>
        <li>Led the development of a WeChat mini-program deployed in local strawberry farms, resulting in a registered software copyright.</li>
      </ul>
    </div>
  </div>
</div>

</section>

<section id="patents-copyrights" class="content-section" markdown="1">

<div class="section-head"><h2>Patents & Copyrights</h2><span class="section-rule" aria-hidden="true"></span></div>

<ul class="patent-list">
  <li><strong>[Granted Patent]</strong> Chuntao Jiang, Guanshou Gan, Xuncan Xiao, <strong>Yuhao He</strong>, et al., “A Method and Device for Pest and Disease Identification Based on a Residual Network,” Chinese Invention Patent No. ZL202210536421.0, Foshan University, Grant Publication No. CN115035511B, granted Nov. 3, 2026. <a href="https://patents.google.com/patent/CN115035511A/zh">[Application publication]</a></li>
  <li><strong>[Software Copyright]</strong> Foshan Dayan Data Technology Co., Ltd., <strong>Yuhao He</strong>, et al., “Strawberry Pest and Disease Identification Mini Program V1.0,” Software Copyright Registration No. 2022SRA003183, National Copyright Administration of the People’s Republic of China, Nov. 7, 2021.</li>
</ul>

</section>

<section id="education" class="content-section" markdown="1">

<div class="section-head"><h2>Education</h2><span class="section-rule" aria-hidden="true"></span></div>

<div class="education-list">
  <div class="education-row">
    <a class="education-row__logo" href="https://www.must.edu.mo/en" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/institutions/must-emblem.jpg' | relative_url }}" alt="Macau University of Science and Technology emblem" width="88" height="88" loading="lazy">
    </a>
    <div class="education-row__content">
      <p><strong>Macau University of Science and Technology</strong><span>Sep. 2025 – Present</span></p>
      <p>Ph.D. in Artificial Intelligence, Faculty of Innovation Engineering</p>
      <p>GPA: 3.85/4.0</p>
      <p>Supervisor: Prof. <a href="https://jinyutian.github.io/">Jinyu Tian</a></p>
    </div>
  </div>
  <div class="education-row">
    <a class="education-row__logo" href="https://www.must.edu.mo/en" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/institutions/must-emblem.jpg' | relative_url }}" alt="Macau University of Science and Technology emblem" width="88" height="88" loading="lazy">
    </a>
    <div class="education-row__content">
      <p><strong>Macau University of Science and Technology</strong><span>Sep. 2023 – Jun. 2025</span></p>
      <p>M.S. in Intelligent Technology, Faculty of Innovation Engineering</p>
      <p>GPA: 3.71/4.0</p>
      <p>Supervisor: Prof. <a href="https://jinyutian.github.io/">Jinyu Tian</a></p>
    </div>
  </div>
  <div class="education-row">
    <a class="education-row__logo" href="https://www.fosu.edu.cn/" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/institutions/foshan-university-logo.png' | relative_url }}" alt="Foshan University emblem" width="88" height="88" loading="lazy">
    </a>
    <div class="education-row__content">
      <p><strong>Foshan University</strong><span>Sep. 2019 – Jun. 2023</span></p>
      <p>B.S. in Mathematics and Applied Mathematics (AI Innovation Class), Department of Mathematics and Big Data</p>
      <p>Average Score: 86.8/100 · Rank: 5/72</p>
      <p>Supervisor: Prof. <a href="https://www.researchgate.net/profile/Xianwei-Zheng-2">Xianwei Zheng</a></p>
    </div>
  </div>
</div>

</section>

<section id="honors-awards" class="content-section" markdown="1">

<div class="section-head"><h2>Honors & Awards</h2><span class="section-rule" aria-hidden="true"></span></div>

<ul class="honors-list">
  <li><span>[2023]</span> Outstanding Graduate, Foshan University.</li>
  <li><span>[2023]</span> Recipient of the Foshan Specialty Medical Catheters Innovation and Entrepreneurship Scholarship.</li>
  <li><span>[2021]</span> <strong>National Scholarship for Undergraduates.</strong></li>
  <li><span>[2021]</span> National Second Prize, China Undergraduate Mathematical Contest in Modeling.</li>
  <li><span>[2020]</span> Second Prize, “GBA Cup” Guangdong–Hong Kong–Macao Financial Mathematics Modeling Competition.</li>
</ul>

</section>

<section id="academic-service" class="content-section" markdown="1">

<div class="section-head"><h2>Academic Service</h2><span class="section-rule" aria-hidden="true"></span></div>

<p class="service-role">Journal Reviewer</p>
<ul class="service-list">
  <li><a href="https://ieee-cas.org/publication/tcsvt">IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)</a></li>
  <li><a href="https://www.sciencedirect.com/journal/pattern-recognition">Pattern Recognition (PR)</a></li>
</ul>

</section>
