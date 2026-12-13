<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/profile-refined/header-compact.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile-refined/header.png">
    <source media="(max-width: 600px)" srcset="assets/profile-refined/header-compact-flow.png">
    <img src="assets/profile-refined/header-flow.png" alt="陈嘉伟 · AI Infrastructure。分布式预训练、国产加速器、Infra-Bench。右上是熟睡的橘白小猫。" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#user-content-project-infra-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-refined/card-infra-bench-dark.png"><img src="assets/profile-refined/card-infra-bench.png" width="240" alt="Infra-Bench · 国产 GPU / NPU 训推性能评测，欢迎联系体验"></picture></a>
  <a href="#user-content-project-supertrain"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-refined/card-supertrain-dark.png"><img src="assets/profile-refined/card-supertrain.png" width="240" alt="SuperTrain · 昇腾 A3 SuperPod 预训练，20 节点 160 张 910C，整步 MFU 31.87%（峰值 32.19%）"></picture></a>
  <a href="#user-content-project-flagos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-refined/card-flagos-dark.png"><img src="assets/profile-refined/card-flagos.png" width="240" alt="FlagOS · 沐曦 C550 预训练，MFU 相对同节点数 H100 基线：27B 达 90%+，35B-A3B 达 80%+"></picture></a>
</p>

> **AI Infra / 大模型分布式训练系统 / 显存与负载调度优化 / 国产Infra-bench**
> 
> 🎓 2023-2027 · 北京科技大学 · 信息安全本科 · 雅思6.5(6)  
> 💼 清程极智 AI Infra 实习生 · FlagOS / Hugging Face PEFT 开源贡献者  
> 🖥️ 昇腾 910B3 / 910C · 沐曦 C550 · 真武 810E千卡级 异构算力训推经验；千卡级训练Atlas 900 A3 SuperPoD 超节点实践  
> 🏪 漳州城区 10+ 旺铺、商品房招租（个人房源，非中介）  
> 🛠️ 福建、广东、浙江承接厨房设备与工程承包需求，欢迎微信联系 `_cjwystz`
>
> 个人主页 https://cjwystz.github.io

---

### 🎯 积极寻求机会！！！

> **积极承接大模型训练 / 推理优化与部署外包，欢迎实习、全职与项目合作机会！**

- **外包 / 项目合作**：承接模型部署与迁移、国产 GPU / NPU 适配、多卡 / 多节点训练调优、推理服务优化、显存与通信优化、稳定性排障、性能测试与验收交付。
- **工程优势**：具备国产 GPU / NPU 异构训推实践，熟悉 Megatron-LM、MindSpeed、FlagScale、vLLM、SGLang；有 FlagOS / Hugging Face PEFT 上游贡献，重视正确性、可复现脚本和实际性能结果。
- **出差与交付**：可高频、连续出差，支持异地现场协作；抗压能力强，能适应高强度排障、紧迫工期与项目交付节奏。
- **工作机会**：积极寻求基模、AI Infra 和机器人方向的实习 / 全职机会，重点关注分布式训练、推理系统与性能优化。
- **博士申请**：寻求27fall港硕机会，寻求 2028-2029 Fall 入学的大模型系统方向博士（普博）机会，研究兴趣为分布式训推系统、显存与调度优化、具身智能。
- **合作联系**：欢迎带上具体模型、硬件环境、目标指标和交付时间来聊。微信 `_cjwystz` · 邮箱 [2451427796@qq.com](mailto:2451427796@qq.com) / [cjw_ustb@163.com](mailto:cjw_ustb@163.com)。

---

### 🚀 Selected Projects

- <a name="project-infra-bench"></a>**Infra-Bench · 国产加速器训推性能评测** · 开发中
  - **工作内容** · 为国内外主流模型设计面向国产 GPU / NPU 的长工程infra性能优化任务。
  - **体验与反馈** · 欢迎联系我体验当前版本、试做题目或反馈建议，微信 `_cjwystz`

- <a name="project-supertrain"></a>**SuperTrain · 昇腾超节点 MoE 预训练优化** · 清程极智
  - **模型** · Qwen3-100.226B-a22b（BF16）
  - **平台** · 昇腾 A3 SuperPod，**20 个节点、160 张 910C**
  - **结果** · 完成预训练系统，稳定训练 **200 步**（零 NaN / 零跳步），整步 MFU 由 **28.32%** 提升至 **31.87%**（峰值 **32.19%**）；最终并行配置 TP1 / PP20 / EP4
  - **DeepSeek-V4（284.33B MoE）** · 64 节点 512 die，MFU 由 **25%** 提升至 **30.3%**，稳定训练 200 步并交付

- <a name="project-flagos"></a>**FlagOS · 沐曦 C550 预训练系统优化** · 清程极智
  - **工作内容** · 在沐曦 MetaX C550 上适配并优化 FlagOS 预训练系统，推进 Qwen、DeepSeek、GLM 系列的预训练优化
  - **Qwen3.5-27B-Dense** · 4 节点 C550，训练吞吐由 **51.2** 提升至 **85.9 TFLOP/s/GPU**（MFU **26.8%**），达到同节点数 H100 MFU 的 **90%+**；200 iters 零 NaN / 零跳步
  - **Qwen3.5-35B-A3B** · 8 节点 64 卡 C550，训练吞吐由 **19.2** 提升至 **32.2 TFLOP/s/GPU**（MFU **12%**），达到同节点数 H100 MFU 的 **80%+**；200 iters 零 NaN / 零跳步

- **国产 GPU 推理优化** · FlagOS S2 赛道二队长
  - **模型** · MiniCPM5-2B
  - **指标** · 4K / 16K 吞吐加速比，相对各自平台基线
  - **天数智芯 BI-V150**（round-060）· **2.43× / 4.34×**
  - **沐曦 MetaX C550**（final）· **2.5× / 1.6×**

---

### 💻 Contributions

- **[FlagOS](https://github.com/FlagOpen/FlagScale)**

  **FlagScale / Megatron-FL / TransformerEngine-FL**：沐曦硬件适配、训练框架优化与 Bug 修复<br>
  **TransformerEngine-FL**：MetaX TE 2.13+ 包结构与加载路径适配（[PR #128](https://github.com/flagos-ai/TransformerEngine-FL/pull/128)）<br>
  **FlagScale**：修复 MetaX 参数检查与 Profiler 相关问题（[PR #1296](https://github.com/flagos-ai/FlagScale/pull/1296)）<br>
  **Megatron-LM-FL**：修复 MetaX JIT/Dynamo 显存泄漏问题（[PR #185](https://github.com/flagos-ai/Megatron-LM-FL/pull/185)）<br>
  **Chunk CE**：实现分块词表并行交叉熵，降低训练临时显存开销（[PR #126](https://github.com/flagos-ai/Megatron-LM-FL/pull/126)）<br>
  **TP overlap**：沐曦平台通信与计算重叠的适配及修复（[PR #139](https://github.com/flagos-ai/TransformerEngine-FL/pull/139)）<br>
  **FlagScale 多模态 packing**：实现 **BFD / Next Fit** 装箱算法；支持多模态对齐与独立位置编码（[PR #1308](https://github.com/flagos-ai/FlagScale/pull/1308)）<br>

- **[Hugging Face](https://github.com/huggingface/peft)**

  **PEFT / LoRA-FA**：优化器 `step(closure)` 梯度上下文修复与回归测试（[PR #3966](https://github.com/huggingface/peft/pull/3966)）

- **zkLLM：面向大语言模型的零知识证明系统可视化**

  - 复现 CCS 2024 zkLLM 开源框架，完成框架适配并搭建推理可信审计可视化系统
  - 📜 国家计算机软件著作权：2025SR0617553

---

### 📄 Research & Publication

- **面向 MoE 大模型在线推理的 P/D 与 A/F 联合调优**

  - 🎯 **正在备稿** · **预计 2027 年 1 月投稿**
  - 研究长短上下文、并发批量和专家负载变化时，如何联合配置 Prefill/Decode 与 Attention/FFN 的资源，并协调 KV Cache 交接和专家回传，提升满足首 token 和逐 token 时延目标的有效吞吐。
  - 已在 **沐曦 C550** 上跑通预训练 MoE 的三节点推理原型，验证真实 KV 交接和 Attention/FFN 拆分的输出正确性，并完成固定请求和传输字节数的同轨／分轨对照。

- **SPADA：面向混合注意力多模态大模型训练的形状感知打包与数据分配** `清程极智 × 北京科技大学`

  - 🎯 **ACM ICS 2027（CCF-B）** · **Co-first Author** · Under Review
  - 作者：Zan Zong, Yinxi Zhao, Jiawei Chen（共同一作）, Ziyi Feng, Haoyang Wang, Jidong Zhai
  - 针对混合注意力多模态训练中 token 数相同的 pack 实测耗时仍相差数倍、负载不均衡沿 CP/PP/DP 放大为同步等待的问题，构建非线性成本模型预测打包序列训练耗时，并据此做重打包与数据分配。
  - 在 **64 卡 H20** 集群上完成 Qwen3.5 混合注意力多模态模型预训练，相对基于长度的组包基线取得 **1.39×** 训练加速。

- **自适应时间分段的长视频帧选择（APS）** `浙江大学 × 清华大学 × 北京科技大学`

  - 🎯 **CVPR 2027（CCF-A）** · Co-author · **Under Review** · 📎 [OpenReview](https://openreview.net/forum?id=C3ojLTTB5F)
  - 提出免训练的 Adaptive Partitioning-Based Frame Selection（APS）框架，通过复杂度正则化拟合与动态规划，联合优化时间分段边界及局部模型；结合查询相关性与时间跨度分配帧预算。
  - 在 Video-MME、MLVU 和 LongVideoBench 上评估，验证方法在不同视觉语言模型骨干、模型规模及相似度表征下的有效性与泛化能力。

- **形式化证明引导的多模态几何推理框架** `上海人工智能实验室`

  - 🎯 **TMLR 2027** · Co-author · Under Review · 📎 [arXiv:2601.05073](https://arxiv.org/abs/2601.05073) · [机器之心报道](https://mp.weixin.qq.com/s/XpnngRuhvX1pgOcT63VTFw)
  - 构建 GeoGoal 基准：将形式化证明骨架拆为可自动验证的数值子目标序列，提出 Skeleton Rate 过程级指标。
  - 提出 SGVR 子目标可验证奖励框架，以稠密过程奖励替代结果奖励，GRPO 训练后几何推理 **+9.7%**，泛化至通用数学 **+8.0%**。

- **面向消费级平台的复杂场景生成：基于 RAG 优化的文生图系统** `清华大学 BNRist`

  - 🎯 **WISE 2025 Workshop** · Co-author · ✅ Published · 📎 [GitHub](https://github.com/Dadada66666/T2I)
  - 提出 RAG 前置 Prompt 优化阶段的文生图增强框架：不改T2I 模型、单次迭代，解决小参数 LLM 面对隐式知识的 Prompt 失配问题。
  - 设计 Tavily + BGE-m3 + ChromaDB 混合检索的两阶段 Pipeline，基于ollama + ComfyUI落地，评分较仅 LLM 改写平均提升 **114%**。

---

### 🛠 Skills

| 分类   | 技术栈                                                  |
| ---- | ---------------------------------------------------- |
| 训练系统 | Megatron-LM · MindSpeed · FlagScale · FSDP · PyTorch |
| 推理系统 | vLLM · vLLM-Ascend · SGLang                          |
| 国产 GPU / NPU | 华为昇腾 Ascend 910B3 / 910C · 沐曦 MetaX C550 · 天数智芯 BI-V150 · 阿里真武 810E |
| 超节点平台 | 华为 Atlas 900 A3 SuperPoD（昇腾 910C 超节点） |
| NVIDIA GPU | H20 · A800 · A100 |
| 工具环境 | 性能 Profiler · Docker · AI 编程提效           |

---

### 🏆 Honors & Awards

- 🎓 **紫云基金特等奖学金** · 2025–2026 学年
- 🎓 **人民三等奖学金** · 2024–2025 学年
- 🥇 全国冶金科技大赛 · **全国一等奖**
- 🥈 ASC 国际超级计算机竞赛（ASC Student Supercomputer Challenge）· **全国二等奖**
- 🌍 美国大学生数学建模竞赛（MCM/ICM）· **Honorable Mention**
- 🥉 中国高校计算机大赛 · 网络安全技术挑战赛 · **省级三等奖**

---

### 📫 联系我

- 📮 邮箱：[2451427796@qq.com](mailto:2451427796@qq.com) · [cjw_ustb@163.com](mailto:cjw_ustb@163.com)
- 📱 电话：18659336708
- 🛰️ 微信：_cjwystz
