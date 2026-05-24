# 科研资料库与自动化工作台

这是一个长期科研资料库，也作为自动化任务的工作台使用。它用于系统跟踪与整理进入干红平老师组内科研前后需要积累的基础知识、论文、代码、数据集、benchmark、会议/期刊动态和研究想法。

当前最重要的使用方式有两类：

1. 每日基础学习：生成 30-45 分钟可完成的低年级科研入门任务，按固定主题循环推进。
2. 科研资料积累：做论文雷达、精读笔记、代码复现、数据集与 benchmark 整理、周报和研究想法沉淀。

## 研究方向

当前重点方向：

1. 深度展开网络、压缩感知、图像压缩感知重建、CS-MRI、图像复原、全色锐化、遥感图像融合。
2. 多模态大模型、视觉语言模型、智能体、科研智能体、代码智能体。
3. 无人机安全、导航诱骗、GNSS spoofing 检测与防御、低慢小无人机安全管控。
4. 弱监督/少监督异常检测、时序异常检测、视频异常检测。
5. 与以上方向相关的开源代码、数据集、benchmark、会议/期刊动态。

建议长期主线：

> 面向无人端边缘设备的安全高效视觉智能：小模型压缩、鲁棒感知与智能体部署。

这条主线可以把“低算力部署、多模态/智能体、安全感知、无人端场景”串起来；具体任务仍按每次科研目标调整。

## 自动化任务总览

自动化任务默认先读取 `README.md`、`AGENTS.md`、`backlog.md` 和 `bib/references.bib`，再按任务类型输出文件并更新 `backlog.md`。

| 任务类型 | 主要输出目录 | 主要用途 | 结束时必须做 |
| --- | --- | --- | --- |
| 每日基础学习任务 | `06_meeting_notes/daily_learning/` | 每次生成一个 30-45 分钟可完成的基础学习任务 | 更新 `backlog.md` 的每日学习记录 |
| 论文雷达 | `01_paper_radar/` | 扫描新论文、综述、会议动态和方向线索 | 记录来源、可信度、下一步动作 |
| 精读笔记 | `02_deep_reading_notes/` | 对单篇论文做结构化阅读 | 若 BibTeX 已核验，可加入 `bib/references.bib` |
| 代码复现 | `03_code_reproduction/` | 记录环境、命令、结果和失败原因 | 把复现状态同步到 `backlog.md` |
| 数据集与 benchmark | `04_datasets_benchmarks/` | 整理数据、指标、榜单和实验协议 | 标注官方来源与检索日期 |
| 周报与会议记录 | `00_weekly_reports/`、`06_meeting_notes/` | 汇总进展、问题和下周计划 | 把未完成事项回填到 `backlog.md` |

### 每日基础学习任务规则

每日基础学习任务面向刚开始科研的学生，目标是把数学基础、重建任务、视觉模型和实验方法拆成可以当天完成的小块。

- 文件保存到 `06_meeting_notes/daily_learning/YYYY-MM-DD-hh_learning.md`。
- 文件名使用任务实际运行时的本地时间；同一小时已有同名文件时，更新原文件。
- 主题按已有 `*_learning.md` 文件数量循环选择，不从第 1 个主题重复开始。
- 每个任务必须包含：今日主题、为什么重要、15 分钟概念解释、15 分钟公式/代码/图示理解、10 分钟小练习、3 个自测问题、1 个和干老师组方向相关的连接点。
- 默认不修改 `bib/references.bib`；除非新增并核验了真实论文 BibTeX。

每日学习主题循环如下：

1. 压缩感知基础
2. 稀疏表示
3. 凸优化
4. 近端梯度法
5. ISTA/FISTA
6. ADMM
7. Primal-Dual 方法
8. NESTA
9. Plug-and-Play prior
10. CNN 图像复原
11. Transformer for vision
12. Mamba/State Space Model
13. CS-MRI 基础
14. 遥感图像融合
15. 全色锐化
16. PSNR/SSIM/LPIPS/SAM/ERGAS/QNR 等评价指标
17. PyTorch 训练流程
18. 论文实验表格怎么看
19. 如何写 related work
20. 如何做 ablation study

## 目录结构

```text
学习课题/
├── README.md
├── AGENTS.md
├── 00_weekly_reports/
├── 01_paper_radar/
├── 02_deep_reading_notes/
├── 03_code_reproduction/
├── 04_datasets_benchmarks/
├── 05_research_ideas/
├── 06_meeting_notes/
│   └── daily_learning/
├── bib/
│   └── references.bib
└── backlog.md
```

各目录用途：

- `00_weekly_reports/`：周报、阶段总结、下周计划。
- `01_paper_radar/`：新论文扫描、会议/期刊动态、方向趋势。
- `02_deep_reading_notes/`：单篇论文精读笔记。
- `03_code_reproduction/`：开源代码复现、环境配置、实验日志。
- `04_datasets_benchmarks/`：数据集、benchmark、评价指标、榜单记录。
- `05_research_ideas/`：研究问题、创新点、实验设想、投稿路线。
- `06_meeting_notes/`：组会纪要、导师交流、问题清单。
- `06_meeting_notes/daily_learning/`：每日基础学习任务，文件名格式为 `YYYY-MM-DD-hh_learning.md`。
- `bib/references.bib`：已核验的 BibTeX 条目。
- `backlog.md`：自动化任务看板、未读论文、待复现代码、待补 BibTeX、待验证线索和每日学习记录。

## 资料来源

优先使用：

- 论文与会议：arXiv、OpenReview、CVF、AAAI、IEEE、ACM、Springer、Elsevier、DBLP。
- 元数据：Semantic Scholar、OpenAlex、DBLP。
- 代码与模型：Papers with Code、GitHub、Hugging Face、作者主页、课题组主页。
- 数据集与 benchmark：官方项目页、论文附录、Papers with Code、Hugging Face Datasets、竞赛或 benchmark 官方页。

不使用盗版论文站点。没有公开来源的信息不能写成确定结论。

## 输出格式

### 论文雷达条目

```markdown
## 论文标题

- 类型：论文
- 方向标签：
- 来源：
- 日期：
- 检索日期：
- 链接：
- 可信度：
- 作者与机构：
- 代码：
- 数据集 / benchmark：
- 核心问题：
- 方法概括：
- 主要结果：
- 与本课题关系：
- 下一步动作：
```

### 精读笔记

```markdown
# 论文标题

## 1. 基本信息

- 标题：
- 作者：
- 机构：
- 会议/期刊/arXiv：
- 年份：
- 链接：
- 代码：
- 数据集：
- 可信度：

## 2. 这篇论文解决什么问题

## 3. 方法结构

## 4. 实验设置

## 5. 关键结果

## 6. 可以借鉴的点

## 7. 局限与疑问

## 8. 与干红平老师方向的关系

## 9. 后续行动
```

### 代码复现记录

```markdown
# 项目/论文名称

## 1. 来源

- 论文链接：
- 代码链接：
- 数据链接：
- 检索日期：
- 可信度：

## 2. 环境

- 操作系统：
- Python / CUDA / PyTorch：
- 关键依赖：

## 3. 复现目标

## 4. 运行步骤

## 5. 结果记录

## 6. 问题与修复

## 7. 是否值得继续
```

### 每日基础学习任务

```markdown
# 每日基础学习任务：主题名

- 生成时间：
- 预计用时：
- 今日主题：
- 本次性质：

## 1. 为什么这个知识点对我的科研方向重要

## 2. 15 分钟概念解释

## 3. 15 分钟公式、代码、图示理解

## 4. 10 分钟小练习

## 5. 3 个自测问题

## 6. 和干老师组方向相关的连接点
```

## 安全边界

无人机安全、导航诱骗、GNSS spoofing、漏洞挖掘相关内容只做公开论文、防御方法、风险评估、检测与合规管控总结。不输出攻击实施步骤、绕过步骤、可操作入侵流程或危险代码。

## 维护规则

每次任务结束后都要检查：

- `backlog.md` 是否需要新增、关闭或更新条目；
- `bib/references.bib` 是否有已核验 BibTeX 可追加；
- 输出中的论文、链接、代码、指标是否有可追溯来源、日期和可信度；
- 如果只是每日基础学习任务，没有新增真实论文引用，则不要修改 `bib/references.bib`；
- 若自动化任务只产生学习任务，也要在 `backlog.md` 留下本次主题和下一步复习建议。
