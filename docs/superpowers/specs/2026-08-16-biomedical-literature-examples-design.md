# 生物医学文献分析 Skill 示例集设计

## 目标

为 `analyzing-biomedical-literature` Skill 建立一组可公开复现的真实论文示例，同时验证以下两条默认输出路径：

- 单篇原创研究论文生成中文 Word 精读报告；
- 两篇相关原创研究论文生成中文 Excel 证据矩阵。

输入论文、允许再分发的补充材料、来源与许可证记录、最终输出和质量检查结果统一加入 `Bob4258/myskill` 的现有分支 `agent/add-analyzing-biomedical-literature`，并继续由草稿 PR #1 承载。除已获批准的仓库初始化提交外，不直接修改 `main`。

## 示例论文

### 01｜小 RNA / Argonaute 单篇分析

- Waddell BM, Wu C-W. *A role for the C. elegans Argonaute protein CSR-1 in small nuclear RNA 3′ processing.* PLOS Genetics, 2024.
- DOI: `10.1371/journal.pgen.1011284`
- 输出：`deep-reading-report-zh.docx`

### 02｜疾病机制多篇比较

- Yang R, et al. *The transcription factor HBP1 promotes ferroptosis in tumor cells by regulating the UHRF1-CDO1 axis.* PLOS Biology, 2023.
- DOI: `10.1371/journal.pbio.3001862`
- Huang P, et al. *NeuroD1-GPX4 signaling leads to ferroptosis resistance in hepatocellular carcinoma.* PLOS Genetics, 2023.
- DOI: `10.1371/journal.pgen.1011098`
- 共同比较边界：肝细胞癌背景下，转录调控与抗氧化代谢如何影响铁死亡敏感性。保留不同细胞系、干预方式、靶基因和体内模型差异；不把宽泛主题相似性误作直接重复验证。
- 输出：`evidence-matrix-zh.xlsx`

### 03｜药物发现单篇分析

- Zhang Y, et al. *Development of antibacterial compounds that constrain evolutionary pathways to resistance.* eLife, 2021.
- DOI: `10.7554/eLife.64518`
- 输出：`deep-reading-report-zh.docx`

正式下载前逐项核验论文与补充文件的实际许可证。只有明确允许公开再分发的文件才进入仓库；否则更换候选论文。

## 仓库结构

```text
examples/
├── README.md
├── 01-single-small-rna/
│   ├── input/
│   │   ├── paper.pdf
│   │   └── supporting-information/
│   ├── output/
│   │   └── deep-reading-report-zh.docx
│   ├── SOURCES.md
│   └── QA.md
├── 02-multi-disease-mechanism/
│   ├── input/
│   │   ├── paper-hbp1-ferroptosis.pdf
│   │   ├── paper-neurod1-gpx4.pdf
│   │   └── supporting-information/
│   ├── output/
│   │   └── evidence-matrix-zh.xlsx
│   ├── SOURCES.md
│   └── QA.md
└── 03-single-drug-discovery/
    ├── input/
    │   ├── paper.pdf
    │   └── supporting-information/
    ├── output/
    │   └── deep-reading-report-zh.docx
    ├── SOURCES.md
    └── QA.md
```

`examples/README.md` 说明示例目的、运行方式、输出类型和版权边界。每个 `SOURCES.md` 记录题目、作者、期刊、DOI、官方 URL、文件版本、许可证、访问日期和 SHA-256。每个 `QA.md` 记录材料完整性、图表覆盖、缺失项、文档渲染或工作簿检查结果。

不提交 OCR 缓存、页面 PNG、临时分析笔记、中间工作簿、Office 锁文件或其他可重复生成的中间产物。

## 分析数据流

1. 在期刊官方页面核验文章类型、许可证、PDF、补充材料和版本信息。
2. 下载官方原始文件，保留原始字节；计算 SHA-256 并写入 `SOURCES.md`。
3. 建立材料清单，覆盖每个主图、表格、附录和可获得的补充项目，记录缺失、不可读或版本不一致状态。
4. 确定论文问题、中心主张、实验系统和作者提出的因果链，但不把作者结论直接当作事实。
5. 按 `evidence-unit-schema.md` 建立稳定的 `Paper_ID`、`Claim_ID` 和逐实验 `Evidence_ID`。
6. 对每项证据重建设计、比较、读出、结果和作者推断，并独立审查对照、样本独立性、统计、因果等级、替代解释和结论边界。
7. 单篇示例按 `single-paper-report.md` 生成中文 `.docx`；多篇示例按 `multi-paper-matrix.md` 生成中文 `.xlsx`。
8. 保持 `TARGET`、`BACKGROUND` 和 `ANALYST` 三个来源层清晰分离。外部资料只能提供背景、比较或解释，不能填补目标论文缺失实验。
9. 完成制品级 QA 后，仅提交最终输入、最终输出、来源记录和 QA 记录。

## 异常处理

- **许可证不明确或不允许再分发：** 不将文件加入仓库，更换论文或补充文件。
- **官方 PDF 与网页版本不一致：** 分别记录版本和差异，不静默替换主要目标版本。
- **补充材料缺失或不可读：** 标记 `无法验证`，列出受影响的 `Claim_ID` 或 `Evidence_ID`。
- **OCR 或文本提取可疑：** 回到渲染页面核验图号、面板、单位、样本量和统计符号。
- **文件接近 GitHub 100 MB 单文件限制：** 更换更适合作为示例的输入，不引入 Git LFS。
- **Word 布局缺陷：** 修复截断、溢出、乱码、孤立标题或不可读表格后，重新渲染全部页面。
- **Excel 结构或重算缺陷：** 修复工作表顺序、公式、筛选、冻结窗格、数据验证和可读性后重新检查。

## 验收标准

### 来源与输入

- 四篇主论文均为原创研究，许可证允许在公开仓库中再分发。
- 每个提交的输入文件均有官方来源、版本、访问日期、许可证和 SHA-256。
- 所有可获得且允许再分发的补充材料均被纳入；遗漏项有明确原因和影响说明。

### 科学分析

- 每个主图、表格和补充项目均有覆盖状态。
- 每项实质性结论均可追溯至至少一个 `Evidence_ID`，或明确标记为 `ANALYST` 推断。
- 独立评价覆盖对照、统计、因果、替代解释、可重复性、外推边界和结论边界。
- 亮点数量为 0–3，且同时满足重要性与创新性门槛。
- 不使用伪精确的数字证据评分，不把技术重复当作生物学重复，不从相关性直接推断因果。

### Word 输出

- 两份 `.docx` 可编辑并可正常打开。
- 全部页面经渲染检查，无截断、溢出、重叠、乱码、孤立标题或不可读图表。
- 完整 Figure/Table 覆盖表、证据索引、来源说明和参考文献可读。

### Excel 输出

- 工作簿包含按规定顺序排列的七个工作表。
- 一行对应一个独立 `Evidence_ID`，标识符唯一且关系可解析。
- 筛选、冻结窗格、自动换行、超链接和受控字段下拉选项有效。
- 公式重算无错误，数据页没有合并单元格，中文和长文本可读。

### GitHub 提交

- 所有示例内容只加入 `agent/add-analyzing-biomedical-literature`。
- PR #1 保持草稿状态。
- 最终差异只包含 Skill、设计文档和批准的 `examples/` 内容；没有无关文件或临时文件。

## 成功结果

仓库用户能够从 `examples/README.md` 找到三个测试场景，获取原始开放许可输入，查看两份中文 Word 精读报告和一份中文 Excel 证据矩阵，并通过 `SOURCES.md` 与 `QA.md` 复核来源、完整性和质量检查结果。
