# Upworthy A/B Testing

Upworthy 的编辑需要判断，能否仅凭一次标题实验就把流量转向点击率最高的版本。本项目先描述探索集的整体点击率，再考察双版本标题差距及其对日期筛选的敏感性，最后用一个按固定规则选定的三版本实验说明怎样作出换版决策。[正式研究报告](reports/final/标题实验研究报告.md)

**编辑结论。** 在该三版本案例中，C 的观察 CTR 最高，但相对 A 的增量估计为每千次展示多 2.43 次点击，单项 95% 区间从少 5.14 次到多 10.01 次。现有证据不足以直接推广 C，也不足以因 B 的观察 CTR 最低而停用 B。[三行比较表](reports/final/d22_comparisons.csv)

## 数据与分析范围

项目使用 Upworthy Research Archive 的探索集。每行是一个标题与图片组合（package），同一实验可以有多行。输入包含 22,666 个版本、4,873 个实验；表头有 17 列，首列是导出索引，其余为 16 个有名字段。原始计数按版本汇总。[来源卡](references/datasource.md)

| 字段 | 在项目中的用途 |
| --- | --- |
| `clickability_test_id` | 实验标识，用于关联同一实验内的版本 |
| `headline`、`eyecatcher_id` | 标题文本与图片标识，用于筛选仅标题不同的实验 |
| `slug` | 版本内部名称，三版本选例后按其升序标记 A/B/C |
| `impressions`、`clicks` | 展示与点击计数；CTR 为点击除以展示 |
| `created_at` | 版本创建时间，用于派生日期风险标记 |
| `winner` | 编辑是否选择该版本在实验结束后用于网站 |
| `first_place` | 与 `significance` 一起提供给编辑的选择辅助信息 |
| `significance` | 历史档案指标，计算方法未能还原，不能解释为 p 值 |
| `package_date_risk`、`test_date_risk` | 处理后字段；分别记录版本是否命中风险日期、实验内是否有版本命中 |

以上三个档案决策字段仅用于说明历史记录。本研究的固定样本推断使用各版本的展示与点击计数。[官方字段说明](https://upworthy.natematias.com/about-the-archive)

## 主要结果与解释范围

- 全集共 81,024,151 次展示、1,231,208 次点击，展示加权 CTR 为 **1.51956%**。该指标以展示为分母，每个实验等权时回答的是另一个问题。[描述分析输出](notebooks/03_describe_analysis.ipynb)
- 在 46 个未命中日期风险、仅标题不同的双版本实验中，逐实验 CTR 绝对差中位数为 **0.232790 个百分点（pp）**。这 46 个实验占探索集 4,873 个实验的 0.94%，共计 388,753 次展示，占全部展示量的 0.48%。风险组 10 个实验的中位数为 0.326869 pp，合并 56 个实验为 0.251491 pp。绝对差描述这组历史样本中的差距，无法指明应选哪个标题或预测未来改标题的收益。[逐实验差距生成代码](notebooks/04_experiment_selection.ipynb) · [日期对照生成代码](notebooks/04_experiment_selection.ipynb)
- 三版本总体 Pearson 检验得到 χ²(2) = 3.334262，p = 0.188788。B−A、C−A 两项计划比较的 Holm p 值为 0.494802、0.529025；C−B 单列为探索比较。每项效应使用双侧 Wald 检验和单项 95% 区间。重复曝光无法从汇总数据识别，日期标记也只能筛查潜在分配风险。该案例只支持对本稿件、当时流量的判断。[总体检验](notebooks/06_multi_variant_inference.ipynb) · [比较表](reports/final/d22_comparisons.csv)

## 目录与执行顺序

```text
Upworthy-AB-Testing/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/         下载探索集后放入这里
│   └── processed/   运行时写入派生 CSV 和 PNG
├── notebooks/       01–07，按下表顺序运行
├── references/      数据来源
└── reports/
    └── final/       研究报告、三张图及三行比较 CSV
```

内核工作目录统一为 `notebooks/`。下表中的派生文件位于 `data/processed/`。04 会生成双版本差距明细，并在同一次运行中读回核对。07 直接读取 04 的计数表，并在编辑解释中引用 06 的总体结论。

| Notebook（按执行顺序） | 职责 | 实际输入 | 磁盘输出或结果位置 |
| --- | --- | --- | --- |
| [01_structure_check.ipynb](notebooks/01_structure_check.ipynb) | 表头、类型与版本粒度 | 原始探索集 CSV | 单元内保存结果 |
| [02_data_check.ipynb](notebooks/02_data_check.ipynb) | 缺失、重复候选、异常和日期风险 | 原始探索集 CSV | `group_duplicated_show.csv`<br>`group_missing_show.csv`<br>`missing_report.csv`<br>`risk_mark_data.csv` |
| [03_describe_analysis.ipynb](notebooks/03_describe_analysis.ipynb) | 版本 CTR 与实验层流量汇总 | `risk_mark_data.csv` | `experiment_ctr.csv`<br>`package_count_traffic_table.csv`<br>`package_ctr.csv`<br>`variant_distribution.csv` |
| [04_experiment_selection.ipynb](notebooks/04_experiment_selection.ipynb) | 双版本对照和三版本选例 | `package_ctr.csv`<br>`experiment_ctr.csv`<br>`only_headline_diff_46.csv`<br>原始探索集 CSV | `category_check.csv`<br>`norisk_yesrisk_com_output.png`<br>`only_headline_diff_46.csv`<br>`only_headline_diff_46_byproduct.png`<br>`package_test_prepare.csv`<br>`risk_norisk_com.csv`<br>`three_version_counts.csv` |
| [05_expected_frequency.ipynb](notebooks/05_expected_frequency.ipynb) | 观察与期望频数 | `three_version_counts.csv` | `only_percent_zcheck.csv` |
| [06_multi_variant_inference.ipynb](notebooks/06_multi_variant_inference.ipynb) | Pearson 总体检验与交叉核对 | `only_percent_zcheck.csv` | 单元内保存结果 |
| [07_variant_inference.ipynb](notebooks/07_variant_inference.ipynb) | 两两比较、Holm 校正及区间图 | `three_version_counts.csv` | `CTR_differences_with_95%_confidence_intervals.png`<br>`d22_comparisons.csv` |

## 获取数据与复现

1. 从 OSF 的 upworthy-archive-datasets 文件夹下载探索集（可用下方文件直链），将 `upworthy-archive-exploratory-packages-03.12.2020.csv` 放入新工作副本的 `data/raw/`。原始 CSV 需自行取得。数据采用 CC BY 4.0，引用时保留作者和档案出处。存档可能更新，复现本报告时应核对内容指纹。[官方说明](https://upworthy.natematias.com/about-the-archive) · [直接下载 CSV](https://osf.io/download/3vqmp/) · [OSF 项目](https://osf.io/jd64p/)
2. 在项目根目录运行下面的 PowerShell 命令。第一条命令应显示 `8368313b060f4015a0c6fb34e6d788163cee29554144aba9390b14922eb9d8ce`。安装示例使用全新的工作副本及本机可用的 Python 3.11.9 解释器。

```powershell
Get-FileHash data/raw/upworthy-archive-exploratory-packages-03.12.2020.csv -Algorithm SHA256
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --user --name upworthy-ab-testing --display-name "Upworthy A/B Testing"
```

3. 在已有 Jupyter 前端选择 “Upworthy A/B Testing”，或在 VS Code 的 Notebook 内核选择器中选取新建的 .venv 解释器。若需要独立的浏览器界面，可用该环境的 Python 另行安装 jupyterlab，然后从项目根目录以该解释器运行 python -m jupyterlab notebooks。
4. 确认内核的工作目录为 notebooks/，从 01 到 07 每次启动新内核，自上而下运行全部单元。首次运行时 data/processed/ 只有占位文件。所有分析表和图写入该目录；reports/final/ 的报告配图与比较表可用来对照新输出。

已验证过的分析环境为 Windows、Python 3.11.9、pandas 3.1.2、NumPy 2.4.6、SciPy 1.17.1 和 Matplotlib 3.11.2。Jinja2 支持比较主表的 HTML 显示。若使用其他平台，中文图表需有可用的中文字体。[依赖清单](requirements.txt)

## 参考文献

- Matias、Munger、Aubin Le Quere 与 Ebersole（2021），*The Upworthy Research Archive, a time series of 32,487 experiments in U.S. media*，Scientific Data，8，195。文题中的实验数指完整档案。[原始数据论文](https://pubmed.ncbi.nlm.nih.gov/34341340/)
- 同一作者团队（2024），*Author Correction*，Scientific Data，11，765。该更正影响对特定日期内随机分配的解释。[作者更正](https://pubmed.ncbi.nlm.nih.gov/38992058/)
- Upworthy Research Archive，数据结构、抽样、许可与下载入口。[档案字段与许可说明](https://upworthy.natematias.com/about-the-archive) · [OSF 档案](https://osf.io/jd64p/)
