# mTOR（雷帕霉素靶蛋白）：细胞生长与代谢的中心信号整合器

- 日期 / date: 2026-12-07 14:08 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

mTOR（mechanistic/mammalian target of rapamycin，雷帕霉素机制性/哺乳动物靶蛋白）是 PIKK 家族的一种丝氨酸/苏氨酸蛋白激酶，作为细胞生长、增殖与合成代谢的中心信号整合器。

- 酵母中的发现：Michael N. Hall（巴塞尔大学 Biozentrum）在酿酒酵母中以雷帕霉素抗性突变体进行遗传筛选，于 1991 年克隆出两个相关基因 TOR1 与 TOR2（Science 253:905–909, 1991），并随后解析出两个多亚基复合物 TORC1 与 TORC2。
- 哺乳动物同源物：1994 年由三个团队独立通过 FKBP12–雷帕霉素复合物亲和纯化鉴定出与酵母 TOR 同源的大激酶——Stuart Schreiber（Nature 369:756–758, 1994）、David M. Sabatini 与 Solomon H. Snyder（Cell 78:35–43, 1994，命名 RAFT1）、Robert Abraham（J. Biol. Chem., 1994）；另有 Vivian Berthia 等独立报道（PNAS 91:12574, 1994）。
- 两个复合物：mTOR 是 mTORC1 与 mTORC2 的催化亚基。mTORC1 核心组分为 mTOR、Raptor 与 mLST8（Raptor 于 2002 年由 Sabatini 等鉴定）；mTORC2 含 mTOR、mLST8 与 Rictor，对急性雷帕霉素处理不敏感。
- 信号整合与下游：上游汇集 PI3K–AKT、TSC1/TSC2、AMPK、p53 等通路，感知氨基酸、葡萄糖、生长因子/激素、氧气与能量状态；下游经 S6K1、4E-BP1/eIF4E 调控蛋白合成，并参与脂质与核苷酸合成、线粒体代谢与生物发生、自噬等过程；mTORC2 参与细胞存活与 AKT Ser473 磷酸化。
- 疾病与转化：通路失调与癌症、肥胖/2 型糖尿病、心血管疾病及衰老相关；雷帕霉素（sirolimus/Rapamune）作为免疫抑制剂用于器官移植抗排异；雷帕霉素类似物（rapalogs）中 temsirolimus 于 2007 年获 FDA 批准用于晚期肾细胞癌，everolimus 用于乳腺癌、胰腺神经内分泌肿瘤、肺癌及室管膜下巨细胞星形细胞瘤等。
- 既有认可：Hall 获 2014 年生命科学突破奖（Breakthrough Prize in Life Sciences）、2015 年加拿大盖尔德纳国际奖（Canada Gairdner International Award）、2017 年拉斯克基础医学研究奖（Albert Lasker Basic Medical Research Award）、2024 年巴尔赞生物学机制老化奖（Balzan Prize for Biological Mechanisms of Aging），以及 2009 年 Louis-Jeantet 医学奖。截至本仓库建仓时，Hall 及相关研究者尚未获得诺贝尔奖。

## 待解命题

核心开放问题：在分子与系统层面，mTORC1/mTORC2 如何把多种上游营养、能量与生长信号整合成一致的合成/分解代谢输出；以及如何在疾病状态下实现对两个复合物的选择性、可控干预。

朴素表述：给定细胞内的氨基酸、能量、氧气与生长因子状态，mTOR 通路的激活强度应如何被定量刻画，并与下游蛋白/脂质/核苷酸合成速率、自噬水平及细胞增殖结果对应？目前该通路虽有大量定性与半定量模型，但完整的、可预测的定量调控网络尚未建立。

## 预期贡献

- 基础层面：阐明细胞如何把环境与内部营养状态转化为生长决策，理解合成代谢与分解代谢的平衡。
- 转化层面：为癌症、代谢疾病、心血管保护与衰老相关干预提供更精准的靶点与联合用药思路；帮助区分 mTORC1 与 mTORC2 的功能贡献，指导下一代选择性抑制剂设计。

## 局限与风险

- 本仓库选题基于公开研究热度、里程碑证据与既有权威奖项认可，属于候选方向调研，不构成获奖预测，也不代表原创科研成果。
- 通路发现是多团队、多机构长期整合的结果：酵母 TOR、哺乳动物 mTOR 克隆、复合物组分鉴定分别由不同团队完成，归属存在多作者、多团队贡献。
- 临床转化仍有限：现有 rapalogs 多使疾病稳定而非消退，存在耐药与反馈再激活；mTOR 抑制在心血管、抗衰老等方向的人体证据尚不充分。
- 与 2016 年诺贝尔奖自噬主题存在下游联系（mTORC1 抑制可上调自噬），但本课题以生长与代谢调控为主题，不主张与自噬机制合并获奖。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 仅标记开放目标，不代表已完成证明。

## 关键资料 References

- Lasker Foundation, 2017 Albert Lasker Basic Medical Research Award: Nutrient-activated TOR proteins that regulate cell growth. https://laskerfoundation.org/winners/nutrient-activated-tor-proteins-that-regulate-cell-growth/
- National Academy of Sciences, Michael N. Hall biosketch (2014 Breakthrough Prize, 2015 Gairdner, 2017 Lasker, awards list). https://www.nasonline.org/directory-entry/michael-n-hall-bqtqff/
- PNAS, Profile of Michael N. Hall, 2017 Lasker Awardee: Target of rapamycin, cell growth, and translational control. https://www.pnas.org/doi/10.1073/pnas.1716203114
- Cell, mTOR Signaling in Growth, Metabolism, and Disease (2017). https://www.cell.com/cell/fulltext/S0092-8674(17)30182-4
- Nature Reviews Molecular Cell Biology, mTOR at the nexus of nutrition, growth, ageing and disease (2019). https://www.nature.com/articles/s41580-019-0199-y.pdf
- PNAS, Profile of David M. Sabatini: discovery of mTOR and the mTORC1/mTORC2 complexes. https://www.pnas.org/doi/10.1073/pnas.1721196115
- Oncogene / PMC, mTORC1 and mTORC2 in cancer and the tumor microenvironment (clinical rapalogs and approvals). https://pmc.ncbi.nlm.nih.gov/articles/PMC5393956/

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：与中文章节逐条对齐的英文版
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）
- lakefile.toml：Lean 项目配置，默认目标与库名为 NobelDaily
- lean-toolchain：Lean 4 工具链版本
- .gitignore：忽略构建产物与清单文件
- CHANGELOG.md：版本变更记录（中英双语）

## 许可 / License

本仓库内容采用 Apache-2.0 许可；其中引用的外部文献与著作权归原作者/出版方所有。
