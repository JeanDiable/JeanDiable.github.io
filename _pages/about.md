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

Hi! I am a Ph.D. student at the Centre for Computational Data Science (CCDS) at Nanyang Technological University (NTU), supervised by [Professor Han Yu](https://sites.google.com/site/hanyushomepage/home) at Trustworthy Federated Ubiquitous Learning Research Lab [(TrustFUL)](https://trustful.federated-learning.org/).

Before joining NTU, I completed my Master's degree in Electronic Information at Department of Computer Science and Engineering of [Shanghai Jiao Tong University](https://en.sjtu.edu.cn/), supervised by [Prof. Hongtao Lu](https://scholar.google.com/citations?user=GtNuBJcAAAAJ) at [BCMI Lab](https://bcmi.sjtu.edu.cn/index.html). I received my bachelor's degree from Shanghai Jiao Tong University in 2022. Previously, I was a visiting student at [LV-Lab](http://lv-nus.org/), ECE, National University of Singapore, supervised by [Prof. Xinchao Wang](https://sites.google.com/site/sitexinchaowang/). Here is my [CV](./Suizhi_Huang_CV_photo.pdf).

My primary areas of research interest include federated learning, computer vision, multi-task learning, generative model and weight space learning. I have published several papers at international conferences and journals with total Google Scholar citations<img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations">.


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Two papers published in **Scientific Reports** in 2026!
- *2026.05*: &nbsp;🎉🎉 Selected as **Gold Reviewer** by ICML 2026!
- *2026.05*: &nbsp;🎉🎉 One paper accepted by **ICML 2026**! See you in Seoul!
- *2026.03*: &nbsp;🎉🎉 One paper accepted by **CVIU**!
- *2025.09*: &nbsp;🎉🎉 Invited talk at [NVIDIA FLARE Day APAC](https://developer.nvidia.com/flare-day-2025), Online, 2025!
- *2025.07*: &nbsp;🎉🎉 One paper accepted by **ACMMM Dataset Track 2025**!
- *2025.06*: &nbsp;🎉🎉 One paper accepted by **ICCV 2025**!
- *2025.05*: &nbsp;🎉🎉 One paper accepted by **ICML 2025**!
- *2025.04*: &nbsp;🎉🎉 One paper selected as **Highlight** for **CVPR 2025**! See you in Nashville!
- *2025.02*: &nbsp;🎉🎉 One paper accepted by **CVPR 2025**!
- *2024.11*: &nbsp;🎉🎉 One paper accepted by **WSDM 2024**!
- *2024.05*: &nbsp;🎉🎉 One paper accepted by **TCSVT 2024**!
- *2024.04*: &nbsp;🎉🎉 One paper accepted by **ICMR 2024**!
- *2024.03*: &nbsp;🎉🎉 One paper accepted by **ICME 2024**!
- *2024.03*: &nbsp;🎉🎉 Three paper has been selected for **Oral** presentation at **ICASSP 2024**！
- *2024.02*: &nbsp;🎉🎉 One paper accepted by **CVPR 2024**! See you in Seattle!
- *2023.12*: &nbsp;🎉🎉 Three paper accepted by **ICASSP 2024**! See you in Seoul!

# 📖 Educations
- *2022.09 - 2025.03*, **Master of Engineering** in Electronic Information, Shanghai Jiao Tong University, China.
- *2024.08 - 2024.11*, **Visiting Student** at LV-Lab, ECE, National University of Singapore, Singapore.
- *2018.09 - 2022.06*, **Bachelor of Arts** in French, **Bachelor of Engineering** in Information Engineering, Shanghai Jiao Tong University, China.

# 📝 Talks
- Invited talk "Embracing Diversity in Federated Learning: A Framework for Hetero-Client Collaboration"  at [NVIDIA FLARE Day APAC](https://developer.nvidia.com/flare-day-2025).

# 💻 Open-source Softwares
- [NVFlare](https://github.com/NVIDIA/NVFlare): NVIDIA Federated Learning Application Runtime Environment, Contributor

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/icml2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[TextResNet: Decoupling and Routing Optimization Signals in Compound AI Systems via Deep Residual Tuning](https://proceedings.mlr.press/v306/huang26aa.html)**

**Suizhi Huang**, Mei Li, Han Yu, Xiaoxiao Li

International Conference on Machine Learning **(ICML) 2026**
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025</div><img src='images/EquiGen.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Few-shot Implicit Function Generation via Equivariance](https://openaccess.thecvf.com/content/CVPR2025/html/Huang_Few-shot_Implicit_Function_Generation_via_Equivariance_CVPR_2025_paper.html)**

**Suizhi Huang**, Xingyi Yang, Hongtao Lu, Xinchao Wang

IEEE/CVF Conference on Computer Vision and Pattern Recognition **(CVPR) 2025 Highlight**<br>
[code](https://github.com/JeanDiable/EquiGen),
[web page](https://jeandiable.github.io/EquiGen/)
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='images/fedhca2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[FedHCA$^2$ : Towards Hetero-Client Federated Multi-Task Learning](https://openaccess.thecvf.com/content/CVPR2024/html/Lu_FedHCA2_Towards_Hetero-Client_Federated_Multi-Task_Learning_CVPR_2024_paper.html)**

Yuxiang Lu$^*$, **Suizhi Huang$^\*$**, Yuwen Yang, Shalayiding Sirejiding, Yue Ding, Hongtao Lu **(co-first author)**

IEEE/CVF Conference on Computer Vision and Pattern Recognition **(CVPR) 2024**
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2024</div><img src='images/yolomed.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[YOLO-MED : Multi-Task Interaction Network for Biomedical Images](https://ieeexplore.ieee.org/abstract/document/10446165/)**

**Suizhi Huang**, Shalayiding Sirejiding, Yuxiang Lu, Yue Ding, Leheng Liu, Hui Zhou, Hongtao Lu

IEEE International Conference on Acoustics, Speech and Signal Processing **(ICASSP) 2024 Oral**
</div>
</div>

- **[New method for hrHPV screening using the DeepHPV model: a multicenter study](https://doi.org/10.1038/s41598-026-83014-3)**

  Zhijun Hu, Ling Ma, **Suizhi Huang**, Jie Zhai, Anyue Wu, Ding Yue, Wen Di, Hongtao Lu, Lihua Qiu

  **Scientific Reports** 2026

- **[Cervi-LLM for real time colposcopy lesion detection and interpretable diagnosis](https://doi.org/10.1038/s41598-026-52432-8)**

  Zhijun Hu, Ling Ma, **Suizhi Huang**, Yingting Wei, Liying Gu, Zubei Hong, Yue Ding, Anyue Wu, Wen Di, Hongtao Lu, Lihua Qiu

  **Scientific Reports** 2026

- **[MORE: Multi-Organ Medical Image REconstruction Dataset](https://doi.org/10.1145/3746027.3758233)**

  Shaokai Wu, Yapan Guo, Yanbiao Ji, Jing Tong, Yuxiang Lu, Mei Li, **Suizhi Huang**, Yue Ding, Hongtao Lu

  ACM International Conference on Multimedia **(ACMMM) 2025 Dataset Track**

- **[BECAME: BayEsian Continual Learning with Adaptive Model MErging](https://proceedings.mlr.press/v267/li25bk.html)**
  
  Mei Li, Yuxiang Lu, Qinyan Dai, **Suizhi Huang**, Yue Ding, Hongtao Lu
  
  International Conference on Machine Learning **(ICML) 2025**

- **[Discretized Gaussian Representation for Tomographic Reconstruction](https://doi.org/10.1109/ICCV51701.2025.02325)**
  
  Shaokai Wu, Yuxiang Lu, Yapan Guo, Wei Ji, **Suizhi Huang**, Fengyu Yang, Shalayiding Sirejiding, Qichen He, Jing Tong, Yanbiao Ji, Yue Ding, Hongtao Lu
  
  International Conference on Computer Vision, **(ICCV) 2025**

- **[HACMatch: Semi-supervised rotation regression with hardness-aware curriculum pseudo labeling](https://www.sciencedirect.com/science/article/abs/pii/S1077314226001098)**

  Mei Li, Huayi Zhou, **Suizhi Huang**, Yuxiang Lu, Yue Ding, Hongtao Lu

  Computer Vision and Image Understanding, **(CVIU) 2026**

- **[Towards personalized federated multi-scenario multi-task recommendation](https://dl.acm.org/doi/abs/10.1145/3701551.3703523)**

  Yue Ding, Yanbiao Ji, Xun Cai, Xin Xin, Yuxiang Lu, **Suizhi Huang**, Chang Liu, Xiaofeng Gao, Tsuyoshi Murata, Hongtao Lu

  Proceedings of the Eighteenth ACM International Conference on Web Search and Data Mining, **(WSDM) 2025**

- **[UNIDEAL: Curriculum Knowledge Distillation Federated Learning](https://ieeexplore.ieee.org/abstract/document/10447769/)**
  
  Yuwen Yang, Chang Liu, Xun Cai, **Suizhi Huang**, Hongtao Lu, Yue Ding
  
  IEEE International Conference on Acoustics, Speech and Signal Processing **(ICASSP) 2024 Oral**

- **[Task Indicating Transformer for Task-conditional Dense Predictions](https://ieeexplore.ieee.org/abstract/document/10445743/)**
  
  Yuxiang Lu, Shalayiding Sirejiding, Bayram Bayramli, **Suizhi Huang**, Yue Ding, Hongtao Lu
  
  IEEE International Conference on Acoustics, Speech and Signal Processing **(ICASSP) 2024 Oral**

- **[BARTENDER: A Simple Baseline Model for Task-level Heterogeneous Federated Learning](https://ieeexplore.ieee.org/abstract/document/10688296/)**
  
  Yuwen Yang, Yuxiang Lu, **Suizhi Huang**, Shalayiding Sirejiding, Chang Liu, Muyang Yi, Zhaozhi Xie, Yue Ding, Hongtao Lu
  
  IEEE International Conference on Multimedia and Expo **(ICME) 2024**

- **[Federated Multi-Task Learning on Non-IID Data Silos: An Experimental Study](https://dl.acm.org/doi/abs/10.1145/3652583.3657999)**
  
  Yuwen Yang, Yuxiang Lu, **Suizhi Huang**, Shalayiding Sirejiding, Hongtao Lu, Yue Ding
  
  ACM SIGMM International Conference on Multimedia Retrieval **(ICMR) 2024**

- **[Adaptive Task-Wise Message Passing for Multi-Task Learning: A Spatial Interaction Perspective](https://ieeexplore.ieee.org/abstract/document/10528326)**
  
  Shalayiding Sirejiding, Bayram Bayramli, Yuxiang Lu, **Suizhi Huang**, Hongtao Lu, Yue Ding
  
  IEEE Transactions on Circuits and Systems for Video Technology **(TCSVT) 2024**

- **[Optimization of convolutional neural networks for background suppression in the PandaX-III experiment](https://iopscience.iop.org/article/10.1088/1361-6471/acfe24)**
  
  Shangning Xia, **Suizhi Huang**, Kexin Xu, Tao Li, Xun Chen, Ke Han, Shaobo Wang
  
  Journal of Physics G: Nuclear and Particle Physics 2023
  

# 📝 ArXiv Preprints
- **[A Comprehensive Survey on Benchmarks an Solutions in Software Engineering of LLM-Empowered Agentic System](https://arxiv.org/abs/2510.09721)**
  
  Jiale Guo$^\*$, **Suizhi Huang$^\*$**, Mei Li$^*$, Dong Huang, Xingsheng Chen, Regina Zhang, Zhijiang Guo, Han Yu, Siu-Ming Yiu, Christian Jensen, Pietro Lio, Kwok-Yan Lam (co-first author)
  
# 🎖 Honors and Awards
- *2026.5* Gold Reviewer Award by ICML 2026
- *2025.12* Outstanding Graduate of Shanghai (top 5% in Shanghai)
- *2024.11* National Scholarship of Graduate (top 1% national-wide)
- *2022-2024* First-Class Master's Academic Scholarship
- *2024.01* Huatai Securities Science and Technology Scholarship
- *2022.06* Outstanding Graduate of SJTU
- *2021.10 & 2019.10* Outstanding Student of SJTU
- *2020 & 2021* SJTU School Scholarship
- *2019* SJTU SPEIT ARDIAN Enterprise Scholarship

# 📚 Services
- *2026* ICML, CVPR, ECCV, AAAI, ICME, ACMMM Reviewer
- *2025* ACMMM, ICME, CVPR, ICCV, IEEE TEC Reviewer
- *2024* NeurIPS, CVPR, ICONIP, ICME, PRML Reviewer
- *2023.09 - 2024.06* TA, Physics, SPEIT, SJTU

# 🔨 Skills
- **Programming Languages**: Python, C/C++
- **Platform**: Linux, Windows, Docker
- **Development**: PyTorch, OpenCV, Git, CUDA
- **English Proficiency**: TOEFL iBT: 111, GRE:330
- **French Proficiency**: DELF B2
- **Document Writing**: LaTeX, Markdown 
