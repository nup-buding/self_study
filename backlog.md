# Backlog

本文件用于维护未读论文、待复现代码、待补 BibTeX、待验证线索和阶段任务。不要在这里写未经核验的确定结论；没有公开来源的信息标为“待验证”。

更新时间：2026-05-24

## 状态说明

- `TODO`：待处理。
- `READING`：正在读。
- `REPRO`：正在复现。
- `VERIFY`：需要核验来源或信息。
- `DONE`：已完成。
- `DROP`：确认暂不跟进。

## 方向标签

- `CS`：compressed sensing、深度展开网络、CS-MRI、图像压缩感知重建。
- `RESTORE`：图像复原、去噪、去模糊、超分、全色锐化、遥感图像融合。
- `MLLM`：多模态大模型、vision-language model、agent、科研智能体、代码智能体。
- `UAV-SEC`：无人机安全、GNSS spoofing 检测与防御、低慢小管控。
- `AD`：弱监督/少监督异常检测、时序异常检测、视频异常检测。
- `DATA-BENCH`：数据集、benchmark、评测指标、榜单。
- `LEARN`：每日基础学习、数学基础、实验方法、论文写作训练。

## 自动化任务看板

| 状态 | 任务 | 输出位置 | 当前进度 | 下一步 |
| --- | --- | --- | --- | --- |
| ACTIVE | 每日基础学习任务 | `06_meeting_notes/daily_learning/` | 已生成 1 篇：压缩感知基础；自动化已改为前后端基础友好版，并要求生活比方 | 下一轮主题：稀疏表示，必须附生活比方和完整参考答案 |
| TODO | 第一轮论文雷达 | `01_paper_radar/` | 尚未开始 | 覆盖五大方向，每条必须有来源、链接、可信度 |
| TODO | 数据集与 benchmark 清单 | `04_datasets_benchmarks/` | 尚未开始 | 先整理 CS-MRI、遥感融合、视频异常检测、GNSS spoofing 检测 |
| TODO | 轻量级代码复现筛选 | `03_code_reproduction/` | 尚未开始 | 从已核验论文或官方仓库中筛低显存项目 |
| TODO | 周报汇总 | `00_weekly_reports/` | 尚未开始 | 汇总学习任务、论文雷达、复现进展和下周计划 |

## 每日学习主题循环

| 序号 | 状态 | 主题 | 方向关联 | 下一步动作 |
| --- | --- | --- | --- | --- |
| 1 | DONE | 压缩感知基础 | CS、RESTORE、DATA-BENCH | 已生成学习任务，后续复习少测量、稀疏性、重建优化 |
| 2 | NEXT | 稀疏表示 | CS、RESTORE | 下次生成任务时用前后端类比和生活比方讲像素域与变换域稀疏性，并附完整参考答案 |
| 3 | TODO | 凸优化 | CS、RESTORE | 用低门槛例子解释目标函数、约束和最优解 |
| 4 | TODO | 近端梯度法 | CS、RESTORE | 连接 L1 正则和 soft-thresholding |
| 5 | TODO | ISTA/FISTA | CS、RESTORE | 连接传统迭代算法和深度展开网络 |
| 6 | TODO | ADMM | CS、RESTORE | 解释变量拆分和约束一致性 |
| 7 | TODO | Primal-Dual 方法 | CS、RESTORE | 用图像重建中的数据项和正则项解释 |
| 8 | TODO | NESTA | CS | 作为压缩感知重建算法线索，先基础理解 |
| 9 | TODO | Plug-and-Play prior | RESTORE、CS | 连接传统优化与深度去噪器 |
| 10 | TODO | CNN 图像复原 | RESTORE | 连接去噪、去模糊、超分和重建任务 |
| 11 | TODO | Transformer for vision | RESTORE、MLLM | 连接视觉主干和全局建模 |
| 12 | TODO | Mamba/State Space Model | RESTORE、MLLM | 关注长序列、高效视觉建模 |
| 13 | TODO | CS-MRI 基础 | CS、DATA-BENCH | 连接少采样、k-space 和医学图像重建 |
| 14 | TODO | 遥感图像融合 | RESTORE、DATA-BENCH | 连接多源图像、空间/光谱信息互补 |
| 15 | TODO | 全色锐化 | RESTORE、DATA-BENCH | 连接 pan-sharpening 的输入输出和评价指标 |
| 16 | TODO | PSNR/SSIM/LPIPS/SAM/ERGAS/QNR 等评价指标 | DATA-BENCH、RESTORE | 区分像素、结构、感知、光谱和无参考指标 |
| 17 | TODO | PyTorch 训练流程 | RESTORE、MLLM、AD | 形成能读懂训练脚本的最小知识框架 |
| 18 | TODO | 论文实验表格怎么看 | LEARN | 学会读 main table、ablation、complexity 和泛化实验 |
| 19 | TODO | 如何写 related work | LEARN | 学会按问题、方法、差异组织相关工作 |
| 20 | TODO | 如何做 ablation study | LEARN | 学会拆模块、设对照、解释实验结论 |

## 未读论文

| 状态 | 方向 | 标题 | 来源 | 日期 | 链接 | 可信度 | 下一步 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TODO | CS | 待检索：深度展开网络与图像压缩感知重建最新综述/代表作 | 待检索 | 2026-05-24 | 待补 | VERIFY | 从 arXiv、IEEE、CVF、DBLP 开始 |
| TODO | MLLM | 待检索：科研智能体与代码智能体近期论文 | 待检索 | 2026-05-24 | 待补 | VERIFY | 从 arXiv、OpenReview、GitHub、Papers with Code 开始 |
| TODO | UAV-SEC | 待检索：GNSS spoofing 检测与无人机安全防御公开论文 | 待检索 | 2026-05-24 | 待补 | VERIFY | 只整理防御、检测、风险评估与合规管控 |
| TODO | AD | 待检索：弱监督/少监督视频异常检测代表方法与 benchmark | 待检索 | 2026-05-24 | 待补 | VERIFY | 先确认数据集、指标和官方代码 |
| TODO | RESTORE | 待检索：遥感图像融合、全色锐化与图像复原交叉方向 | 待检索 | 2026-05-24 | 待补 | VERIFY | 从 IEEE、Elsevier、Springer、CVF 开始 |

## 待复现实验

| 状态 | 方向 | 项目/论文 | 代码来源 | 数据集 | 目标 | 链接 | 可信度 | 下一步 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TODO | DATA-BENCH | 待选择第一个轻量级复现项目 | 待检索 | 待定 | 优先选择低显存、文档清楚、数据可公开获取的项目 | 待补 | VERIFY | 先完成论文雷达，再筛一个可跑项目 |

## 待补 BibTeX

| 状态 | 标题 | 来源 | 链接 | 说明 |
| --- | --- | --- | --- | --- |
| TODO | 暂无已核验条目 | - | - | 后续只在确认论文元数据后追加 |

## 数据集与 benchmark 线索

| 状态 | 方向 | 名称 | 来源 | 链接 | 可信度 | 下一步 |
| --- | --- | --- | --- | --- | --- | --- |
| TODO | DATA-BENCH | 待整理：CS-MRI、图像复原、遥感融合、视频异常检测、GNSS spoofing 检测相关数据集 | 待检索 | 待补 | VERIFY | 优先找官方主页、论文附录和 Papers with Code |

## 本周初始任务

- TODO：建立第一轮论文雷达文件，覆盖五个方向，每条必须带来源、日期、链接、可信度。
- TODO：确定第一批 10-20 篇待读论文，并把可靠 BibTeX 加入 `bib/references.bib`。
- TODO：从第一批论文中筛 1 个低门槛开源项目进入 `03_code_reproduction/`。
- TODO：整理一次数据集与 benchmark 清单，放入 `04_datasets_benchmarks/`。
- TODO：继续每日基础学习循环，下一次生成“稀疏表示”任务；要求通俗、分步骤、少公式，加入至少 3 个生活比方，并给出练习/自测/课后思考参考答案。

## 每日学习记录

| 日期 | 状态 | 主题 | 文件 | 下一步复习建议 |
| --- | --- | --- | --- | --- |
| 2026-05-24 | DONE | 压缩感知基础 | `06_meeting_notes/daily_learning/2026-05-24-17_learning.md` | 下次复习“稀疏表示”：重点理解像素域与变换域稀疏性的区别 |

## 变更记录

- 2026-05-24：初始化科研资料库 backlog；只创建检索任务，不添加未经核验的论文或代码条目。
- 2026-05-24：生成每日基础学习任务“压缩感知基础”；未新增真实论文引用，未修改 `bib/references.bib`。
- 2026-05-24：根据自动化任务重整 README 和 backlog；新增自动化任务看板、每日学习主题循环与每日学习任务输出约定。
- 2026-05-24：初始化当前目录为 Git 仓库，新增 `.gitignore`，忽略本机缓存、虚拟环境和大体量实验输出。
- 2026-05-24：根据用户反馈，将每日基础学习任务规则调整为“前后端基础友好版”：少公式、多类比、分步骤，并要求练习、自测和课后思考都提供参考答案。
- 2026-05-24：继续根据用户反馈，要求每日基础学习任务加入至少 3 个生活中的通俗比方，并说明每个比方对应的概念部分。
