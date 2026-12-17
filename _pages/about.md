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

<span id="about-me"></span>
# 👤 About Me

I am Weixin Wang, a fourth year Ph.D. candidate in [**Prof. Pan Xu**](https://panxulab.github.io/)’s lab at Duke University. 

My research centers on **Machine Learning**, with a focus on developing computationally efficient and data-efficient algorithms with strong empirical performance and rigorous theoretical guarantees. My core interests span **Reinforcement Learning (RL)** and **Large Language Models (LLMs)**, especially randomized exploration in RL and inference-time scaling of LLMs. I am also interested in *diffusion models, robust RL, and high-dimensional statistics*.

I am fortunate to collaborate with [Yu Yang](https://yangyu0879.github.io/), [Zhishuai Liu](https://zhishuailiu.github.io/) (lab members), [Wei Deng](https://www.weideng.org/), [Andrew Bennett](https://awbennett.net/), [Ruoxi Cheng](https://rosy0912.github.io/) and many other excellent researchers. 

<span id="news"></span>
# 🔥 News 
- *2026.12*: &nbsp;🎉🎉 Our paper **Inference-Time Alignment of Diffusion Models via Trust-Region Iterative Twisted Sequential Monte Carlo** is accepted to **ICLR 2027**!
- *2026.12*: &nbsp;🎉🎉 Our paper **Provable Anytime Ensemble Sampling Algorithms in Nonlinear Contextual Bandits** is accepted to **Transactions on Machine Learning Research (TMLR)**!
- *2026.12*: &nbsp; I attended NeurIPS 2026 at Sydney, Australia!
- *2026.6*: &nbsp; I joined **Morgan Stanley** in New York this summer as a Machine Learning Research Associate mentored by [Andrew Bennett](https://awbennett.net/)!
- *2026.5*: &nbsp;🎉🎉 Our paper **Near-Optimal Reinforcement Learning for Linear Distributionally Robust Markov Decision Processes** is accepted to **Reinforcement Learning Journal (RLJ)** and will be presented at **RLC 2026**!
- *2026.1*: &nbsp;🎉🎉 Our two papers, **Inverse Reinforcement Learning with Dynamic Reward Scaling for LLM Alignment** and **Breaking the Total Variance Barrier: Sharp Sample Complexity for Linear Heteroscedastic Bandits with Fixed Action Set**, are accepted to **ICLR 2026**!
- *2025.12*: &nbsp; I attended NeurIPS 2025 at San Diego!
- *2025.8*: &nbsp; I attended Princeton 2025 Machine Learning Theory Summer School!
- *2025.5*: &nbsp;🎉🎉 Our paper **Sample Complexity of Distributionally Robust Off-Dynamics Reinforcement Learning with Online Interaction** is accepted as [**Poster**](https://icml.cc/virtual/2025/poster/44017) to **ICML 2025**!
- *2024.12*: &nbsp; I attended NeurIPS 2024 at Vancouver, Canada!
- *2024.9*: &nbsp;🎉🎉 Our paper **Randomized Exploration in Cooperative Multi-agent Reinforcement Learning** is accepted as [**Poster**](https://nips.cc/virtual/2024/poster/96449) to **NeurIPS 2024**!
<!-- - *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

<span id="publications"></span>
# 📝 Publications

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div> -->
<!-- <div class='paper-box-text' markdown="1"> -->

- **Decoupled Marginal Sharpening for Training-Free Inference-Time Scaling** [[Paper]](https://arxiv.org/abs/2610.20483)
  
  <p><b>Weixin Wang</b>, Wei Deng, Anderson Schneider, Yuriy Nevmyvaka, Pan Xu, Andrew Bennett</p>

  *Under review.*


- **Inference-Time Alignment of Diffusion Models via Trust-Region Iterative Twisted Sequential Monte Carlo** [[Paper]](https://arxiv.org/abs/2605.25123)
  
  <p><b>Weixin Wang<sup>*</sup></b>, Yu Yang<sup>*</sup>, Wei Deng, Pan Xu</p>

  *In Proc. of the 15th International Conference on Learning Representations (ICLR), California, USA, 2027.*

- **Rethinking Langevin Thompson Sampling from A Stochastic Approximation Perspective** [[Paper]](https://arxiv.org/abs/2510.05023)
  
  <p><b>Weixin Wang<sup>*</sup></b>, Haoyang Zheng<sup>*</sup>, Guang Lin, Wei Deng, Pan Xu</p>

  *NeurIPS 2025 Workshop: Dynamics at the Frontiers of Optimization, Sampling, and Games (DynaFront).*

- **Diffusion Posterior Sampling for Fast Adaptation in Multi-task Nonlinear Contextual Bandits**
  
  <p><b>Weixin Wang<sup>*</sup></b>, Yu Yang<sup>*</sup>, Pan Xu</p>

  *NeurIPS 2026 Workshop on Towards Test-Time Continual Learning Agents (TTCL).*
  
- **Inverse Reinforcement Learning with Dynamic Reward Scaling for LLM Alignment** [[Paper]](https://arxiv.org/abs/2503.18991)
  
  <p>Ruoxi Cheng<sup>*</sup>, Haoxuan Ma<sup>*</sup>, <b>Weixin Wang<sup>*</sup></b>, Ranjie Duan, Jiexi Liu, Xiaoshuang Jia, Simeng Qin, Xiaochun Cao, Yang Liu, Xiaojun Jia</p>

  *In Proc. of the 14th International Conference on Learning Representations (ICLR), Rio de Janeiro, Brazil, 2026.*

- **Provable Anytime Ensemble Sampling Algorithms in Nonlinear Contextual Bandits** [[Paper]](https://arxiv.org/abs/2510.10730)
  
  <p>Jiazheng Sun<sup>*</sup>, <b>Weixin Wang<sup>*</sup></b>, Pan Xu</p>

  *Transactions on Machine Learning Research (TMLR).*

- **Breaking the Total Variance Barrier: Sharp Sample Complexity for Linear Heteroscedastic Bandits with Fixed Action Set**
  
  <p>Heyang Zhao<sup>*</sup>, Tianyuan Jin<sup>*</sup>, <b>Weixin Wang</b>, Vincent Y. F. Tan, Pan Xu, Quanquan Gu</p>

  *In Proc. of the 14th International Conference on Learning Representations (ICLR), Rio de Janeiro, Brazil, 2026.*

- **Near-Optimal Reinforcement Learning for Linear Distributionally Robust Markov Decision Processes** [[Paper]](https://arxiv.org/abs/2409.20521)
  
  <p>Zhishuai Liu<sup>*</sup>, <b>Weixin Wang<sup>*</sup></b>, Pan Xu</p>

  *Reinforcement Learning Journal (RLJ), vol. 7, 2026. Presented at the Third Reinforcement Learning Conference (RLC 2026), Montréal, Canada.*

- **Sample Complexity of Distributionally Robust Off-Dynamics Reinforcement Learning with Online Interaction** [[Paper]](https://openreview.net/pdf?id=pJdMOKqdSV)

  <p>Yiting He<sup>*</sup>, Zhishuai Liu<sup>*</sup>, <b>Weixin Wang</b>, Pan Xu</p>
  
  *In Proc. of the 42nd International Conference on Machine Learning (ICML), Vancouver, Canada, 2025.*

- **Randomized Exploration in Cooperative Multi-Agent Reinforcement Learning** [[Paper]](https://arxiv.org/abs/2404.10728) [[Code]](https://github.com/panxulab/MARL-CoopTS)

  <p>Hao-Lun Hsu<sup>*</sup>, <b>Weixin Wang<sup>*</sup></b>, Miroslav Pajic, Pan Xu</p>
  
  *In Proc. of the 38th Conference on Advances in Neural Information Processing Systems (NeurIPS), Vancouver, Canada, 2024.*



<!-- <span id="honors-and-awards"></span> -->
<!-- # 🎖 Honors and Awards -->
<!-- - *2021.10* -->

<span id="internships"></span>
# 💻 Internships
- *2026.06 - 2026.08*, Machine Learning Research Associate, Morgan Stanley, New York.

<span id="educations"></span>
# 📖 Educations
- *2023.08 - now*, Ph.D., Department of Electrical and Computer Engineering, Duke University. 
- *2019.09 - 2023.06*, B.S., School of the Gifted Young, University of Science and Technology of China.

<!-- <span id="invited-talks"></span> -->
<!-- # 💬 Invited Talks -->
<!-- - *2021.06*, -->

