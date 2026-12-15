# ChemTrain 开源题库源码：8 个项目的固定版本拉取

项目入口：https://github.com/ChemTrain/chemtrain-daily

## 实际接入方法

已通过 **Git 子模块** 在 `third_party/ChemTrain/` 锁定 8 个完整上游仓库的 Git 提交。子模块是完整源码的可复现 Git 引用，**不是把源文件复制进主仓库的普通 Git Blob**：GitHub 网页点击子模块目录时会跳到上游固定版本，只有运行子模块初始化命令才会把源码及题目下载到工作目录。

```bash
git clone --recurse-submodules https://github.com/jackxiang0329-source/ruoshui-chemistry-bank.git
cd ruoshui-chemistry-bank
git switch feat/extract-chemtrain-questions-20261026
git submodule update --init --recursive
git submodule status
```

如已克隆且切换分支，直接运行：

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

**重要**：当新的开发分支尚未合并 main 时，初次 `git clone --recurse-submodules` 不会包含开发分支的子模块。切换到该分支后运行 `git submodule update` 才会拉取它们。

## 逐项收录

| 上游 | 本科化学关联主题 | 程序许可 | 题文许可 |
|---|---|---|---|
| chemtrain-daily | 跨主题试题聚合、随机出题、约 2900 题（上游 README 自述） | MIT | CC BY 4.0 |
| pka-learn | 有机酸碱性、pKa、最酸性质子 | MIT | CC BY 4.0 |
| reaction-learn | 反应名称、反应试剂及产物 | MIT | CC BY 4.0 |
| pg-learn | 保护基、脱保护条件 | MIT | CC BY 4.0 |
| tmc-learn | 无机配位/有机金属、电子计数 | MIT | CC BY 4.0 |
| reactivity-learn | Mayr 反应性、亲核/亲电、区域选择性 | MIT | CC BY 4.0 |
| photoredox-learn | 光氧化还原、光催化剂循环 | MIT | CC BY 4.0 |
| radical-learn | 自由基极性、加成与氢原子转移 | MIT | CC BY 4.0 |

**不能将 Daily 的约 2900 道与七个子项目题量相加！** Daily 将子项目内容改造成多选题，大量知识/题目天然重叠。题目的真实唯一数量还须先从每个 HTML/脚本中抽取题目、归一化结构和答案后确认。当前完成的是**全源码固定版本接入**，还没有完整抽取 2900 道、跨库去重、中文翻译和 LaTeX 出版。

## 许可与署名

上游代码为 MIT，题目/结构图/描述由每个 `LICENSE-CONTENT.md` 明确授权 CC BY 4.0，需注明作者、来源和修改。pKa 表、Mayr 数据及电位测量值等部分源自第三方研究文献，**不属于上游 CC BY 4.0 授权范围**，不可不加核权地整体转载数据库。上游 ChemTrain logo 含 Twemoji 二次创作，另需保留相应署名。

作者署名（依上游 README）：
- ChemTrain Daily、pKa Learn、Reaction Learn、PG Learn、Reactivity Learn、Photoredox Learn、Radical Learn：Quentin Bindschaedler
- TMC Learn：Francesco Sala

独立论文与第三方实测数据还需按照每个题目的原始引用文献核对。题目数据在本仓库仍只能进入 `external_quarantine`，不得直接提升为正式公开出版题目。

## 机器检查

固定 SHA 清单：`CHEMTRAIN_LOCK.json`

检验子模块检出版本和原始许可证：

```bash
node scripts/audit-chemtrain-submodules.mjs
```

若 Git 子模块尚未初始化，脚本明确失败并提醒运行 `git submodule update --init --recursive`。禁止凭空声明验证通过。


## 其他新增独立源码

同时另行锁定 ChemLit-QA（1025 条文献 QA 的原项目，论文原文内容需要核权）和 chemie-eroberung（55 道德语/俄语八年级练习，非本科题库）。详见 [其他源码许可说明](../ADDITIONAL_SOURCES.md)，均不计入本仓库正式发布题库。


### 四个子项目的原始 HTML 数据结构核验

通过 GitHub 固定版原文解析内嵌 JSON：pKa Learn 207 条 `mols` / 7 组卡片；Radical Learn 49 条 `mols` / 3 组自由基；Reactivity Learn 337 条 `mols` / 11 组；Photoredox Learn 145 条 `mols` / 6 组。合计 738 个**基础分子/结构记录数**，不等于 738 道唯一试题；重复分子和动态生成题还需进一步检查。保留源码 Git blob SHA 在 `EMBEDDED_CATALOG_AUDIT.json`，可以执行 `node scripts/audit-chemtrain-content.mjs` 对本地已拉取的子模块做实际结构复核。其他 HTML 文件由于较大尚未抽取结构，不造题目数量。

## 完整实体镜像（独立于 Git 子模块）

同一固定上游版本的55个原始文件（54个直接文件及1个分片文件）统一位于 `third_party/ChemTrain_mirrors/`；8个原子模块及 `CHEMTRAIN_LOCK.json` 保持不变。镜像锁 `SOURCE_LOCK.json` 仍位于本目录，其路径均相对镜像项目目录。以下为原镜像候选的历史审计记录，原提取数量须由本联合版本重新实测；不能与其他提取批次直接相加。

**2026-10-26 GitHub 抓取与完整性核验。** 上游八个项目共有 **55 个受版本控制文件**，本仓库已保存所有对应内容：
- **54 个文件**按原始路径直接镜像，原始 Git Blob SHA 逐项一致。
- `chemtrain-daily/chemtrain_daily.html`（9.69 MB）因单次请求体限制，以 `chemtrain_daily.html.parts/000.part` 至 `010.part` 的 **11 个 UTF-8 Git blobs** 保存。拼接与上游完整原文逐字符一致。运行 `python scripts/assemble-chemtrain-daily.py` 可重建原 HTML 并校验其 Git Blob SHA `33cf8fae4b050c21c0e9cbd8af7725a681391b83`。

所有上游版本和每个文件 SHA 见 [SOURCE_LOCK.json](SOURCE_LOCK.json)。

## 题目数据（不是独立题量总数）

- 四个子项目的内嵌数据：pKa 253、Reactivity 301、Photoredox 197、Radical 50，**合计 801 条卡片/情景问题**；在 `imports/chemtrain/`。
- ChemTrain Daily 题库中实际存在 **2,892 条衍生选择题**，分为 pKa 342、Reaction 561、PG 227、TMC 820、Reactivity 563、Photoredox 329、Radical 50；在 `imports/chemtrain-daily/`。
- Daily 内嵌 **2,971 个分子/反应绘图数据项**，存于其原始 HTML 分片文件中。渲染衍生题需要重组 HTML 或另行提取分子图。
- 其中 144 条在忽略选项/解释的粗略签名下与先前记录相同，但备选项实际不同，因此没有武断删除。**Daily 是子项目生成的派生题，不能与 801 条原始卡片简单相加宣称 3,693 道独立试题。**

## 授权、技术边界

**软件 MIT，题目及其说明/结构图 CC BY 4.0**，需要保留 ChemTrain 和相应原子项目作者署名及变更声明；Logo 带有 Twemoji CC BY 4.0 署名义务。第三方原始实验 pKa、Mayr 反应性参数与光氧化还原电势不被自动授权，应补全原论文/数据库来源。

原始代码与完整试题已镜像，但本项目**没有进行专业化学审稿、翻译、实验数据原始版权核验或 PDF 出版验收**。所有导入行均为 `external_quarantine`、`publication_allowed:false`，正式发布数量仍为零。

校验：

```bash
node scripts/audit-chemtrain.mjs
node --test tests/chemtrain-import.test.mjs
python scripts/assemble-chemtrain-daily.py
```

也可运行 `python scripts/pull-chemtrain.py` 从 GitHub 的八个固定提交直接获取一份临时的完整 Git checkout，以供独立历史比较。
