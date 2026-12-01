---
permalink: /
title: ""
excerpt: ""
lang: zh-CN
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /zh-cn/
---

<span class='anchor' id='about-me'></span>

**欢迎来到李源浚的主页！**

我叫李源浚，目前是山东大学人工智能学院计算机科学与技术专业硕士研究生，导师是[徐志伟老师](https://xuleek.tech/)。我的研究方向包括多智能体强化学习、大语言模型强化学习后训练、自主控制与智能决策、大模型增强的强化学习等。我关注强化学习在复杂协作场景中的高效决策、信用分配与探索问题，并持续参与科研平台和多智能体系统相关项目。

<span class='anchor' id='education'></span>

# 🎓 学历
- *2025.09 - 2028.06*, <img class="edu-logo" src="{{ '/images/sdu-logo.svg' | relative_url }}" alt="山东大学校徽"> [山东大学](https://www.sdu.edu.cn/) 推免硕士，人工智能学院，计算机科学与技术专业，山东济南
- *2021.09 - 2025.06*, <img class="edu-logo" src="{{ '/images/cumt-logo.png' | relative_url }}" alt="中国矿业大学校徽"> [中国矿业大学](https://cumt.edu.cn/) 本科，信息与控制工程学院，人工智能专业，江苏徐州
  - 加权绩点：4.21/5.00；加权成绩：89.37；综合排名：5/106（4.72%）；英语水平：CET-6

<span class='anchor' id='publications'></span>

# 📝 科研成果

### 论文

#### 已录用

- **QLLM: Do We Really Need a Mixing Network for Credit Assignment in Multi-Agent Reinforcement Learning.**<br>
  <span class="paper-meta-highlight"><em>2027 Association for the Advancement of Artificial Intelligence (<strong>AAAI</strong>, CCF-A CORE A*)</em>, 第一作者</span>, <span class="paper-date">2026.03</span><br>
  <span class="paper-authors"><strong><u>Yuanjun Li</u></strong>, Zhouyang Jiang, Bin Zhang, Mingchao Zhang, Junhao Zhao, Zhiwei Xu</span><br>
  **摘要：** 针对多智能体强化学习中传统混合网络需额外训练且可解释性不足的问题，本文提出 QLLM 框架。该框架采用“编码器-评估器”LLM 架构，零样本生成非线性、免训练的信用分配函数（TFCAF），直接替代传统值分解算法中的信用分配网络。SMAC、GRF 等复杂环境实验表明，QLLM 可显著减少可学习参数、加速收敛并提升算法性能，同时具备良好的算法兼容性与语义可解释性。<br>
  [论文链接](https://arxiv.org/abs/2504.12961)

- **From Trajectories to Skills: Temporal Skill Reuse for Efficient Exploration in Cooperative MARL**<br>
  <span class="paper-meta-highlight"><em>2027 Association for the Advancement of Artificial Intelligence (<strong>AAAI</strong>, CCF-A CORE A*)</em>, 共同一作</span>, <span class="paper-date">2026.06</span><br>
  <span class="paper-authors">Kangze He<sup class="equal-contribution" title="共同贡献">*</sup>, <strong><u>Yuanjun Li</u></strong><sup class="equal-contribution" title="共同贡献">*</sup>, Zhihao Chen, Mingchao Zhang, Kun Hu, Dapeng Li, Lingming Zeng, Bin Zhang, Zhiwei Xu, Zhumin Chen</span><br>
  **摘要：** 针对强化学习中的低效探索与长时序决策问题，本文提出 Temporal Skill Reuse 框架。该方法从历史轨迹中挖掘高价值时序片段作为宏动作技能，并基于状态匹配在训练过程中进行复用，以引导策略向高回报行为模式学习。在多智能体环境 SMAC 与单智能体环境 Atari 上的实验表明，该方法可提升探索效率、加速收敛并改善性能。

- **QSIM: Mitigating Overestimation in Multi-Agent Reinforcement Learning via Action Similarity Weighted Q-Learning.**<br>
  <span class="paper-meta-highlight"><em>2026 International Conference on Automated Planning and Scheduling (<strong>ICAPS</strong>, CCF-B CORE A*)</em>, 第一作者</span>, <span class="paper-date">2025.12</span><br>
  <span class="paper-authors"><strong><u>Yuanjun Li</u></strong>, Bin Zhang, Hao Chen, Zhouyang Jiang, Dapeng Li, Zhiwei Xu</span><br>
  **摘要：** 针对多智能体强化学习中的 Q 值高估问题，本文提出 QSIM 框架。该框架构建“近贪婪联合动作空间”，并引入动作相似度度量，通过相似度加权聚合重构 TD Target，以替代传统贝尔曼最优方程中的 max 算子，从而抑制高估误差。SMAC、MPE 等基准实验表明，QSIM 具备较强通用性，可无缝结合多种值分解算法，在有效缓解 Q 值高估的同时显著提升算法收敛速度与性能。<br>
  [论文链接](https://doi.org/10.1609/icaps.v36i1.42882) | [Arxiv链接](https://arxiv.org/abs/2602.22786)

- **LSTM-GAT networks based on ResNet structure for prediction of complex multivariable systems.**<br>
  <span class="paper-meta-highlight"><em>IEEE 36th Chinese Control and Decision Conference (<strong>CCDC</strong>)</em></span>, <span class="paper-role">第四作者</span>, <span class="paper-date">2024.03</span><br>
  <span class="paper-authors">Lixin Han, Ziyu Wang, Jiachen Guo, <strong><u>Yuanjun Li</u></strong>, Huarui Luo, Lin Liu</span><br>
  **摘要：** 针对复杂多变量系统预测问题，本文结合 LSTM 的时序建模能力、GAT 的变量关联建模能力与 ResNet 的残差结构，构建面向复杂系统动态预测的深度网络模型，以提升多变量时序预测的表达能力和稳定性。<br>
  [论文链接](https://ieeexplore.ieee.org/document/10587396)

- **Identification of Nonlinear Multi-Input Multi-Output Systems Based on Maximum Likelihood Principle.**<br>
  <span class="paper-meta-highlight"><em>IEEE 2023 China Automation Congress (<strong>CAC</strong>, CAA-A)</em>, 学生一作</span>, <span class="paper-date">2023.12</span><br>
  <span class="paper-authors">Shijian Dong, <strong><u>Yuanjun Li</u></strong>, Rujin Chen, Yuxiang Ma, Lixin Han, Jun Liu</span><br>
  **摘要：** 针对具有非线性输入的多输入多输出（MIMO）工业系统，本文提出引入自适应遗忘因子的最大似然参数辨识算法。该方法采用块结构描述系统的非线性静态环节与动态环节，实现两类参数的解耦辨识，并据此建立系统模型，为刻画复杂工业过程的输入输出关系提供建模基础。<br>
  [论文链接](https://ieeexplore.ieee.org/document/10450725)

#### 在投

- **Do We Still Need Reinforcement Learning When We Can Read the World Model?**<br>
  <span class="paper-meta-highlight"><em>2027 International Conference on Machine Learning (<strong>ICML</strong>)</em>, 共同一作</span>, <span class="paper-date">2026.11</span><br>
  <span class="paper-authors">Mingchao Zhang<sup class="equal-contribution" title="共同贡献">*</sup>, Miduo Cui<sup class="equal-contribution" title="共同贡献">*</sup>, Kangze He<sup class="equal-contribution" title="共同贡献">*</sup>, <strong><u>Yuanjun Li</u></strong><sup class="equal-contribution" title="共同贡献">*</sup>, Dapeng Li, Ce Zhang, Chuanchen Luo, Xue Yan, Mingzhe Xing, Zhumin Chen, Hangyu Mao, Bin Zhang, Zhiwei Xu</span><br>
  **摘要：** 针对强化学习依赖大量交互经验的问题，本文探索基于可读世界模型的直接策略合成范式。LLM 编程智能体通过读取环境源代码，将环境知识转化为可执行决策规则，并利用在线反馈或离线数据迭代优化策略，无需任务专用的强化学习训练。多个决策基准上的实验表明，该方法以更少经验达到或超过传统强化学习方法的性能，同时产生可解释的决策规则。<br>
  [Arxiv链接](https://arxiv.org/abs/2611.34656)

- **ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows**<br>
  <span class="paper-meta-highlight"><em>2027 International Conference on Learning Representations (<strong>ICLR</strong>, CCF-A CORE A*)</em>, 第一作者</span>, <span class="paper-date">2026.09</span><br>
  <span class="paper-authors"><strong><u>Yuanjun Li</u></strong>, Dapeng Li, Lingming Zeng, Shengtao Zhang, Rong Shen, Mingchao Zhang, Lin Cheng, Yiqun Chen, Xin Xin, Bin Zhang, Zhiwei Xu</span><br>
  **摘要：** 针对大语言模型多智能体系统的强化学习后训练中的角色主导和同角色梯度放大问题，本文提出 ASPECT 框架。该框架通过任务校准与奇异值分解构建共享冻结的 LoRA 低秩基，并为各智能体分配独立核心矩阵，实现参数高效的梯度更新隔离。通过数学与代码任务的跨模型、跨工作流实验表明，ASPECT 仅需传统 LoRA 分配方式不足 10% 的可训练参数，即可取得更高的任务准确率。

- **DUPAR: Dual-Path Conversational Retrieval via Speech Retriever with Cross-Turn Evidence Caching**<br>
  <span class="paper-meta-highlight"><em>2027 International Conference on Acoustics, Speech, and Signal Processing (<strong>ICASSP</strong>, CCF-B CORE B)</em>, 第一作者</span>, <span class="paper-date">2026.09</span><br>
  <span class="paper-authors"><strong><u>Yuanjun Li</u></strong><sup class="equal-contribution" title="共同贡献">*</sup>, Yiwen Liu<sup class="equal-contribution" title="共同贡献">*</sup>, Dapeng Li<sup class="equal-contribution" title="共同贡献">*</sup>, Zhiwei Xu, Bin Zhang, Shengtao Zhang, Rong Shen</span><br>
  **摘要：** 针对传统语音检索中的 ASR 识别错误传播与时延问题，本文提出双路径对话检索框架 DUPAR。该框架通过与文本嵌入对齐的音频编码器直接检索跨轮证据缓存，以音频与转录文本融合的全库检索作为回退，并使用上轮检索结果的邻节点图扩展更新缓存。实验表明，音频编码器可达到接近文本检索的精度，相较 ASR 级联检索实现约 3.75 倍的查询侧加速，并对合成噪声与说话风格变化具有更强的鲁棒性。<br>
  [论文链接](https://arxiv.org/abs/2609.18042)

### 专利
- **针对时变不确定性间歇过程的交叉耦合迭代学习控制方法**<br>
  *发明专利（已授权）*, 2022.12-2023.02<br>
  [专利链接](https://xueshu.baidu.com/usercenter/paper/show?paperid=1t510as0e27d02003w5e04d09g291855&site=xueshu_se)

<span class='anchor' id='projects'></span>

# 💼 项目经历
- <span class="project-heading"><span class="project-heading__title"><strong>山东大学科研匹配平台 | 基于 LLM 与 RAG 架构的高校专家智能匹配系统</strong> <img class="project-logo" src="{{ '/images/山东大学图标.jpg' | relative_url }}" alt="山东大学" width="353" height="117"></span><em class="project-heading__date">2025.12 - 2026.02</em></span>
  爬取并解析高校教师个人主页信息，完成教师科研数据的结构化入库；采用 BGE-M3 模型生成语义 Embedding，结合余弦相似度检索与 Rerank 重排序，实现企业需求与专家画像的精准匹配，并自动生成专家推荐报告与合作建议。

- <span class="project-heading"><span class="project-heading__title"><strong>山东大学科研助手 | 基于 OpenClaw 的多智能体科研协作系统</strong> <img class="project-logo" src="{{ '/images/山东大学图标.jpg' | relative_url }}" alt="山东大学" width="353" height="117"></span><em class="project-heading__date">2026.02 - 2026.05</em></span>
  面向企业、科研院与教师等用户构建 Docker 隔离环境；设计多智能体任务通信机制，打通企业需求提交、专家匹配、教师授权确认与结果返回的闭环流程，并结合私有专家库实现候选专家生成、审核与多轮人机协同交互。

- <span class="project-heading"><span class="project-heading__title"><strong>理想汽车 Multi-Agent 协作平台 | 基于 Agent 的智能业务协作系统</strong> <img class="project-logo" src="{{ '/images/理想汽车图标.jpg' | relative_url }}" alt="理想汽车" width="319" height="106"></span><em class="project-heading__date">2026.06 - 2026.12</em></span>
  用于连接企业数据、知识库与业务工具，通过多个 Agent 协同完成业务问答、数据分析和自动化任务。主要负责 Agent Harness 的历史上下文管理与长期记忆优化，提升 Agent 在长对话中的信息完整性与稳定性。

<span class='anchor' id='awards'></span>

# 🏅 竞赛奖项
- *2026.10* 山东大学学业一等奖学金
- *2026.04* 腾讯开悟智能体决策算法竞赛 国家三等奖
- *2025.09* 山东大学新生入学一等奖学金
- *2025.06* 中国矿业大学优秀毕业生
- *2024.12* 中国矿业大学校级优秀学生（一等奖学金）
- *2024.07* 全国大学生电子设计竞赛 二等奖（省级）
- *2024.06* 江苏省五一数学建模竞赛 二等奖
- *2023.12* 中国矿业大学校级优秀学生（一等奖学金）
- *2022.12* 中国矿业大学校级优秀班干部（一等奖学金）
- *2022.11* 国际大学生物理竞赛 铜奖（国际级）
- *2022.11* 江苏省普通高校高等数学竞赛 二等奖（省级）
- *2022.10* 中国矿业大学“高等数学学习之星”（高数成绩全校排名1/4725）

<span class='anchor' id='student-service'></span>

# 💻 学生工作
- *2022.09 - 2025.06*, 班级学习委员，组织考试前的辅导活动，分享笔记以及解题方法，为班级营造良好的学习氛围。
- *2021.09 - 2022.09*, 班级班长，策划和组织班级活动，在学院官网发布新闻稿，代表班级参加各种会议。
