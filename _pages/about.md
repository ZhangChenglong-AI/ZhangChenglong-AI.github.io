---
permalink: /
title: ""
excerpt: ""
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

**I develop scalable and robust learning methods for multi-view, weakly supervised, and high-dimensional data.**

I am currently pursuing the Ph.D. degree under the supervision of Prof. Huaxiong Li and Prof. Xianzhong Zhou in the Department of Control Science and Intelligence Engineering at Nanjing University (NJU), Jiangsu, China.
Before joining NJU, I received the M.S. degree in 2025 from Hangzhou Normal University, Zhejiang, China, supervised by Assoc. Prof. [Bingbing Jiang](https://jiangbingbing-ai.github.io/).
In 2022, I received the B.Sc. degree from China Jiliang University, Zhejiang, China.


To date, I have published more than 10 papers in machine learning and data mining <a href="https://scholar.google.com/citations?user=FecGLOEAAAAJ&hl=zh-CN"><img src="https://img.shields.io/endpoint?logo=Google%20Scholar&amp;url={{ url | url_encode }}&amp;labelColor=f6f6f6&amp;color=9cf&amp;style=flat&amp;label=citations&amp;cacheSeconds=300" alt="Google Scholar citations"></a>,
including NeurIPS, AAAI, IJCAI, ACM MM, TFS, TETCI, PR, Information Fusion, and Information Sciences. My current work includes collaborative research with [Chao Zhang](https://czhangnju.github.io/) on scalable multi-view learning and clustering.

<span class='anchor' id='recent-news'></span>
# 🔥 Recent News

- *Dec. 2026*: My master's thesis received the **Zhejiang Provincial Outstanding Master's Thesis Award (Academic Degree)**. Many thanks to my supervisor, Prof. Bingbing Jiang, for his guidance and support.
- *Dec. 2026*: <button type="button" class="news-papers-toggle" aria-expanded="false" aria-controls="aaai-2027-papers">Three papers</button> have been accepted by AAAI 2027 <span class="news-tag news-tag--ccf">CCF-A</span>.
  <ul id="aaai-2027-papers" class="news-paper-titles" hidden>
    <li>Reliability-Guided Metric Adaptation for Multi-View Density Peak Clustering</li>
    <li>VL2M: Multi-view Multi-label Learning Driven by View-Label Correlations</li>
    <li>Feature-Semantic Topology-Aware Contrastive Learning for Multi-view Clustering</li>
  </ul>
- *Sep. 2026*: One paper, Resolution-Aware Structural Density Peak Clustering, has been accepted by NeurIPS 2026 <span class="news-tag news-tag--ccf">CCF-A</span>.
- *Jul. 2026*: One paper, Multi-view Feature Selection Method with Adaptive Projection Subspace Fusion, has been accepted by Pattern Recognition <span class="news-tag news-tag--sci">SCI Q1</span>.
- *Jun. 2026*: One paper, Dual-Topology Learning with Adaptive Anchors for Multi-View Clustering, has been accepted by IJCAI 2026 <span class="news-tag news-tag--ccf">CCF-B</span>.

<details class="news-more">
  <summary><span class="news-more__closed">More News</span><span class="news-more__open">Hide News</span></summary>

  <ul>
    <li><em>Jan. 2026</em>: One paper, Self-Enhanced Density Clustering for High Dimension and Low Sample Size Data, has been accepted by ACM SIGKDD 2026 <span class="news-tag news-tag--ccf">CCF-A</span>.</li>
    <li><em>Sep. 2025</em>: One paper, Scalable Fuzzy Clustering with Collaborative Structure Learning and Preservation, has been published in IEEE Transactions on Fuzzy Systems <span class="news-tag news-tag--sci">SCI Q1</span>.</li>
    <li><em>Feb. 2025</em>: One paper, Collaborative Similarity Fusion and Consistency Recovery for Incomplete Multi-view Clustering, has been accepted by AAAI 2025 <span class="news-tag news-tag--ccf">CCF-A</span>.</li>
    <li><em>Oct. 2024</em>: One paper, Scalable Multi-view Unsupervised Feature Selection with Structure Learning and Fusion, has been accepted by ACM MM 2024 <span class="news-tag news-tag--ccf">CCF-A</span>.</li>
    <li><em>Aug. 2024</em>: One paper, Efficient Multi-view Unsupervised Feature Selection with Adaptive Structure Learning and Inference, has been accepted by IJCAI 2024 <span class="news-tag news-tag--ccf">CCF-A</span>.</li>
  </ul>

</details>

<span class='anchor' id='research-interests'></span>
# 🔬 Research Interests

- **Multi-view Learning:** Developing scalable fusion and representation methods for heterogeneous and incomplete multi-view data.
- **Feature Selection for High-dimensional Data:** Designing efficient methods that identify informative features while preserving structural and discriminative information.
- **Weakly and Semi-supervised Learning:** Learning robust models from limited, incomplete, or noisy supervision together with abundant unlabeled data.

<span class='anchor' id='educations'></span>
# 📖 Education
<ul class="education-list">
  <li class="education-entry education-entry--nju">
    <img class="education-entry__logo" src="/images/education/nanjing-university.png" alt="Nanjing University emblem">
    <div class="education-entry__content">
      <div class="education-entry__main"><em>2025.09 - Now</em>, <strong>Nanjing University</strong>, Ph.D. Candidate</div>
      <div class="education-entry__detail">Management Science and Engineering, Department of Control Science and Intelligence Engineering</div>
    </div>
  </li>
  <li class="education-entry education-entry--hnu">
    <img class="education-entry__logo" src="/images/education/hangzhou-normal-university.jpg" alt="Hangzhou Normal University emblem">
    <div class="education-entry__content">
      <div class="education-entry__main"><em>2022.09 - 2025.06</em>, <strong>Hangzhou Normal University</strong>, Master</div>
      <div class="education-entry__detail">Computer Science and Technology, School of Information Science and Technology</div>
    </div>
  </li>
  <li class="education-entry education-entry--cjlu">
    <img class="education-entry__logo" src="/images/education/china-jiliang-university.jpg" alt="China Jiliang University emblem">
    <div class="education-entry__content">
      <div class="education-entry__main"><em>2018.09 - 2022.06</em>, <strong>China Jiliang University</strong>, Bachelor</div>
      <div class="education-entry__detail">Information and Computing Science, School of Science</div>
    </div>
  </li>
</ul>

<span class='anchor' id='publications'></span>
<div class="selected-publications-heading">
  <h1>📝 Selected Publications</h1>
  <a class="selected-publications-heading__link" href="/publications/">View all publications <span aria-hidden="true">&rarr;</span></a>
</div>

<h2 class="selected-publications-category"><i class="fas fa-layer-group" aria-hidden="true"></i> Multi-view Clustering</h2>

<div class="selected-paper-feature">
  <div class="selected-paper-feature__visual">
    <a class="selected-paper-feature__poster" href="/files/dota-ijcai2026-poster.pdf" aria-label="Open DOTA IJCAI 2026 poster">
      <span class="selected-paper-feature__badge">IJCAI 2026</span>
      <img src="/images/publications/dota-ijcai2026-poster-preview.jpg" alt="Poster preview for Dual-Topology Learning with Adaptive Anchors">
      <span class="selected-paper-feature__poster-label">Poster</span>
    </a>
  </div>
  <div class="selected-paper-feature__content">
    <p class="selected-paper-feature__title">Dual-Topology Learning with Adaptive Anchors for Multi-View Clustering</p>
    <p class="selected-paper-feature__authors"><strong>Chenglong Zhang</strong>, Chao Zhang, Junhao Zhang, Junyi Guan, Xianzhong Zhou, Bo Wang, Huaxiong Li.</p>
    <p class="selected-paper-feature__venue">The 35th International Joint Conference on Artificial Intelligence (<strong>IJCAI 2026</strong>), August 15&ndash;21, 2026, Bremen, Germany.</p>
    <p class="selected-paper-feature__summary">DOTA jointly optimizes the sample-anchor bipartite graph and the anchor-anchor topology, and uses adaptive view weights to improve scalable multi-view clustering.</p>
    <p class="selected-paper-feature__links selected-paper-feature__links--content">
      <a href="https://github.com/ZhangChenglong-AI/DOTA-IJCAI2026"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
      <span class="selected-paper-feature__link-separator" aria-hidden="true">|</span>
      <a href="/files/dota-ijcai2026-poster.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> Poster</a>
    </p>
  </div>
</div>

<ol class="selected-paper-list" start="2">
  <li>Bingbing Jiang, <strong>Chenglong Zhang</strong>#, Zhongli Wang, Xinyan Liang, Peng Zhou, Liang Du, Qinghua Zhang, Weiping Ding, Yi Liu, et al. Scalable Fuzzy Clustering with Collaborative Structure Learning and Preservation. IEEE Transactions on Fuzzy Systems, vol 33 (9), pp. 3047 - 3060, 2025. <span class="news-tag news-tag--sci">ESI Highly Cited Paper</span></li>
  <li>Bingbing Jiang, <strong>Chenglong Zhang</strong>#, Xinyan Liang#, Peng Zhou, Jie Yang, Xingyu Wu, Junyi Guan, Weiping Ding, Weiguo Sheng. Collaborative Similarity Fusion and Consistency Recovery for Incomplete Multi-view Clustering. The 39th AAAI Conference on Artificial Intelligence (AAAI’25), February 25 - March 4, 2025, Philadelphia, Pennsylvania, USA.</li>
  <li><strong>Chenglong Zhang</strong>, Xinyan Liang, Peng Zhou, Zhaolong Ling, Yingwei Zhang, Xingyu Wu, Weiguo Sheng, Bingbing Jiang. Scalable Multi-view Unsupervised Feature Selection with Structure Learning and Fusion. The 32nd ACM International Conference on Multimedia (MM’24), 28 October - 1 November, 2024, Melbourne, Australia.</li>
  <li><strong>Chenglong Zhang</strong>, Yang Fang, Xinyan Liang, Han Zhang, Peng Zhou, Xingyu Wu, Jie Yang, Bingbing Jiang, Weiguo Sheng. Efficient Multi-view Unsupervised Feature Selection with Adaptive Structure Learning and Inference. The 33rd International Joint Conference on Artificial Intelligence (IJCAI’24), August 3-9, 2024, Jeju, South Korea.</li>
  <li><strong>Chenglong Zhang</strong>*, Xinjie Zhu *, Zidong Wang, Yan Zhong, Weiguo Sheng, Weiping Ding, Bingbing Jiang. Discriminative Multi-View Fusion via Adaptive Regression. IEEE Transactions on Emerging Topics in Computational Intelligence, vol 8 (6), pp. 3821 - 3833, 2024.</li>
</ol>

<p class="selected-publications-note"><strong>Note:</strong> * indicates the co-first authors, # indicates the corresponding authors.</p>


<span class='anchor' id='honors-and-awards'></span>
# 🎖️ Honors and Awards
- Zhejiang Provincial Outstanding Master's Thesis Award (Academic Degree), Dec 2026
- Outstanding Graduate Award of Zhejiang Province, Education Department of Zhejiang Province, Jan 2025
- Outstanding Graduate Award of Hangzhou Normal University, Hangzhou Normal University, Jun 2025
- National Scholarship, Ministry of Education of the People’s Republic of China, Dec 2024
- Outstanding Graduate Award of Zhejiang Province, Education Department of Zhejiang Province, Jan 2022
- Outstanding Graduate Award of China Jiliang University, China Jiliang University, Jun 2022

<span class='anchor' id='professional-services'></span>
# ⏳ Professional Services

#### Program Committee Member (PC)
- The Conference on Neural Information Processing Systems (NeurIPS, 26)
- The AAAI Conference on Artificial Intelligence (AAAI, 26-27)
- The ACM International Conference on Multimedia (ACM MM, 25-26)
- The International Conference on Learning Representations (ICLR, 25-26)
- The International Joint Conference on Neural Networks (IJCNN, 25-26)
- The International Conference on Intelligent Computing (ICIC, 26)

#### Journal Invited Reviewer
- IEEE Transactions on Image Processing (TIP, IEEE)
- IEEE Transactions on Circuits and Systems for Video Technology (TCSVT, IEEE)
- IEEE/CAA Journal of Automatica Sinica (JAS, IEEE)
- Pattern Recognition (PR, Elsevier)
- Neural Networks (NEUNET, Elsevier)
- Applied Soft Computing (ASOC, Elsevier)
- Expert Systems With Applications (ESWA, Elsevier)
- Information Processing and Management (IPM, Elsevier)
- Information Sciences (INS, Elsevier)
- Engineering Applications of Artificial Intelligence (EAAI, Elsevier)
- Neurocomputing (NEUCOM, Elsevier)

#### Teaching Assistant
- 2026.03 - Present: Served as a Teaching Assistant (TA) for the Data Structures course at Nanjing University.

<!-- # 📆 Research Experience

#### Ranking-based Implicit Regularization for One-class collaborative filtering
+ Propose a ranking-based regularizer for one-class collaborative filtering by hypothesizing that users’ preference scores for uninteracted items should not deviate a lot from each other.
+ The research has been accepted by AAAI 2019, TKDE 2021.

#### Advertising Creative Optimization <font size="3">(Alibaba Innovative Research, Alimama Group) </font>
+ Lead and accomplish the research of online advertising creative optimization.
+ Deploy the algorithm in the production environment and increase CTR by 5%.
+ The research has been accepted by AAAI 2021, WWW 2021.

#### Dynamic Negative Sampling for Recommender Systems
+ Propose a dynamic sampler via inverted multi-index. The research has been accepted by WWW 2022.
+ Design an importance resampling based sampler. The research has been accepted by WWW 2022.
+ Propose a Cache-Augmented Inbatch Importance Resampling for training recommender retrievers. The research has been submitted to NeurIPS 2022.

#### Join Order Selection for Database Optimizer <font size="3"> (Huawei Cloud Database Innovation Lab) </font>
+ Lead and accomplish the research of RL-based Join Order Selection.
+ The research has been accepted by KDD 2022. -->
