# 三千弱水 · 大学化学高阶综合题库

**主要入口** · [各辑题解与审校材料](editorial/) · [续编与验收规程](editorial/NEXT_BATCH_100_QA_POLICY.md) · [正式发布清单](release/chemistry-approved-manifest.json)

本仓库仅保留与既有高阶综合题同等级的原创专题。**高阶难度不代表专家已审定。**

## 续编节奏：每次新增40题，完整卷100题

**每次续编目标新增40道高阶综合待审题，允许跨卷接续，数值逐题复算并待专家审校；自第十辑起，每个完整卷固定100题，四科严格均分：无机25、分析25、有机25、物化25。优先填满旧卷各科缺口，再续下一卷。** 质检必须逐题核查条件完备、化学合理性、关键推导、所有主要答案独立复算、跨辑核心模型去重和PDF/TeX显示质量。只更换数字的旧题变式、占位题、存在已知未修复矛盾的题**不能计入验收数**；未完成人工专家核验的题目仍只能标待审草稿。具体标准见[后续每批100题的质量验收规程](editorial/NEXT_BATCH_100_QA_POLICY.md)。

上述40题是单次续编目标，不得以占位、换数字或未经机器复核的题充数；历史第一至第八辑题数不追溯改写。单次未达40须如实报告实际通过数及剩余缺口。

## 当前保留的题目

- **第一辑 12 道**：四科各 3 道，完整 [TeX](editorial/advanced_integrated_v1/original_advanced_integrated_12.tex)、[PDF](editorial/advanced_integrated_v1/original_advanced_integrated_12.pdf) 与 12 条 [机器可读候选](data/candidates/)。
- **第二辑 12 道**：四科各 3 道，完整 [中文解答](editorial/advanced_integrated_v2/advanced_authored_set01.md) 和 [JSONL](editorial/advanced_integrated_v2/advanced_authored_set01.jsonl)。
- **第三辑 12 道**：四科各 3 道，[完整中文题目及解答](editorial/advanced_integrated_v3/advanced_authored_set02.md)，[按学科归档](editorial/advanced_integrated_v3/)。
- **第四辑 50 道**：[50 道完整中文题目与分步解答](editorial/advanced_integrated_v4/50_advanced_chemistry_solutions.md)，[四科集中存储及审核说明](editorial/advanced_integrated_v4/README.md)，无机13、分析13、有机12、物化12。
- **第五辑 50 道**：[50道完整中文题目与解答](editorial/advanced_integrated_v5/50_advanced_chemistry_solutions.md) · [按学科组织的JSONL和审校说明](editorial/advanced_integrated_v5/README.md)，四科为13/13/12/12。
- **第六辑新增 50 条待审稿**：[完整中文题目及解答](editorial/advanced_integrated_v6/50_advanced_chemistry_solutions.md) · [结构化题目与审核说明](editorial/advanced_integrated_v6/README.md)。四科13/13/12/12；[35组潜在跨辑模型重叠待审](editorial/advanced_integrated_v6/overlap_review_queue.json)，**不能宣称50种新模型已完成去重**。
- **第七辑新增 60 条高阶综合待审稿，四科各15道**：[60道完整题目与分步解答](editorial/advanced_integrated_v7/60_advanced_chemistry_solutions.md)、[分科JSONL目录](editorial/advanced_integrated_v7/README.md)、[跨辑相近模型人工复核队列](editorial/advanced_integrated_v7/overlap_review_queue.json)。全部经过机器计算复核，但新模型独立性仍待逐题审定。
- **第八辑新增60条审校题**：[完整中文题目及逐步解答](editorial/advanced_integrated_v8/60_advanced_chemistry_solutions.md) · [集中结构化存储](editorial/advanced_integrated_v8/README.md)。无机、分析、有机、物化各15道。第八辑[45组潜在跨辑模型重叠](editorial/advanced_integrated_v8/overlap_review_queue.json)仍待逐题复核，**不能称其60种模型已经独立去重**。
- **第九辑新增100条待专家审校题**：[四科各25道的完整中文题目与解答](editorial/advanced_integrated_v9/100_advanced_chemistry_solutions.md) · [集中数据及审稿说明](editorial/advanced_integrated_v9/README.md) · [核心模型待人工复核清单](editorial/advanced_integrated_v9/overlap_review_queue.json)。独立计算复核已通过，但跨辑模型独立性仍未全部确证。
- **第十辑已完成：100/100**，四科各25道，参见[100 题解答](editorial/advanced_integrated_v10/solutions.md) · [目录与源稿](editorial/advanced_integrated_v10/README.md)和[每题完整数值答案独立计算检查](scripts/check-advanced-authored-v10.mjs)；尚未完成专家和跨辑模型原创性审查。
- **第十一辑已完成：100/100**，四科各25道，[100 题解答](editorial/advanced_integrated_v11/solutions.md)、[结构化源稿与QA说明](editorial/advanced_integrated_v11/README.md)；独立复算与跨辑模型人工复核严格分层。
- **第十二辑完成：100/100**，四科分别25/25/25/25；[100 题解答](editorial/advanced_integrated_v12/solutions.md) · [完整索引与待审数据](editorial/advanced_integrated_v12/README.md)。
- **当前全库累计1060条编辑记录**（前九辑406+第十辑100+第十一辑100+第十二辑100+第十三辑100+第十四辑100+第十五辑100+第十六辑54）；专家批准 **0**，正式可出卷 **0**。第六至十六辑的跨辑模型审定与专家审核仍未完成。

- **第十三辑待专家审核：100/100**，四科25/25/25/25题，[100 题解答](editorial/advanced_integrated_v13/solutions.md) · [目录与源稿](editorial/advanced_integrated_v13/README.md)，仍全部待专家审稿。

- **第十四辑已录满：100/100**，四科25/25/25/25题，[100 题解答](editorial/advanced_integrated_v14/solutions.md) · [目录与源稿](editorial/advanced_integrated_v14/README.md)，全部待专家审稿。

- **第十五辑录满：100/100**，无机25、分析25、有机25、物化25，[100 题解答](editorial/advanced_integrated_v15/solutions.md) · [目录与源稿](editorial/advanced_integrated_v15/README.md)。

- **第十六辑进行中：54/100**，无机14、分析14、有机13、物化13题，[54 题解答](editorial/advanced_integrated_v16/solutions.md) · [目录与源稿](editorial/advanced_integrated_v16/README.md)，全部待审。

## 清理政策

此前约 **97,628** 条主候选记录包含大量低难度参数变式、选择题、学习卡与未经逐题评定的外部题。主分支仅保留第一辑的12个高阶候选；原有200道机械方法组合训练题不再保留。研究问答/教材原题副本、旧批量采集与生成流程退出主分支，避免文件散乱和低难题自动回流。

清理前完整快照保存在 [archive/pre-advanced-only-cleanup-2026-10-28](https://github.com/jackxiang0329-source/ruoshui-chemistry-bank/tree/archive/pre-advanced-only-cleanup-2026-10-28)。历史资料供必要时人工复查，不自动视为高难度合格题。

## 自动更新 PDF（机器编译的待审草稿）

每次新增或修改 `editorial/advanced_integrated_vN/*.jsonl`，GitHub Actions 会从结构化题目自动生成 [按辑 PDF、总集 PDF、可编辑 TeX 源文件](editorial/pdf_drafts/README.md)，也可通过 Actions 手动发起重编译。旧第一辑 PDF 作为总集开头，后续各辑按编号排列；第六辑的跨辑去重标记原样保留。**PDF 编译成功不代表专家审定或允许正式出版。**

## 校验与发布

第十一辑的[全历史模型族词汇相似度初筛](scripts/audit-v11-cross-series.mjs)在CI中逐条比较第一至十辑并上传候选配对报告，**仅用于标记人工复核，不是独立原创认证**。

```sh
node --test tests/advanced-integrated-12.test.mjs
node scripts/check-advanced-authored-chemistry.mjs
node scripts/check-advanced-authored-v3.mjs
node scripts/check-advanced-authored-v4.mjs
node scripts/check-advanced-authored-v5.mjs
node scripts/check-advanced-authored-v6.mjs
node scripts/check-advanced-authored-v7.mjs
node scripts/check-advanced-authored-v8.mjs
node scripts/check-advanced-authored-v9.mjs
node scripts/check-advanced-authored-v10.mjs
node scripts/audit-advanced-only.mjs
```

当前仅允许逐题独立建模、完整推导、约束条件与逆向验算的难题进入活动库。仍需人工化学科学性、实验模型、难度、版权与解答复核。所有题目 `publishable=false`；[正式发布索引](release/chemistry-approved-manifest.json) 为空。

