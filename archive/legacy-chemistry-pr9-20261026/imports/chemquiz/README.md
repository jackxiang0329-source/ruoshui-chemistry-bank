# chemquiz 去重导入（隔离待审）

上游：https://github.com/bem130/chemquiz
固定版本：`10b81d4c1b02847e3d9b64e8d44a960d10559ea3`
许可证：MIT，原文见 `../licenses/chemquiz-MIT.txt`（原作者 © 2025 べむ）。

从两个顶层 catalog 的 `compounds.json` 共读取 **301** 条化合物；以 NFKC、小写、空白归一化后的 `iupac_name + molecular_formula` 为键保留最早记录、跳过 **28** 条，得到 **273** 条去重的“英文名→分子式”教学练习候选。**这里不按分子式单独去重，以免错误合并结构异构体。** 同名同式但不同溶液状态/注释的区分需要人工复核，元数据保留 `also_seen_at`。

四个上游基础数据文件（多原子离子、金属离子与颜色、官能团、同系物）作为**参考资料**，唯一维护入口为原始上游 `third_party/chemquiz/dataset/`，它们不按题目数量计算，也没有自动转化为正式试题。

| 参考数据 | 原 Git Blob SHA |
|---|---|
| [inorganic_polyatomic_ions.json](../../third_party/chemquiz/dataset/inorganic_polyatomic_ions.json) | `1bb52d9f9399f1d1e47bb81be2b8d39ac05353a2` |
| [metal_ions_and_colors.json](../../third_party/chemquiz/dataset/metal_ions_and_colors.json) | `51116f705badf81a99c4e08acd184cc5731c538e` |
| [organic_functional_groups.json](../../third_party/chemquiz/dataset/organic_functional_groups.json) | `472a029b37ff7a61b559a42bf93872d41b8f5ac3` |
| [organic_homologous_series.json](../../third_party/chemquiz/dataset/organic_homologous_series.json) | `be553206c8b47c11f63ab12750c97388a0d47149` |

2026-12-16：删除 `reference/` 中四份字节完全相同的派生副本，保留原始上游文件、许可证和候选题目。旧路径及内容可在[整理前固定快照](https://github.com/jackxiang0329-source/ruoshui-chemistry-bank/tree/d33417b14a89c9ca8e9a7e3f80a12cd7b2ce0621/archive/legacy-chemistry-pr9-20261026/imports/chemquiz/reference)查看。旧镜像工具如需四份参考资料，应改读上表路径。

此处全部是 `external_quarantine`（待版权与科学事实复核），不通过 `scripts/export-manifest.mjs` 对外发布，不视作已通过中文化和化学审稿。保留来源文件、行号、上游 SHA、MIT 许可与原作者信息。不能将“软件 MIT”无条件推及上游嵌入的第三方图片或教材素材。

检查源目录：`catalog/Inorganic/compounds.json`、`catalog/Organic/compounds.json`。
