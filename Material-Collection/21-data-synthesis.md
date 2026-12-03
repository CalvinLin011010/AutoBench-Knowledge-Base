# 21. Data & Environment Synthesis

See [Material-Collection/README.md](./README.md) for inclusion criteria and submission guidelines.

## Entries

| # | Benchmark / Work | Paper | Tech Blog | X / Social | Hugging Face | GitHub | Contributor | Notes |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| 1 | CoworkEnv: Synthesizing Training Environments for Long-Horizon Cowork Agents | https://arxiv.org/abs/2610.24960 | https://mp.weixin.qq.com/s/eUUznQFbKlY883gPy9aNng?scene=1 | - | - | https://github.com/HKUST-KnowComp/CoworkEnv | 周雷竣 | 群内前期分享汇总 |
| 2 | 什么是好的数据 Taste? (Allen @ DatumWell) | - | - | https://x.com/allen_datumwell/status/2123813175644782633 | - | - | 周雷竣 | 群内前期分享汇总 |
| 3 | Agent 环境合成收敛为 Recipe + Runtime 环境合成讨论 | - | https://xhslink.cn/o/1NiK7fJbNnM | - | - | - | 周雷竣 | 群内前期分享汇总（该小红书短链当前返回 HTTP 404，原文暂不可在线访问） |
| 4 | SWE-Gym: Training Software Engineering Agents and Verifiers with SWE-Gym | https://arxiv.org/abs/2412.21139 | - | - | https://huggingface.co/SWE-Gym | https://github.com/SWE-Gym/SWE-Gym | 周雷竣 | 群内前期分享汇总（ICML 2025） |
| 5 | EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training (Microsoft AgentOpt) | https://arxiv.org/abs/2611.41901 | https://microsoft.github.io/EnvOpt/ / https://www.xiaohongshu.com/explore/6b0fd7c50000000020037a40 | - | https://huggingface.co/papers/2611.41901 | https://github.com/microsoft/EnvOpt | 周雷竣 | 群内前期分享汇总（围绕可追踪目标与探针闭环合成可执行训练环境） |
| 6 | Self-Instruct: Aligning Language Models with Self-Generated Instructions | https://arxiv.org/abs/2212.10560 | - | - | - | https://github.com/yizhongw/self-instruct | 林润 | ACL 2023；华盛顿大学、Allen Institute for AI 等团队的代表性指令合成方法，也是 Alpaca 的直接方法基础。从 175 条人工种子自举生成指令及输入输出，结合去重与启发式过滤；模型生成答案仍需独立核验。 |
| 7 | WizardLM: Empowering Large Pre-trained Language Models to Follow Complex Instructions | https://arxiv.org/abs/2304.12244 | - | - | - | https://github.com/nlpxucan/WizardLM | 林润 | ICLR 2024；微软 WizardLM 模型团队提出 Evol-Instruct，通过增加约束、深化推理和广度扩展迭代合成复杂指令，并过滤失败演化；是指令演化路线的代表工作，生成后的真实难度与可解性仍需核验。 |
| 8 | Textbooks Are All You Need | https://arxiv.org/abs/2306.11644 | https://www.microsoft.com/en-us/research/publication/textbooks-are-all-you-need/ | - | https://huggingface.co/microsoft/phi-1 | - | 林润 | Microsoft Research 的 phi-1 模型技术论文，代表高质量合成数据驱动小模型训练的路线。结合筛选后的代码语料与 GPT-3.5 合成教材、练习，并分析测试污染；完整训练语料未开放。 |
| 9 | Toolformer: Language Models Can Teach Themselves to Use Tools | https://arxiv.org/abs/2302.04761 | - | - | - | - | 林润 | NeurIPS 2023；Meta AI 的代表性自监督工具学习方法。以少量示例生成候选 API 调用，执行后依据语言模型预测损失改善筛选训练数据；可借鉴执行与效用过滤，但该信号不等同于长程 Agent 任务成功。 |
| 10 | OpenMathInstruct-2: Accelerating AI for Math with Massive Open-Source Instruction Data | https://arxiv.org/abs/2410.01560 | - | - | https://huggingface.co/datasets/nvidia/OpenMathInstruct-2 | https://github.com/NVIDIA/NeMo-Skills | 林润 | NVIDIA 模型团队的大规模数学合成工作；使用 Llama 3.1 405B 扩增 GSM8K/MATH 解答与新题，发布约 14M 样本及生成流程，结合多数投票、质量过滤与污染检查。投票共识仍需与独立真值区分。 |
