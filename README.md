# 降钙素基因相关肽（CGRP）与三叉神经血管偏头痛机制：发作期肽释放、受体阻断与靶向转化

- 日期 / date: 2026-12-11 09:12 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界 / Honesty note：「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 研究背景

偏头痛是常见的致残性神经血管疾病，传统上曾被简单视为「脑血管扩张」，现代模型把它理解为**三叉神经血管系统（trigeminovascular system）**功能异常所驱动的神经源性炎症与外周/中枢敏化：三叉神经节感受性 C 纤维末梢在脑膜血管周围释放血管活性肽，引起血管扩张、伤害性信号传入并经脑干、丘脑与皮层网络放大。**降钙素基因相关肽（calcitonin gene-related peptide, CGRP）**是一条 37 个氨基酸的神经肽，是人类三叉神经节中含量最丰富的神经肽之一，也是该通路中被验证最充分的药物靶点。

里程碑进展（均来自公开期刊与机构来源，见 References）：

- **CGRP 的发现（选择性 RNA 加工的早期范例）**：Amara、Jonas、Rosenfeld、Ong 与 Evans（1982，*Nature* 298:240–244，DOI 10.1038/298240a0）在研究甲状腺降钙素时发现，编码降钙素的同一基因经**选择性 RNA 加工（alternative RNA processing / 剪接）**，在脑内产生一种不同的多肽产物；Rosenfeld 等（1983，*Nature* 304）进一步证明该肽由降钙素基因经组织特异性加工编码，即 α-CGRP。这是早期展示「单基因经选择性剪接产生多种蛋白」的标志性工作之一。
- **CGRP 定位于三叉神经血管通路**：Edvinsson 等（1985–1987）证明 CGRP 与 P 物质共表达于三叉神经节，三叉神经节后神经支配移除后神经末梢 CGRP 丢失，直接证明该肽来自该传入神经支配；CGRP 同时是强效的脑血管扩张剂。
- **发作期 CGRP 释放的临床证据**：Goadsby、Edvinsson 与 Ekman（1990，*Annals of Neurology* 28:183–187，DOI 10.1002/ana.410280213）从急诊重度偏头痛患者颈外循环采血，测定多种血管活性肽，发现**CGRP 是唯一在发作期显著升高、发作后回落的肽**，把这一分子与人类偏头痛发作直接关联。
- **首个小分子 CGRP 受体拮抗剂**：BIBN4096BS（后称 olcegepant）由 Doods 等（2000）描述，在狨猴中可剂量依赖性抑制三叉神经电刺激诱发的面部血管扩张反应，是首个进入临床的 CGRP 受体拮抗剂（gepant 类）。
- **首个抗 CGRP 受体单抗获批**：Amgen 的 erenumab（AMG 334，商品名 Aimovig，IgG2，由 Cen Xu 团队在 CHO 细胞中合成）是首个专门为预防偏头痛而开发、阻断 CGRP 受体（CGRP-R）的单抗，于 **2018 年 5 月 17 日获 FDA 批准**用于成人偏头痛预防（Amgen/Novartis 联合商业化）。
- **CGRP 靶向药物群落地**：随后 fremanezumab（Ajovy，2018 年 9 月）、galcanezumab（Emgality，Lilly，**2018 年 9 月 27 日** FDA 批准成人偏头痛预防，EVOLVE-1/2 三期）与 eptinezumab（Vyepti，静脉给药，2020 年）相继获批；小分子 gepants（ubrogepant、rimegepant 等）覆盖急性发作。这是少数从基础神经肽发现经受体机制到一类「专门设计」药物的完整转化链条。

**研发与生产工艺（抗体制备与临床开发）**：抗 CGRP 受体/配体单抗通常由中国仓鼠卵巢（CHO）细胞表达人源化 IgG（如 erenumab 为 IgG2、galcanezumab 为人源化 IgG4），经培养、纯化、制剂为每月一次皮下注射（eptinezumab 为静脉输注）；临床开发以随机、双盲、安慰剂对照的二期/三期试验（如 erenumab 慢性与发作性偏头痛研究、galcanezumab 的 EVOLVE-1/2）为主要终点，以每月偏头痛天数（MMD）较基线的平均下降与 50% 应答率评价疗效，再获 FDA/EMA 批准。

## 待解命题

核心开放问题：**能否建立一个定量、可预测的模型，把三叉神经末梢 CGRP 的外周释放、外周与中枢敏化、皮层扩布性抑制（cortical spreading depression）与临床获益幅度联系起来，解释为何部分患者为「超级应答者」、而另一部分应答有限？**

朴素表述：CGRP 阻断已被临床验证有效，但其在「触发—血管扩张—敏化—皮层网络」链条中的因果权重、与其他递质（如 PACAP、5-HT、降钙素相关通路）的分工，以及个体应答差异的可预测生物标志物，目前仍缺乏定量理论。

## 预期贡献

- 若能定量刻画 CGRP 在发作链中的角色与个体应答预测因子，可把 CGRP 靶向治疗从「经验性给药」推进到分层/精准用药，并为治疗难治性偏头痛的新靶点（PACAP 等）提供设计依据。
- 对三叉神经血管敏化与皮层扩布性抑制关系的机制理解，有助于解释发作迁延、先兆与慢性化，指导预防策略。
- 完整的「神经肽发现—受体机制—单抗/小分子转化」链条，是基础神经科学向专门设计药物转化的范本，对其他神经递质靶点的药物开发有方法论价值。

## 局限与风险

- **机制未完全闭合**：早期曾认为 CGRP 通过扩张脑血管直接引发头痛，现模型更强调神经源性炎症与敏化；CGRP 究竟是「触发因」还是「伴随/放大器」仍有争论，皮层扩布性抑制与外周激活的先后关系未定。
- **应答异质性**：并非所有患者都获益，存在「超级应答者」与无应答者，目前缺乏可靠的预测性生物标志物；单抗起效较慢、需长期用药。
- **未覆盖全部患者**：CGRP 通路对部分慢性/难治性偏头痛与其他头痛类型（如部分丛集性头痛）效果有限，PACAP 等替代靶点证据尚在积累。
- **安全考量**：抗 CGRP 类药物总体耐受良好，但仍需关注便秘、注射部位反应、血管收缩相关的心血管监测等长期安全性问题。
- **不构成获奖预测**：本方向虽为高影响力、bench-to-clinic 完整的热门候选，但 CGRP/三叉神经血管方向本身迄今未获诺贝尔生理学或医学奖；需与已获奖项区分：2021 年温度与触觉（Piezo/TRP 通道）、2018 年免疫检查点、2023 年 mRNA、2020 年 CRISPR、2019 年低氧感应、2016 年自噬、2017 年冷冻电镜、2025 年外周免疫耐受（Treg）、2026 年光遗传学均不属本课题。

## 关键资料 / References

1. Amara S. G., Jonas V., Rosenfeld M. G., Ong E. S., Evans R. M. *Alternative RNA processing in calcitonin gene expression generates mRNAs encoding different polypeptide products.* Nature 298:240–244 (1982), DOI 10.1038/298240a0 — 参考文献列表见哥本哈根大学研究门户 PDF：https://researchprofiles.ku.dk/files/251637871/brainsci_10_00030_v2.pdf
2. Goadsby P. J., Edvinsson L., Ekman R. *Vasoactive peptide release in the extracerebral circulation of humans during migraine headache.* Annals of Neurology 28:183–187 (1990), DOI 10.1002/ana.410280213 — 经 Frontiers 文献列表收录：https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2018.01249/full
3. Ho T. W., Edvinsson L., Goadsby P. J. 及综述。*CGRP as the target of new migraine therapies — successful translation from bench to clinic.* Nature Reviews Neurology (2018) — https://www.nature.com/articles/s41582-018-0003-1
4. Amgen/Novartis 新闻稿。*FDA Approves Aimovig (erenumab-aooe), a novel treatment developed specifically for migraine prevention*（2018-05-17）— https://investors.amgen.com/news-releases/news-release-details/fda-approves-aimovigtm-erenumab-aooe-novel-treatment-developed/
5. Eli Lilly 新闻稿。*Emgality (galcanezumab-gnlm) Receives U.S. FDA Approval for the Preventive Treatment of Migraine in Adults*（2018-09-27）— https://investor.lilly.com/news-releases/news-release-details/lillys-emgalitytm-galcanezumab-gnlm-receives-us-fda-approval
6. Tepper S. J. 等。*History and Review of anti-Calcitonin Gene-Related Peptide (CGRP) Therapies: From Translational Research to Treatment.* Headache: The Journal of Head and Face Pain (2018) — https://headachejournal.onlinelibrary.wiley.com/doi/full/10.1111/head.13379
7. Woo M. *Refining a marvel*（Goadsby–Edvinsson 合作历程回顾）。Nature (2020) — https://www.nature.com/articles/d41586-020-02862-9
8. *Calcitonin Gene-Related Peptide (CGRP)-Targeted Monoclonal Antibodies and Antagonists in Migraine: Current Evidence and Rationale.* Current Treatment Options in Neurology / PMC (2022) — https://pmc.ncbi.nlm.nih.gov/articles/PMC9043885/pdf/40259_2022_Article_530.pdf

## 仓库结构 / Repository structure

- `README.md`：中文摘要（本文件）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题 stub（`sorry` 为未完成证明的开放目标，云端未编译验证）。
- `lakefile.toml`：Lake 配置，`lean_lib` 名为 `NobelDaily`。
- `lean-toolchain`：工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 许可 / License

Apache-2.0
