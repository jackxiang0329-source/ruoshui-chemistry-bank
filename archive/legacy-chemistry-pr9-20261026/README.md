# 三千弱水 · 大学四大化学题库

独立构建面向本科化学专业的**无机化学、分析化学、物理化学、有机化学**题库、严格解答与 LaTeX 出版资源，并向三千弱水统一组卷平台提供版本化题目清单。

**当前状态：仓库初始化中；尚无已通过化学专家审核并发布的正式题库。**

## 原则

- **独立题目文件**：每道题保留 `problem.tex`、`solution.tex` 和机器可读 `metadata.json`；以后可以增加 `rubric.tex`、化学结构、绘图和实验数据。
- **原创优先，许可先行**：外部仓库与教材仅作为参考索引，禁止直接大批量转存未经逐题核验的题干、图片或解答。
- **双轨质检**：程序验证格式、数值计算、化学计量/电荷和部分有机结构；化学事实、推理与出版质量必须人工复核。
- **LaTeX 排版**：`ctex` + `mhchem` + `amsmath`，正式考试模板以后采用 Elegant 风格；不将高成本 XeLaTeX 编译放到免费 Cloudflare Workers。
- **多仓库接口**：本仓库保存可溯源原始素材，统一平台只读取经过审批、带版本与哈希的发布索引。

## 计划

第一期先建立可验证的四科样例、章节分类、题目 Schema、CI 和 TeX 构建规范。每科样例不等于正式题库；版本发布时另行声明审核与许可状态。

来源审查、样例及工具链将在开发分支提交并通过 PR 审核后进入 `main`。

## 开源题库程序源码（已迁入 main）

- [chemquiz 完整 Rust 组卷和 WASM 项目源码](third_party/chemquiz/)（99 个原始文件，MIT）
- [ChemIQ Python 核心校验、解析源码与 Notebook](third_party/ChemIQ/)（9 个原始文件，BSD-3-Clause）
- [上游版本、版权和复验说明](third_party/README.md)
- [源码逐文件 SHA 核验脚本](scripts/audit-upstream-vendor.mjs)

这些源码与待审外部题目数据不同，尚未作为本项目生产 API 的可运行模块。基础去重数据与题库质检工作已纳入本联合候选，仍待审，不代表 main 已接纳或已发布。

## 可运行的开源题库练习适配器（待审预览）

已基于原版 chemquiz 化合物目录建立独立 JavaScript 出题/判分模块（不修改原版 Rust 源码）。原始 301 个顶层条目去重 28、隔离 6 条结构风险后，余 **267 条待审核练习候选**。目前只支持无机/有机英文名称与化学式识别；分析和物理化学待原创计算题模块，不能伪称已经完成。

```bash
npm run audit:vendor
npm test
npm run practice:preview -- --discipline=organic --count=10 --seed=20261026
```

运行结果生成在被 Git 忽略的 `.tmp/chemistry-practice/`，学生卷与教师答案卷分别保存。**未通过专业化学审核，不得自动发布至网站或作为正式考试。**

详见 [练习适配器与三千弱水接口说明](docs/CHEMISTRY_PRACTICE_INTEGRATION.md)。

## 四大学科统一组卷（V0.3 未审预览）

目前无机/有机可生成化学名称与分子式选择题，分析/物理化学新增三类原创参数化计算题，共六类。全科统一使用 `buildUnifiedPaper` 接口，学生题干与私有教师答案分别生成；尚未接入生产网站和正式已审题库。

```bash
npm run paper:unified -- --track=analytical --count=12 --seed=20261026
npm run paper:unified -- --track=physical --count=12 --seed=20261026
```

详细公式、假设、判分与四科统一接口见 [FOUR_TRACKS.md](docs/FOUR_TRACKS.md)。待专家审核与完整 CI 验收后才能进入正式组卷。

## V0.1 基础题库与历史审计（待审隔离）

以下为固定基础候选 bcfdd5c84ff9ca5c906b12e43a3217d084d3aaaf 的历史记录；其中计数是2026-10-26的分批结果，并非当前候选合计。不同批次不得直接相加。保留四道示例、发布清单门禁、原始许可证及结构复核。现行版本为V0.3，所有新增内容仍需专业及版权复核，不接入生产。

无机化学 · 分析化学 · 物理化学 · 有机化学

**工程状态：V0.1 原型。四科各一道原创教学示例，全部保留 draft，不代表正式审核通过。**

## 结构

- questions/CHEM-INORG-0001、CHEM-ANAL-0001、CHEM-PHYS-0001、CHEM-ORG-0001：每题独立 metadata.json、problem.tex、solution.tex
- schemas/question.schema.json：统一题目标准
- taxonomy/taxonomy.json：四学科知识点分层
- docs/SOURCES.md：上游开源资源及版权初审
- scripts/validate.mjs：格式与发布基本检查
- scripts/export-manifest.mjs：只导出已发布试题，草稿排除
- scripts/render-preview.mjs：从独立题目生成 ctex + mhchem + amsmath 可编译 TeX
- .github/workflows/ci.yml：Node 自动测试
- .github/workflows/latex.yml：手动 XeLaTeX 样卷编译

## 运行

需要 Node.js 20+，无外部 npm 依赖。

    npm run check
    npm test
    npm run manifest
    node scripts/render-preview.mjs CHEM-INORG-0001 both > CHEM-INORG-0001.tex

首次运行发布清单预期 published_count 为 0，以防止未审题目进入正式题库。编译 XeLaTeX 需要装好 ctex、mhchem、amsmath 和中文字体。

## 授权与质量

外部开源仓库、教材及练习集不能仅凭公开 GitHub 链接就自动转载。每条题目和图片必须核验独立授权。化学内容必须人工专业审核，自动检查只能辅助验证。

与现有三千弱水数学平台保持独立；后续通过经认证、含 SHA-256 的题目版本清单接入，不直接动数学仓库生产数据库。详见 docs/ARCHITECTURE.md。


## 已去重拉取的开源候选库（2026-10-26）

本仓库另有 `imports/` 隔离导入区，**不等于可立即公开考试组卷的正式题库**：

| 上游 | 原记录 | 删除重复 | 待审候选 |
|---|---:|---:|---:|
| oxpig/ChemIQ（BSD-3-Clause） | 816 | 2 | 814 |
| bem130/chemquiz（MIT） | 301 | 28 | 273 |
| **合计** | **1117** | **30** | **1087** |

ChemIQ 题目保留原英文题干及答案，仅作基准评测隔离候选；chemquiz 从开源化合物目录生成名称→分子式候选，并附四个原始参考数据集。两者都附固定上游 commit、原始行号和许可证文件。外部题目仍须逐条复核来源、科学准确性、中文表述和图表权利。**正式发布题数量仍为 0**，四道原创示例也均为待审草稿。

- [完整去重报告](imports/REPORT.md)
- [来源许可证与排除清单](imports/registry.json)
- [ChemIQ 来源与使用边界](imports/chemiq/README.md)
- [chemquiz 来源与去重说明](imports/chemquiz/README.md)

```bash
npm run audit:imports
npm test
npm run manifest
```

自动去重按题干/化合物键消除精确重复，不宣称检测了不同语言的语义同题、结构异构体与同一化学知识点的多种表达。

## 第二轮结构质检

新增 `npm run audit:structure` 检查上游相同 SMILES 的同义名与不同化学实体风险。已为石墨/金刚石/甲烷、三种二糖错误共用的 SMILES 建立六条阻断记录，详见 [结构质检](imports/STRUCTURAL-QA.md) 与 [人工复核清单](imports/review-holds.json)。它们仍保留于隔离数据而非直接删除。

`ChemIQ` 的 200 道 `smiles_to_iupac` 题，`answer` 是供 OPSIN 评分的 SMILES，不是可直接展示的 IUPAC 化学名称。

## 第三轮：RDKit 深度审计与中文化审核队列

- `python scripts/rdkit_audit.py`：使用 RDKit 输出候选化学式不符、SMILES 规范化后的结构冲突报告；它不会直接删题。
- `npm run review:queue -- --source=chemquiz --discipline=inorganic --limit=25`：生成含来源、风险标签与待翻译字段的中文化审核队列。
- `npm run review:queue -- --source=chemquiz --discipline=organic --limit=25`：有机化学审核队列。
- `npm run review:queue -- --source=chemiq --limit=25`：ChemIQ 基准评测题的隔离审阅视图。

详情：[审题规范](docs/CHEMISTRY_REVIEW.md)。导入数据保持隔离、未经人工审题不得生成公开题库或正式试卷。
