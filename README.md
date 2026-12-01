# ICDE 2024–2026 研究方向与趋势汇报

**摘要**　本文比较 ICDE 2024、2025 和 2026 三届共 937 篇 Research Track 论文。图数据、数据挖掘与机器学习、数据库系统每年均位列主要研究方向前三，居首方向依次为数据挖掘与机器学习、图数据和数据库系统。跨方向主题中，大语言模型、检索、索引和查询优化的篇数及占比均较 2024 年增加。代表性工作显示，自然语言查询研究从示例选择延伸到执行反馈、消歧和推理调度，向量检索从并行搜索与分布适应延伸到持续更新、存储布局及与 SQL 的协同。存储与流式系统进一步关注压实、状态迁移及多设备协作。大语言模型的用途由生成与匹配延伸至证据组织、结果验证和系统级推理调度。

**关键词**　ICDE、研究趋势、数据库系统、图数据、大语言模型、向量检索、查询优化

## 1 研究范围与统计口径

汇报以 Research Track 的 937 篇正式出版论文为范围。2024、2025、2026 年分别为 **376、300、261 篇**，占比分母均为当年 Research 论文数。本文按 DOI 复算并核对分类数据、原有统计、三份年度汇报与 Research BibTeX。2024 至 2026 年，年度论文总量减少 115 篇，降幅为 30.6%，因此以下比较同时保留绝对篇数与占比。 [BibTeX 核对报告](bib_audit_report.md) · [原有统计报告](research_trends.md) · [统计数据](../data/processed/statistics.json)

研究方向采用原有的单选分类。专题采用可重叠标签，同一 DOI 对同一标签计一次。方向表展示已有明确方向的记录，留在全年分母中的未分配记录分别为 29、22、26 篇。标签基于题名和摘要的规则匹配，涉及应用背景、讨论对象或主要方法的论文都可能命中。占比变化使用未四舍五入的比例计算，再保留一位小数。 [分类规则](../scripts/classify_papers.py) · [逐篇分类数据](../data/classified/papers_final.jsonl)

## 2 研究方向分布与年度重心

表中每个年度单元格表示论文篇数及其占当年 Research 的比例。

| 研究方向 | 2024 | 2025 | 2026 | 三年合计 | 2024→2026（百分点） |
| --- | ---: | ---: | ---: | ---: | ---: |
| 图数据 | 76（20.2%） | 76（25.3%） | 53（20.3%） | 205 | +0.1 |
| 数据挖掘与机器学习 | 96（25.5%） | 53（17.7%） | 39（14.9%） | 188 | -10.6 |
| 数据库系统 | 58（15.4%） | 50（16.7%） | 54（20.7%） | 162 | +5.3 |
| 时空数据 | 27（7.2%） | 25（8.3%） | 17（6.5%） | 69 | -0.7 |
| 数据安全与隐私 | 23（6.1%） | 23（7.7%） | 18（6.9%） | 64 | +0.8 |
| 存储与索引 | 27（7.2%） | 10（3.3%） | 15（5.7%） | 52 | -1.4 |
| 时间序列 | 7（1.9%） | 13（4.3%） | 9（3.4%） | 29 | +1.6 |
| 大模型与 AI 系统 | 1（0.3%） | 10（3.3%） | 12（4.6%） | 23 | +4.3 |
| 数据质量与集成 | 11（2.9%） | 6（2.0%） | 5（1.9%） | 22 | -1.0 |
| 分布式系统 | 8（2.1%） | 5（1.7%） | 7（2.7%） | 20 | +0.6 |
| 多模态数据 | 12（3.2%） | 3（1.0%） | 2（0.8%） | 17 | -2.4 |
| 向量数据库 | 1（0.3%） | 4（1.3%） | 4（1.5%） | 9 | +1.3 |

图数据三年累计 **205 篇**，其次是数据挖掘与机器学习 **188 篇**、数据库系统 **162 篇**。三类合计占比从 2024 年的 61.2% 降到 2025 年的 59.7% 和 2026 年的 55.9%。

- **2024 年，数据挖掘与机器学习居首。** 该方向为 96 篇，占 25.5%，图数据和数据库系统分别占 20.2% 和 15.4%。
- **2025 年，图数据居首。** 图数据两年均为 76 篇，在当年总量减少的情况下，占比从 20.2% 升至 25.3%。同期数据挖掘与机器学习降至 53 篇，占 17.7%。
- **2026 年，数据库系统居首。** 数据库系统从上一年的 50 篇增至 54 篇，占比升到 20.7%，以 1 篇领先图数据。与 2024 年比，其篇数由 58 篇降至 54 篇，占比提高 5.3 个百分点。图数据的首末占比分别为 20.2% 和 20.3%，2025 年为三年中的占比高点。

前三以外，数据安全与隐私的占比在 6.1%–7.7% 之间。时间序列在 2025 年达到 13 篇、4.3%，2026 年回落至 9 篇、3.4%，仍高于 2024 年的 1.9%。存储与索引的篇数和占比均在 2025 年下降、2026 年部分回升。向量数据库的主要分类由 2024 年的 1 篇增至 2025 年的 4 篇，2026 年仍为 4 篇。它的交叉应用可结合向量检索和近邻搜索标签观察。 [统计数据](../data/processed/statistics.json)

## 3 跨方向专题的增减

下表选取能说明重心变化的专题，另列“近似近邻搜索或向量检索”的 DOI 并集。该并集内的重复命中只计算一次。

| 专题 | 2024 | 2025 | 2026 | 三年合计 | 2024→2026（百分点） |
| --- | ---: | ---: | ---: | ---: | ---: |
| LLM | 6（1.6%） | 22（7.3%） | 39（14.9%） | 67 | +13.3 |
| 检索 | 13（3.5%） | 20（6.7%） | 26（10.0%） | 59 | +6.5 |
| RAG | 1（0.3%） | 9（3.0%） | 11（4.2%） | 21 | +3.9 |
| Text-to-SQL | 2（0.5%） | 3（1.0%） | 11（4.2%） | 16 | +3.7 |
| 索引 | 31（8.2%） | 30（10.0%） | 37（14.2%） | 98 | +5.9 |
| 查询优化 | 10（2.7%） | 11（3.7%） | 21（8.0%） | 42 | +5.4 |
| 查询执行 | 25（6.6%） | 32（10.7%） | 32（12.3%） | 89 | +5.6 |
| 压缩 | 15（4.0%） | 17（5.7%） | 23（8.8%） | 55 | +4.8 |
| ANN 或向量检索（去重） | 8（2.1%） | 10（3.3%） | 15（5.7%） | 33 | +3.6 |
| 图学习 | 38（10.1%） | 26（8.7%） | 11（4.2%） | 75 | -5.9 |
| 图查询 | 23（6.1%） | 13（4.3%） | 19（7.3%） | 55 | +1.2 |
| 图聚类与社区发现 | 11（2.9%） | 13（4.3%） | 12（4.6%） | 36 | +1.7 |
| 推荐系统 | 21（5.6%） | 10（3.3%） | 7（2.7%） | 38 | -2.9 |
| 隐私保护 | 30（8.0%） | 30（10.0%） | 23（8.8%） | 83 | +0.8 |
| 时间序列 | 16（4.3%） | 20（6.7%） | 17（6.5%） | 53 | +2.3 |
| 多模态 | 11（2.9%） | 11（3.7%） | 11（4.2%） | 33 | +1.3 |

**大语言模型与检索同时扩展。** LLM 标签从 6 篇增至 39 篇，占比提高 13.3 个百分点。2026 年这 39 篇中，11 篇的主要方向为大模型与 AI 系统，7 篇归为数据库系统。检索从 13 篇增至 26 篇，RAG 从 1 篇增至 11 篇，Text-to-SQL 从 2 篇增至 11 篇。增长分布在生成式数据接口、检索流程和模型服务等不同任务。 [统计数据](../data/processed/statistics.json)

**系统专题的覆盖扩大。** 索引从 31 篇增至 37 篇，查询优化从 10 篇增至 21 篇。查询执行在 2025 和 2026 年均为 32 篇，占比随分母缩小由 10.7% 升到 12.3%。近似近邻搜索或向量检索的论文由 8 篇增至 15 篇，在 2026 年约占 5.7%，覆盖关系引擎、索引结构及跨库检索。 [统计数据](../data/processed/statistics.json) · [逐篇分类数据](../data/classified/papers_final.jsonl)

**图、推荐与多模态专题各有变化。** 图学习由 38 篇降至 11 篇，图查询由 23 篇降至 13 篇后回升至 19 篇，其占比在 2026 年达到三年最高的 7.3%。图聚类与社区发现分别为 11、13、12 篇，占比逐年提高。推荐系统标签由 21 篇降至 7 篇。多模态标签三年均为 11 篇，占比随会议规模变化由 2.9% 升至 4.2%，而多模态数据作为主要方向的篇数由 12 篇降到 2 篇。两项数据反映了技术在不同研究方向中的分布。 [统计数据](../data/processed/statistics.json)

## 4 主要技术路线的演进

### 4.1 查询优化与执行引擎

查询优化可以复用计划、硬件运行指标和既有负载信息。2024 年，Zibo Liang 等提出 DACE，利用执行计划的树结构训练可迁移的代价估计器。2025 年，Jack Pearce 等根据运行期硬件指标识别不利的数据特征，在同一张表的不同部分动态切换算子实现。2026 年，Pengfei Zheng 等提出 TemplateQO，按连接模板组织重复查询，让同组查询复用候选计划，再以轻量微调适应负载变化。三项工作分别处理跨库估计、运行时调整和重复规划的成本。 ［[1](https://doi.org/10.1109/icde60146.2024.00374)、[2](https://doi.org/10.1109/icde65448.2025.00216)、[3](https://doi.org/10.1109/icde65706.2026.00061)］

执行层逐步扩大联合优化的范围。2024 年，Benjamin Wagner 等的 Incremental Fusion 用共同的底层算子构件支持向量化解释及编译执行，允许引擎运行时切换。2025 年，Qingfeng Pan 等的 Craftsman 把机器学习推理流水线经算子融合转成纯 SQL。2026 年，Chaemin Lim 等在 FaScalSQL 中让 CPU 预过滤超显存数据、由 GPU 按需取回，Lixi Zhou 等则在 CactusDB 中用统一中间表示共同优化关系运算和模型推理。启动时间、数据拷贝以及关系算子与模型之间的执行顺序，成为能够共同调节的成本。 ［[4](https://doi.org/10.1109/icde60146.2024.00042)、[5](https://doi.org/10.1109/icde65448.2025.00254)、[6](https://doi.org/10.1109/icde65706.2026.00009)、[7](https://doi.org/10.1109/icde65706.2026.00167)］

### 4.2 向量索引、近邻检索与关系查询

2024 年，Hiroyuki Ootomo 等提出 CAGRA，为 GPU 重新设计近邻图构建和遍历，分别评估建图、单查询延迟和批量吞吐。2025 年，Hongya Wang 等提出 Local Scaling Graph，为连接稀少的节点补边以改善访问长尾，Jiarui Luo 等按标签频率调整图索引，减少过滤后候选稀少造成的召回下降。同类实验由给定召回下的速度比较，扩展到数据分布和过滤条件对候选空间的影响。 ［[8](https://doi.org/10.1109/icde60146.2024.00323)、[9](https://doi.org/10.1109/icde65448.2025.00032)、[10](https://doi.org/10.1109/icde65448.2025.00272)］

2026 年，Huijun Jin 等以 PRO-HNSW 修复频繁删除后的断连，Huiling Li 等在 BAMG 中按存储块组织图连接和访问顺序，Hyunjoon Kim 等的 Exqutor 则在向量相似检索与关系算子混合时估计结果规模。近邻图的维护成本、磁盘读取和混合查询的中间结果规模开始直接进入系统设计。2024 至 2026 年的近似近邻搜索或向量检索标签并集由 8 篇增至 15 篇，可作为技术覆盖范围扩大的旁证。 ［[11](https://doi.org/10.1109/icde65706.2026.00037)、[12](https://doi.org/10.1109/icde65706.2026.00252)、[13](https://doi.org/10.1109/icde65706.2026.00013)］

### 4.3 键值存储、数据布局与压实

连续写入的键值库可通过压实归并有序段，却要承担额外读写和后台任务调度。2024 年，Yi Wang 等提出 LeaderKV，分离键值，并组合精确和近似的学习型索引以减少访问数据。2025 年，Fuheng Zhao 等的 Autumn 按数据规模调整 LSM 相邻层的容量比例及合并优先级，以控制点查和范围读开销。2026 年，Shubham Kaushik 等的 RangeReduce 利用范围查询已读取并归并到内存的数据推进压实，Zhining Cao 等的 CSD-CoKV 则把部分压实下推到计算存储设备。比较的对象由记录定位与层级布局，延伸到后台整理在何时执行、在哪一侧执行以及能否复用前台已完成的工作。 ［[14](https://doi.org/10.1109/icde60146.2024.00010)、[15](https://doi.org/10.1109/icde65448.2025.00212)、[16](https://doi.org/10.1109/icde65706.2026.00194)、[17](https://doi.org/10.1109/icde65706.2026.00016)］

### 4.4 图表示、结构查询与并行图计算

动态图研究需要在更新到达后迅速恢复可用状态。2024 年，Yuanyuan Xu 等的 TimeSGN 分别处理时间戳和边属性，以线性状态更新追踪节点变化。2025 年，Chengying Huan 等的 TeMatch 将时间顺序校验放到匹配枚举过程中，提前剪去不可能成立的候选。2026 年，Peiqi Yuan 等的 ShareFlow 为同时执行的连续子图查询共享候选及搜索路径。这里的状态复用有两条路线，一条重用历史表示，另一条重用可由多个查询共同维护的匹配候选。 ［[18](https://doi.org/10.1109/icde60146.2024.00255)、[19](https://doi.org/10.1109/icde65448.2025.00082)、[20](https://doi.org/10.1109/icde65706.2026.00204)］

图规模继续扩大时，跨设备通信和统一评测变得更具体。2026 年，Chen Zhao 等的 HistCore 利用核心结构的局部性，减少 GPU 核分解中的全局同步，Guofan Yu 等的 SNI-GNN 以智能网卡更新缓存中的远程嵌入，减轻训练等待。同年 Xiangju Zhu 等构建 BEACON，用核实过的真实子图计数和相同运行环境比较传统算法和学习方法。对应三年统计，图学习标签减少，图查询在 2025 年回落后于 2026 年恢复，图数据的主要分类仍维持较高占比。 ［[21](https://doi.org/10.1109/icde65706.2026.00207)、[22](https://doi.org/10.1109/icde65706.2026.00139)、[23](https://doi.org/10.1109/icde65706.2026.00200)］

### 4.5 时序表示、时空预测与异常修复

2024 年，Ching Chang 等提出 TimeDRL，分开学习时间戳级和序列级表示，以适配预测与分类。2025 年，Aoyu Liu 等的 CrossST 建立共享模式库，使已有城市的周期与空间规律能够用于新地区。2026 年，Rui An 等提出 Damba-ST，将状态空间拆成跨域共享和城市特有部分，再用适配器对齐域间差异。所选工作从序列内部依赖建模延伸到跨区域迁移。 ［[24](https://doi.org/10.1109/icde60146.2024.00054)、[25](https://doi.org/10.1109/icde65448.2025.00220)、[26](https://doi.org/10.1109/icde65706.2026.00105)］

输入质量也逐步进入评测。2025 年，Hermann Stolte 等的 SOUND 将采样不规则、观测稀疏和数值不确定性纳入约束检查，发现错误后还能逐层定位原因。2026 年，Chenyang Li 等的 EDITOR 由异常窗口进一步定位误差点、片段及跨变量异常，并在修复时维持时间与变量关系。预测或修复方案的对照因而需要交代缺失方式、评测区域和训练样本覆盖。 ［[27](https://doi.org/10.1109/icde65448.2025.00018)、[28](https://doi.org/10.1109/icde65706.2026.00249)］

### 4.6 数据发现、质量约束与下游分析

数据湖中的表格发现涉及候选范围、语义匹配和结果可用性。2024 年，Grace Fan 等的 Gen-T 用实例相似度找候选表，再通过并、外连接等操作重建所需信息。2025 年，Aamod Khatiwada 等的 TabSketchFM 用数据草图预训练表表示，分别寻找可并、可连接或有包含关系的表。2026 年，Duo Yang 等的 RODEO 用图神经网络表示列类型和列间关系的约束，将表列标注转为语义匹配。随任务从找表延伸到标注，模型还需处理候选关系本身是否成立。 ［[29](https://doi.org/10.1109/icde60146.2024.00272)、[30](https://doi.org/10.1109/icde65448.2025.00118)、[31](https://doi.org/10.1109/icde65706.2026.00171)］

清洗研究将错误定位与下游效果联系起来。2024 年，Jianbin Qin 等的 BClean 从属性依赖和相似性构建可编辑的贝叶斯网络。2025 年，Yangyang Wu 等的 ZeroEC 从相似元组和经人工修正的代表记录归纳纠错规则。2026 年，Wei Ni 等的 TORepair 在保留数据保真度约束的同时，利用下游模型的梯度优化修复策略。相应评测可以分别考察依赖或规则准确性、修复后的记录质量，以及修复后的下游表现。 ［[32](https://doi.org/10.1109/icde60146.2024.00263)、[33](https://doi.org/10.1109/icde65448.2025.00221)、[34](https://doi.org/10.1109/icde65706.2026.00198)］

### 4.7 多模态检索、视频分析与查询接口

2024 年，Mengzhao Wang 等的 MUST 把不同模态的信息融合用于检索指定类型的目标。2025 年，Tianxiong Zhong 等的 QaVA 在索引阶段准备通用视频信息，再按查询训练适配器。2026 年，Shengze Shi 等的 MM2SQL 要求由图像中的实体、上下文和数据库模式共同决定 SQL。这些系统分别优化了跨模态候选搜索、视频片段选择和具有视觉证据的查询生成。 ［[35](https://doi.org/10.1109/icde60146.2024.00361)、[36](https://doi.org/10.1109/icde65448.2025.00071)、[37](https://doi.org/10.1109/icde65706.2026.00235)］

### 4.8 流式处理、分布式事务与状态管理

流式系统的瓶颈往往在输入偏斜和状态搬迁时显现。2024 年，George Siachamis 等的 CheckMate 发现均匀与偏斜负载可以使不同检查点协议占优。2025 年，Yunfan Qing 等的 DRRS 把扩缩容中的记录重路由与状态迁移细分，以缩短停顿。2026 年，Sijie Wu 等的 Astraea 在微批归约前依据键的频率分配分区，Nils L. Schubert 等的 NebulaStream 则用感知数据顺序的执行模型、任务窃取和运行时缓存适配受限设备上的多查询。研究由协议间的吞吐比较进一步细化到负载突变时迁移哪些记录、移动多少状态和怎样复用计算。 ［[38](https://doi.org/10.1109/icde60146.2024.00309)、[39](https://doi.org/10.1109/icde65448.2025.00286)、[40](https://doi.org/10.1109/icde65706.2026.00091)、[41](https://doi.org/10.1109/icde65706.2026.00127)］

事务与共识研究从多个层次缩短协调路径。2024 年，Qiushi Zheng 等的 Lion 预先将经常共同访问的分区副本放近。2025 年，Teias Mane 等的 Hamava 允许各地域集群独立选择共识机制并在线重配置副本。2026 年，Hanzheng Lyu 等的 Hydra 按交易访问对象划分并行共识实例，Junru Li 等的 SwitchΔ 则通过可编程交换机处理在途元数据的可见性。评价这些方法需要区分副本放置、提交排序和元数据维护的成本，并纳入负载偏斜和节点故障条件。 ［[42](https://doi.org/10.1109/icde60146.2024.00161)、[43](https://doi.org/10.1109/icde65448.2025.00154)、[44](https://doi.org/10.1109/icde65706.2026.00193)、[45](https://doi.org/10.1109/icde65706.2026.00031)］

### 4.9 隐私保护与可验证计算

2024 年，Shang Liu 等的 CARGO 用秘密共享和分布式加噪完成图三角形计数。2025 年，Shuai Huang 等的 FedRoad 让各方保留私有交通观测，借助安全多方计算与联邦索引求路网最短路径。2026 年，Qiyao Luo 等的 SLOOP 将安全排序移到一次性预处理，降低后续符合条件的查询的在线成本，Hao Wu 等的 ZKGraph 通过分解图算子降低查询正确性的证明开销。这些工作在不同信任设置下，分别处理统计误差、跨方通信、在线计算与验证成本。 ［[46](https://doi.org/10.1109/icde60146.2024.00136)、[47](https://doi.org/10.1109/icde65448.2025.00170)、[48](https://doi.org/10.1109/icde65706.2026.00035)、[49](https://doi.org/10.1109/icde65706.2026.00041)］

### 4.10 系统基准与实验可比性

2024 年，Qiang Huang 等的 BenchTemp 将时序图模型放到统一的数据处理、预测任务和归纳设置下评估。2025 年，Chao Zhang 等的 CloudyBench 以峰谷负载和资源竞争测试云数据库的弹性、复制滞后与故障切换。2026 年，Pei Mu 等分别测量计划重排和基数修正对 PostgreSQL、DuckDB 自适应查询处理的作用，发现两类引擎的收益来源不同。这些基准分别关注实验设置一致性、运行条件覆盖和性能归因。遇到跨论文比较时，应明确系统、数据与运行环境是否可比。 ［[50](https://doi.org/10.1109/icde60146.2024.00310)、[51](https://doi.org/10.1109/icde65448.2025.00191)、[52](https://doi.org/10.1109/icde65706.2026.00257)］

## 5 大语言模型在 ICDE 中的角色变化

三届 Research 中，命中 LLM 标签的论文分别为 6、22、39 篇，占比为 1.6%、7.3%、14.9%。在这些条目中，主要方向归为“大模型与 AI 系统”的分别为 1、10、11 篇，归为“数据库系统”的分别为 0、1、7 篇。下表统计同一篇论文同时命中 LLM 和相应标签的次数，同篇可出现在多行，比例分母为当年命中 LLM 标签的论文数。计数基于题名和摘要，用来观察主题交叉。 [统计数据](../data/processed/statistics.json) · [逐篇分类数据](../data/classified/papers_final.jsonl)

| 与 LLM 同时命中的标签 | 2024（6 篇） | 2025（22 篇） | 2026（39 篇） |
| --- | ---: | ---: | ---: |
| Text-to-SQL | 1（16.7%） | 2（9.1%） | 8（20.5%） |
| RAG | 0（0.0%） | 7（31.8%） | 8（20.5%） |
| 检索 | 1（16.7%） | 8（36.4%） | 9（23.1%） |
| 基准评测 | 2（33.3%） | 6（27.3%） | 17（43.6%） |
| 模型训练 | 2（33.3%） | 3（13.6%） | 2（5.1%） |
| 推理服务 | 0（0.0%） | 0（0.0%） | 5（12.8%） |

### 5.1 从提示设计到查询生成与验证

2024 年，Tonghui Ren 等的 PURPLE 按问题所需的逻辑算子挑选提示示例，体现了用结构信息引导 SQL 生成的做法。2025 年，Yuankai Fan 等的 CycleSQL 把候选查询的执行结果转成解释，用反馈检验语句与问题的一致性，Meng Zhang 等的 CLEAR 则在执行前通过用户澄清歧义。2026 年，Zhao Tan 等的 LEAF-SQL 用多层骨架和候选搜索组织复杂逻辑，Mohammadhossein Malekpour 等的 SQLMorph 借助受控查询修改与结果集级指标区分完全错误与部分正确的输出。这条路线把关注点扩展到意图澄清、结构搜索、执行反馈和更细粒度的评估。 ［[53](https://doi.org/10.1109/icde60146.2024.00009)、[54](https://doi.org/10.1109/icde65448.2025.00010)、[55](https://doi.org/10.1109/icde65448.2025.00247)、[56](https://doi.org/10.1109/icde65706.2026.00181)、[57](https://doi.org/10.1109/icde65706.2026.00196)］

训练数据与模型能力也是可以单独调整的因素。2026 年，Qifeng Cai 等的 Text2SQL-Flow 扩增具有不同结构的自然语言与 SQL 配对，并验证语句可执行性和语义对应。Thanh Dat Hoang 等的 FINER-SQL 给小语言模型提供算子级的部分奖励和经过验证的推理轨迹，引导模型学习尚未完全正确的候选语句。两项工作分别从数据供给和训练反馈改善生成。 ［[58](https://doi.org/10.1109/icde65706.2026.00267)、[59](https://doi.org/10.1109/icde65706.2026.00183)］

### 5.2 从补充上下文到组织证据与预算

2025 年，Jintao Zhang 等的 SAGE 用语义切分和动态选择缓解上下文不足或过量，Wenlong Wu 等的 MultiRAG 用图关系与置信度处理跨来源证据的矛盾。2026 年，Yaodong Su 等的 Clue-RAG 连接文本块、知识单元和实体，并由查询驱动迭代检索，Ziting Wang 等的 CARROT 则在预算限制下选择证据及排列顺序。Qili Zhang 等提出 XRAG，将检索前、检索、检索后和生成拆成可比较的组件。这些工作分别比较如何保留来源间关系、选择多少材料，以及哪个阶段对最终答案影响较大。 ［[60](https://doi.org/10.1109/icde65448.2025.00108)、[61](https://doi.org/10.1109/icde65448.2025.00230)、[62](https://doi.org/10.1109/icde65706.2026.00179)、[63](https://doi.org/10.1109/icde65706.2026.00162)、[64](https://doi.org/10.1109/icde65706.2026.00201)］

### 5.3 实体匹配、表格分析与知识图谱

2024 年，Meihao Fan 等的 BATCHER 对实体匹配的示例和待匹配记录分批，减少重复提示，Bowen Zheng 等的 LC-Rec 则让语言模型利用物品的协同语义做推荐。2025 年，Yiming Lin 等的 ZENDB 利用版式相近文档的分层结构执行临时 SQL 查询，Wei Ni 等的 ZeroED 只在代表性表格样本上调用模型生成错误线索及标签，再交由分类器完成全表检测。2026 年，Yang Liu 等的 SPARQ 按表格问题选择推理算子，并用验证器决定是否回退，Frédéric Ieng 等的 OMNIA 将语言模型用于检查知识图谱补全候选。这些应用把模型输出接入不同的数据操作。表格检测需要将少量模型标注扩展到全表，问答和知识图谱补全则需要验证候选答案或关系。 ［[65](https://doi.org/10.1109/icde60146.2024.00284)、[66](https://doi.org/10.1109/icde60146.2024.00118)、[67](https://doi.org/10.1109/icde65448.2025.00183)、[68](https://doi.org/10.1109/icde65448.2025.00234)、[69](https://doi.org/10.1109/icde65706.2026.00199)、[70](https://doi.org/10.1109/icde65706.2026.00261)］

### 5.4 从调用模型到管理推理工作负载

2025 年，Xiaolei Chen 等的 EPAS 将在线日志中的语言模型调用与任务调度解耦，以异步处理减少等待。2026 年，You Peng 等的 HEXGEN-FLOW 为多阶段 Text-to-SQL 请求在异构 GPU 集群中安排任务和队列优先级，Kun-Woo Shin 等的 MatKV 将经常检索的文档预计算为键值向量并从闪存载入复用，Liang Wang 等的 EC-RAG 则根据问题难度和保留的证据信息量在边缘小模型与云端大模型间路由。推理因此也成为数据系统需要管理的工作负载，相关评测覆盖答案质量、调用次数、吞吐、尾延迟和存储访问。 ［[71](https://doi.org/10.1109/icde65448.2025.00300)、[72](https://doi.org/10.1109/icde65706.2026.00134)、[73](https://doi.org/10.1109/icde65706.2026.00071)、[74](https://doi.org/10.1109/icde65706.2026.00082)］

与 2024 年的局部提示或推荐任务相比，2026 年的代表论文覆盖了查询生成、检索、结果验证和推理执行多个环节。同时命中 LLM 与“基准评测”的论文由 2 篇增至 17 篇，出现了专门比较检索组件、SQL 输出、可部署模型及执行开销的评测。结合各项实验所用的数据和硬件条件，才能判断系统组件带来的收益。 [逐篇分类数据](../data/classified/papers_final.jsonl)

## 6 总结

数据库系统在 ICDE Research 论文中的占比上升，图数据持续保持高比重，数据挖掘与机器学习从 2024 年的首位回落。索引、检索和查询优化在主方向之外也有覆盖。各年论文总量不同，年度排名、领域占比与绝对篇数需要一起阅读。

技术路线的变化集中在三个方面。查询、索引和存储的工作越来越细致地衡量构建、更新和执行阶段的成本。图与时空工作进一步关注动态数据、跨区域泛化和统一评测。大语言模型在数据管理中同时承担生成与判断任务，也成为需要组织证据、调度资源和核验结果的系统工作负载。这些判断依据三届 Research 的标签统计和代表论文，适合说明 ICDE 样本中的研究重心。

## 年度汇报

论文目录 [ICDE 2024](2024.md) · [ICDE 2025](2025.md) · [ICDE 2026](2026.md)

- [ICDE 2024 Research 论文整理汇报](ICDE_2024_文献整理汇报.md)
- [ICDE 2025 Research 论文整理汇报](ICDE_2025_文献整理汇报.md)
- [ICDE 2026 Research 论文整理汇报](ICDE_2026_文献整理汇报.md)

## 参考文献

1. Zibo Liang, Xu Chen, Yuyang Xia, et al. [DACE: A Database-Agnostic Cost Estimator](https://doi.org/10.1109/icde60146.2024.00374). ICDE 2024.
2. Jack Pearce, Hubert Mohr-Daurat, Holger Pirk. [White-Box Micro-Adaptive Query Processing](https://doi.org/10.1109/icde65448.2025.00216). ICDE 2025.
3. Pengfei Zheng, Guoneng Li, Ling Xu, et al. [TemplateQO: Template-Aware and Scalable Query Optimization with Data-Efficient Learning](https://doi.org/10.1109/icde65706.2026.00061). ICDE 2026.
4. Benjamin Wagner, André Kohn, Peter Boncz, et al. [Incremental Fusion: Unifying Compiled and Vectorized Query Execution](https://doi.org/10.1109/icde60146.2024.00042). ICDE 2024.
5. Qingfeng Pan, Jiahe Zhi, Chenyang Zhang, et al. [Machine Learning Inference Pipeline Execution Using Pure SQL Based on Operator Fusion](https://doi.org/10.1109/icde65448.2025.00254). ICDE 2025.
6. Chaemin Lim, Suhyun Lee, Jinwoo Choi, et al. [FaScalSQL: A Fast and Scalable GPU-Accelerated SQL Query Engine for Out-of-Memory Tables](https://doi.org/10.1109/icde65706.2026.00009). ICDE 2026.
7. Lixi Zhou, Kanchan Chowdhury, Lulu Xie, et al. [CactusDB: Unlock Co-Optimization Opportunities for SQL Queries and AI/ML Model Inferences](https://doi.org/10.1109/icde65706.2026.00167). ICDE 2026.
8. Hiroyuki Ootomo, Akira Naruse, Corey Nolet, et al. [CAGRA: Highly Parallel Graph Construction and Approximate Nearest Neighbor Search for GPUs](https://doi.org/10.1109/icde60146.2024.00323). ICDE 2024.
9. Hongya Wang, Wenlong Wu, Cong Luo, et al. [Boosting Accuracy and Efficiency for Vector Retrieval with Local Scaling Graph](https://doi.org/10.1109/icde65448.2025.00032). ICDE 2025.
10. Jiarui Luo, Miao Qiao, Chaoji Zuo, et al. [Tag-Filtered Approximate Nearest Neighbor Search](https://doi.org/10.1109/icde65448.2025.00272). ICDE 2025.
11. Huijun Jin, Jieun Lee, Shengmin Piao, et al. [PRO-HNSW: Proactive Repair and Optimization for High-Performance Dynamic HNSW Indexes](https://doi.org/10.1109/icde65706.2026.00037). ICDE 2026.
12. Huiling Li, Xin Huang, Byron Choi, et al. [BAMG: A Block-Aware Monotonic Graph Index for Disk-Based Approximate Nearest Neighbor Search](https://doi.org/10.1109/icde65706.2026.00252). ICDE 2026.
13. Hyunjoon Kim, Chaerim Lim, Hyeonjun An, et al. [Exqutor: Extended Query Optimizer for Vector-Augmented Analytical Queries](https://doi.org/10.1109/icde65706.2026.00013). ICDE 2026.
14. Yi Wang, Jianan Yuan, Shangyu Wu, et al. [LeaderKV: Improving Read Performance of KV Stores via Learned Index and Decoupled KV Table](https://doi.org/10.1109/icde60146.2024.00010). ICDE 2024.
15. Fuheng Zhao, Zach Miller, Leron Reznikov, et al. [Autumn: A Scalable Read Optimized LSM-Tree Based Key-Value Stores with Fast Point and Range Reads](https://doi.org/10.1109/icde65448.2025.00212). ICDE 2025.
16. Shubham Kaushik, Manos Athanassoulis, Subhadeep Sarkar. [Rangereduce: Query-Driven LSM Compactions](https://doi.org/10.1109/icde65706.2026.00194). ICDE 2026.
17. Zhining Cao, Kai Zhang, Jinrun Yang, et al. [CSD-CoKV: Host-CSD Collaborative Offloading for High-Performance LSM-Tree Based KV Stores](https://doi.org/10.1109/icde65706.2026.00016). ICDE 2026.
18. Yuanyuan Xu, Wenjie Zhang, Ying Zhang, et al. [TimeSGN: Scalable and Effective Temporal Graph Neural Network](https://doi.org/10.1109/icde60146.2024.00255). ICDE 2024.
19. Chengying Huan, Heng Zhang, Yongchao Liu, et al. [TeMatch: A Fast Temporal Subgraph Matching Framework with Temporal-Aware Subgraph Matching Algorithms](https://doi.org/10.1109/icde65448.2025.00082). ICDE 2025.
20. Peiqi Yuan, Zhaohang Feng, Ruiqi Xu, et al. [ShareFlow: An Efficient Framework for Multi-Query Continuous Subgraph Matching](https://doi.org/10.1109/icde65706.2026.00204). ICDE 2026.
21. Chen Zhao, Guojia Wan, Ting Yu, et al. [HistCore: Scalable k-Core Decomposition on GPUs with Locality-Aware Computation](https://doi.org/10.1109/icde65706.2026.00207). ICDE 2026.
22. Guofan Yu, Sitian Chen, Zhenheng Tang, et al. [SNI-GNN: SmartNIC-Assisted Full-Graph GNN Training with In-Network Embedding Prediction](https://doi.org/10.1109/icde65706.2026.00139). ICDE 2026.
23. Xiangju Zhu, Mohammad Matin Najafi, Chrysanthi Kosyfaki, et al. [\[Experiment, Analysis, and Benchmark\] BEACON: A Benchmark for Efficient and Accurate Counting of Subgraphs](https://doi.org/10.1109/icde65706.2026.00200). ICDE 2026.
24. Ching Chang, Chiao-Tung Chan, Wei-Yao Wang, et al. [TimeDRL: Disentangled Representation Learning for Multivariate Time-Series](https://doi.org/10.1109/icde60146.2024.00054). ICDE 2024.
25. Aoyu Liu, Yaying Zhang. [CrossST: An Efficient Pre-Training Framework for Cross-District Pattern Generalization in Urban Spatio-Temporal Forecasting](https://doi.org/10.1109/icde65448.2025.00220). ICDE 2025.
26. Rui An, Yifeng Zhang, Ziran Liang, et al. [Damba-ST: Domain-Adaptive Mamba for Efficient Urban Spatio-Temporal Prediction](https://doi.org/10.1109/icde65706.2026.00105). ICDE 2026.
27. Hermann Stolte, Iftach Sadeh, Elisa Pueschel, et al. [SOUND: Sanity Checking of Pipelines for Uncertain and Sparse Data Series](https://doi.org/10.1109/icde65448.2025.00018). ICDE 2025.
28. Chenyang Li, Chaohong Ma, Xiaohui Yu, et al. [Editor: Multi-Resolution Cleaning of Multivariate Time Series Via Detect-Localize-Repair](https://doi.org/10.1109/icde65706.2026.00249). ICDE 2026.
29. Grace Fan, Roee Shraga, Renée J. Miller. [Gen-T: Table Reclamation in Data Lakes](https://doi.org/10.1109/icde60146.2024.00272). ICDE 2024.
30. Aamod Khatiwada, Harsha Kokel, Ibrahim Abdelaziz, et al. [TabSketchFM: Sketch-Based Tabular Representation Learning for Data Discovery Over Data Lakes](https://doi.org/10.1109/icde65448.2025.00118). ICDE 2025.
31. Duo Yang, Ioannis Dasoulas, Anastasia Dimou. [Label-Constrained Column Annotation with Language Models and Graph Neural Networks](https://doi.org/10.1109/icde65706.2026.00171). ICDE 2026.
32. Jianbin Qin, Sifan Huang, Yaoshu Wang, et al. [BClean: A Bayesian Data Cleaning System](https://doi.org/10.1109/icde60146.2024.00263). ICDE 2024.
33. Yangyang Wu, Chen Yang, Mengying Zhu, et al. [A Zero-Training Error Correction System with Large Language Models](https://doi.org/10.1109/icde65448.2025.00221). ICDE 2025.
34. Wei Ni, Xiaoye Miao, Xiangyu Zhao, et al. [TORepair: Diffusion-Based Task-Oriented Error Repair Via Differentiable Bi-Level Optimization](https://doi.org/10.1109/icde65706.2026.00198). ICDE 2026.
35. Mengzhao Wang, Xiangyu Ke, Xiaoliang Xu, et al. [MUST: An Effective and Scalable Framework for Multimodal Search of Target Modality](https://doi.org/10.1109/icde60146.2024.00361). ICDE 2024.
36. Tianxiong Zhong, Zhiwei Zhang, Yihang Fu, et al. [QaVA: Query-Aware Video Analysis Framework Based on Data Access Pattern](https://doi.org/10.1109/icde65448.2025.00071). ICDE 2025.
37. Shengze Shi, Tao Ren, Li Qi, et al. [MM2SQL: A Benchmark and Method for Visually-Grounded SQL Generation](https://doi.org/10.1109/icde65706.2026.00235). ICDE 2026.
38. George Siachamis, Kyriakos Psarakis, Marios Fragkoulis, et al. [CheckMate: Evaluating Checkpointing Protocols for Streaming Dataflows](https://doi.org/10.1109/icde60146.2024.00309). ICDE 2024.
39. Yunfan Qing, Wenli Zheng. [Towards Fine-Grained Scalability for Stateful Stream Processing Systems](https://doi.org/10.1109/icde65448.2025.00286). ICDE 2025.
40. Sijie Wu, Hanhua Chen, Hai Jin, et al. [Astraea: Efficient Pipelined Micro-Batch Stream Processing with Non-Hash Differentiated Partitioning](https://doi.org/10.1109/icde65706.2026.00091). ICDE 2026.
41. Nils L. Schubert, Lukas Schwerdtfeger, Sara Schnaterbeck, et al. [NebulaStream: An Adaptive and Efficient Multi-Query Stream Processing Engine](https://doi.org/10.1109/icde65706.2026.00127). ICDE 2026.
42. Qiushi Zheng, Zhanhao Zhao, Wei Lu, et al. [Lion: Minimizing Distributed Transactions Through Adaptive Replica Provision](https://doi.org/10.1109/icde60146.2024.00161). ICDE 2024.
43. Teias Mane, Xiao Li, Mohammad Sadoghi, et al. [Hamava: Fault-tolerant Reconfigurable Geo-Replication on Heterogeneous Clusters](https://doi.org/10.1109/icde65448.2025.00154). ICDE 2025.
44. Hanzheng Lyu, Shaokang Xie, Jianyu Niu, et al. [Hydra: Breaking the Global Ordering Barrier in Multi-BFT Consensus](https://doi.org/10.1109/icde65706.2026.00193). ICDE 2026.
45. Junru Li, Qing Wang, Zhe Yang, et al. [SwitchΔ: Asynchronous Metadata Updating for Distributed Storage with in-Network Data Visibility](https://doi.org/10.1109/icde65706.2026.00031). ICDE 2026.
46. Shang Liu, Yang Cao, Takao Murakami, et al. [CARGO: Crypto-Assisted Differentially Private Triangle Counting Without Trusted Servers](https://doi.org/10.1109/icde60146.2024.00136). ICDE 2024.
47. Shuai Huang, Guoliang Li, Wei Zhou. [FedRoad: Secure and Efficient Road Network Queries over Traffic Data Federation](https://doi.org/10.1109/icde65448.2025.00170). ICDE 2025.
48. Qiyao Luo, Yilei Wang, Wei Dong, et al. [Secure Query Processing with Linear Online Cost](https://doi.org/10.1109/icde65706.2026.00035). ICDE 2026.
49. Hao Wu, Changzheng Wei, Yanhao Wang, et al. [Zero-Knowledge Verifiable Graph Query Evaluation via Expansion-Centric Operator Decomposition](https://doi.org/10.1109/icde65706.2026.00041). ICDE 2026.
50. Qiang Huang, Xin Wang, Susie Xi Rao, et al. [Benchtemp: A General Benchmark for Evaluating Temporal Graph Neural Networks](https://doi.org/10.1109/icde60146.2024.00310). ICDE 2024.
51. Chao Zhang, Guoliang Li, Leyao Liu, et al. [CloudyBench: A Testbed for A Comprehensive Evaluation of Cloud-Native Databases](https://doi.org/10.1109/icde65448.2025.00191). ICDE 2025.
52. Pei Mu, Anderson Chaves Carniel, Antonio Barbalace, et al. [\[Experiment, Analysis, and Benchmark\] Systematic Evaluation of Plan-Based Adaptive Query Processing](https://doi.org/10.1109/icde65706.2026.00257). ICDE 2026.
53. Tonghui Ren, Yuankai Fan, Zhenying He, et al. [PURPLE: Making a Large Language Model a Better SQL Writer](https://doi.org/10.1109/icde60146.2024.00009). ICDE 2024.
54. Yuankai Fan, Tonghui Ren, Can Huang, et al. [Grounding Natural Language to SQL Translation with Data-Based Self-Explanations](https://doi.org/10.1109/icde65448.2025.00010). ICDE 2025.
55. Meng Zhang, Kexin Ma, Liyang Xu, et al. [CLEAR: A Parser-Independent Disambiguation Framework for NL2SQL](https://doi.org/10.1109/icde65448.2025.00247). ICDE 2025.
56. Zhao Tan, Xiping Liu, Qing Shu, et al. [LEAF-SQL: Level-Wise Exploration with Adaptive Fine-Graining for Text-to-SQL Skeleton Prediction](https://doi.org/10.1109/icde65706.2026.00181). ICDE 2026.
57. Mohammadhossein Malekpour, Mohamed Riahi, Maxime Lamothe, et al. [SQLMorph: Query Mutation and Fine-Grained Metrics for Text-to-SQL Evaluation](https://doi.org/10.1109/icde65706.2026.00196). ICDE 2026.
58. Qifeng Cai, Hao Liang, Chang Xu, et al. [Text2sql-Flow: a Robust Sql-Aware Data Augmentation Framework for Text-To-Sql](https://doi.org/10.1109/icde65706.2026.00267). ICDE 2026.
59. Thanh Dat Hoang, Thanh Trung Huynh, Matthias Weidlich, et al. [Boosting Small Language Models for Text-to-SQL with Fine-Grained Execution Feedback and Cost-Efficient Rewards](https://doi.org/10.1109/icde65706.2026.00183). ICDE 2026.
60. Jintao Zhang, Guoliang Li, Jinyang Su. [SAGE: A Framework of Precise Retrieval for RAG](https://doi.org/10.1109/icde65448.2025.00108). ICDE 2025.
61. Wenlong Wu, Haofen Wang, Bohan Li, et al. [MultiRAG: A Knowledge-Guided Framework for Mitigating Hallucination in Multi-Source Retrieval Augmented Generation](https://doi.org/10.1109/icde65448.2025.00230). ICDE 2025.
62. Yaodong Su, Yixiang Fang, Yingli Zhou, et al. [Clue-RAG: Towards Accurate and Cost-Efficient Graph-Based RAG Via Multi-Partite Graph-Based Index](https://doi.org/10.1109/icde65706.2026.00179). ICDE 2026.
63. Ziting Wang, Haitao Yuan, Wei Dong, et al. [CARROT: A Learned Cost-Constrained Retrieval Optimization System for RAG](https://doi.org/10.1109/icde65706.2026.00162). ICDE 2026.
64. Qili Zhang, Qianren Mao, Yangyifei Luo, et al. [XRAG: Examining the Core - Benchmarking Foundational Components in Advanced Retrieval-Augmented Generation](https://doi.org/10.1109/icde65706.2026.00201). ICDE 2026.
65. Meihao Fan, Xiaoyue Han, Ju Fan, et al. [Cost-Effective In-Context Learning for Entity Resolution: A Design Space Exploration](https://doi.org/10.1109/icde60146.2024.00284). ICDE 2024.
66. Bowen Zheng, Yupeng Hou, Hongyu Lu, et al. [Adapting Large Language Models by Integrating Collaborative Semantics for Recommendation](https://doi.org/10.1109/icde60146.2024.00118). ICDE 2024.
67. Yiming Lin, Madelon Hulsebos, Ruiying Ma, et al. [Querying Templatized Document Collections with Large Language Models](https://doi.org/10.1109/icde65448.2025.00183). ICDE 2025.
68. Wei Ni, Kaihang Zhang, Xiaoye Miao, et al. [ZeroED: Hybrid Zero-Shot Error Detection Through Large Language Model Reasoning](https://doi.org/10.1109/icde65448.2025.00234). ICDE 2025.
69. Yang Liu, Mengyi Yan, Jiao Xue, et al. [SPARQ: A Cost-Efficient Framework for Offline Table Question Answering via Adaptive Routing](https://doi.org/10.1109/icde65706.2026.00199). ICDE 2026.
70. Frédéric Ieng, Soror Sahri, Mourad Ouzzani, et al. [OMNIA: Closing the Loop by Leveraging LLMs for Knowledge Graphs Completion](https://doi.org/10.1109/icde65706.2026.00261). ICDE 2026.
71. Xiaolei Chen, Jia Chen, Jie Shi, et al. [EPAS: Efficient Online Log Parsing via Asynchronous Scheduling of LLM Queries](https://doi.org/10.1109/icde65448.2025.00300). ICDE 2025.
72. You Peng, Youhe Jiang, Wenqi Jiang, et al. [HEXGEN-FLOW: Optimizing LLM Inference Request Scheduling for Agentic Text-to-SQL](https://doi.org/10.1109/icde65706.2026.00134). ICDE 2026.
73. Kun-Woo Shin, Jay H. Park, Moonwook Oh, et al. [MatKV: Trading Compute for Flash Storage in LLM Inference](https://doi.org/10.1109/icde65706.2026.00071). ICDE 2026.
74. Liang Wang, Kai Wang, Ranjun Jia, et al. [EC-RAG: Towards Efficient Edge-Cloud Retrieval-Augmented Generation Systems](https://doi.org/10.1109/icde65706.2026.00082). ICDE 2026.
