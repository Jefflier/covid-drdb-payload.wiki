## List of metadata tables
## - [`中文`](#中文)
- [`articles`](#articles)
- [`isolates`](#isolates)
- [`variants`](#variants)
- [`isolate_mutations`](#isolate_mutations)
- [`vaccines`](#vaccines)
- [`subjects`](#subjects)
- [`assay_live_virus`](#assay_live_virus)
- [`assay_pseudovirus`](#assay_pseudovirus)

For these tables, you need to enter the data from all papers you received into each one table.

### [`articles`](/Jefflier/covid-drdb-payload/blob/master/tables/articles.csv)

About create a new RefID, please read [here](/Jefflier/covid-drdb-payload/wiki/Name-a-new-article,-RefID)

| Column name  | Description | Format                        | Default | Comment                                       |
|--------------|-------------|-------------------------------|---------|-----------------------------------------------|
| **ref_name** | RefID       |name of first author+year+(a, b if same name and year)|         |e.g. Cao22a, Yang25|
| doi          | DOI         |                               |         |e.g. 10.1038/s41422-021-00514-9|
| url          |             |                               |         | Provide URL if the reference doesn't have DOI |
| first_author |             | `Surname, Initials (no dots)` | NULL    |e.g. Cao|
| year         |             | `YYYY`                        |         |e.g. 2022|
| date_added   |             | `YYYY-MM-DD`                  |         |e.g. 2025/06/25|
| date_updated |             | `YYYY-MM-DD`                  | NULL    |                                               |
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |

### [`isolates`](/Jefflier/covid-drdb-payload/blob/master/tables/isolates.csv)

The [`isolates.d`](/Jefflier/covid-drdb-payload/tree/master/tables/isolates.d) is for organizing isolates by studies. All files in this folder will be merged in to [`isolates.csv`](/Jefflier/covid-drdb-payload/blob/master/tables/isolates.csv) file.

The concept of `isolates` in the database is for recording isolates, variants and mutations. Each neutralization data should link to an **isolate**. Each **isolate name** represents a list of **mutations** and an **isolate** may belongs to a **variant**. Please see [Record Variants, isolates, and mutations](/Jefflier/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations) for more details.

Information of isolates/variants and mutations usually appear in the 'Methods' section of the paper, sometimes in the Appendix.  Please find the `isolate`, 'variants' and `mutations` from the paper in the orders below:

1. **GISAID/GenBank**. If the paper provided the GISAID or GenBank ID for the isolates, just enter it in the table. 

2. **Mutation list in paper**. Some papers provide the full list of mutations for the viruses. This is our alternative source of the mutation lists if the GISAID/GenBank accessions are not available from the paper. [You need to convert the genes and positions to the database format](/Jefflier/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations).
3. **Consensus**. If the paper only reports the name of the variants or PANGOLIN names. Please find the corresponding isolate in `isolates` table and use "[PANGOLIN NAME] full genome" for authentic virus assay or "[PANGOLIN NAME] Spike" for pseudovirus assay.

| Column name  | Description                                 | Format | Default | Comment                                                            |
|--------------|---------------------------------------------|--------|---------|--------------------------------------------------------------------|
| **iso_name** |Isolate name|        |         |e. g. XBB Spike, S:136Y|
| var_name *   |                                             |        | `NULL`  | Please see `variants` table.   e. g. Delta, Omicron/BA.5                                |
| site_directed *| * Site-directed mutagenesis indicator|        |         | `TRUE` for virus with single mutation created in lab, else `FALSE`, mostly FALSE|
| gisaid_id    | * GISAID ID **without** the prefix `EPI_ISL_` |        | `NULL`  |e. g. 2158617|
| genbank_accn | Genbank accession number                    |        | `NULL`  | NC_045512.2 |
| sra_accn     | SRA accession number                        |        | `NULL`  |MW822592.1|
| other_database  | database other than the above three      |        | `NULL`  |DNA Data Bank of Japan|
| other_db_accn     | accession number in the other database |        | `NULL`  | LC644163  |
| expandable   |                                             |        |         | `TRUE` for most case; `FALSE` for non-SARS-CoV-2 viruses           |
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |


### [`variants`](/Jefflier/covid-drdb-payload/blob/master/tables/variants.csv)

| Column name            | Description                                                                                                       | Format | Default | Comment |
|------------------------|-------------------------------------------------------------------------------------------------------------------|--------|---------|---------|
| var_name               | Variant name ([naming rules](/Jefflier/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations#naming-rules)) |        |         |         |
| as_wildtype            | `TRUE` if this variant should be treated as a wild type; else `FALSE`                                             |        |         |mostly FALSE|
| consensus_availability |                                                                                                                   |        | `TRUE` |mostly TRUE|
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |




### [`isolate_mutations`](/Jefflier/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)

### You do not need to enter this table.
The [`isolate_mutations.d`](/Jefflier/covid-drdb-payload/tree/master/tables/isolate_mutations.d) is for organizing isolate mutations by studies. All files in this folder will be merged in to [`isolate_mutations.csv`](/Jefflier/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) file.

The `isolate_mutations` table stores a list of mutations for each `isolate` in the `isolates` table. If you are adding a new isolate to the `isolates.csv` table, then you should add the mutation list to the `isolate_mutations` table.

| Column name  | Description                                                                                                                                                                                               | Format | Default | Comment |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------|---------|
| **iso_name** | isolate name                                                                                                                                                                                              |        |         |         |
| gene         | Gene name (see [SARS-CoV-2 genome / gene position conversion table # column 4](/hivdb/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations#sars-cov-2-genome--gene-position-conversion-table) |        |         |         |
| position     | Amino acid position                                                                                                                                                                                       |        |         |         |
| amino_acid   | Single letter amino acid. Mixtures with two AAs should be input as two rows. Mixtures with three or more should not be entered. `ins` for insertion, `del` for deletion, `stop` for stop codon.           |        |         |         |
| count        |                                                                                                                                                                                                           | `NULL` |         |         |
| total        |                                                                                                                                                                                                           | `NULL` |         |         |

### [`vaccines`](/Jefflier/covid-drdb-payload/blob/master/tables/vaccines.csv)
### Just need to enter the first column, 'vaccine name'.
| Column name  | Description                                                                                                                                                                                               | Format | Default | Comment |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------|---------|
| **vaccine_name** | Vaccine name                                                                                                                                                                                             |        |         |e. g. BNT162b2|
| vaccine_type| one of "mRNA, Viral vector, Protein subunit, Inactivated virus, Mixed, DNA |        |         |         |
| vaccine_component|The antigen which induces the immune response |        |         |         |
| developer| Company or institution name                                                                                                                                                                                     |        |         |e. g. Moderna|
| developer_country| Country name of Company |        |         |e. g. United States|
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |

#### [`subjects`](/hivdb/covid-drdb-payload/blob/master/tables/subjects)

| Column name     | Description                                 | Format | Default | Comment |
|-----------------|---------------------------------------------|--------|---------|---------|
| ref_name        | RefID                                       |        |         |         |
| subject_name    | `subject_name` from `subject_plasma` table  |        |         |         |
| subject_species |                                             |        | Human   |         |
| birth_year      | Calculate by `year of plasma isolate - age` |        | `NULL`  |         |
| age|                                             |        | `NULL`  |         |
| gender          |                                             |        | `NULL`  |         |
| underlying disease|                                           |        | `NULL`  |         |
| BMI             |                                             |        | `NULL`  |         |
| num_subjects    | number of subjects                          |        | 1       |         |
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |

### [`assay_live_virus`](/Jefflier/covid-drdb-payload/blob/master/tables/vaccines.csv)
#### information can be found in 'Methods' or supplementary
| Column name                                | Description | Format | Default | Comment |
|--------------------------------------------|-------------|--------|---------|---------|
| ref_name                                   | Ref ID      |        |         |         |
| assay_name                                 |             |        | live_virus |         |
| cell line                                  | cell line name            |        |         |e. g. Vero|
| cell line ref.                             | cell line reference number            |        |'NULL'|e. g. ATCC, CCL-81|
| LOD_low                                    | starting dilution            |        |   'NULL'     | do not account for further dilution after adding of virus    |
| LOD_high                                   | highest dilution            |        |         |         |
| dilution_fold                              |             |        |         |         |
| dilutions                                  | number of dilutions performed            |        |         |         |
| Vol. of serum dilution per well (μL)       |             |        |         |         |
| virus_amount                               | amount of virus added for neutralization per well            | TCID50 or CCID50, or PFU       |         |         |
| cell_no.                                   | number of cells added per well            |        |         |         |
| culture_time                               | culture/incubation time after addtion of virus and cells            | hour       |         | just enter number, transfer to hours        |
| read_out                                   | method of assay result read out            |        | CPE, plaque, or focus        |         |
| measurement1                               |             |        |         |e. g. 50% neutralization titer, 80% neutralization titer|
| measurement2                               |             |        | NT50, NT80, NT90        |         |
| result_calculation_method                  |             |        |         |e. g. Spearman-Karber method|
| tool                                       | software used |        |         |e. g. R package|
| cutoff titer                               |             |        |         |         |
| treatment of negative values               |             |        |         |         |
| treatment of values above highest dilution |             |        |         |         |
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |

### [`assay_pseudovirus`](/Jefflier/covid-drdb-payload/blob/master/tables/vaccines.csv)
| Column name                                | Description | Format | Default | Comment |
|--------------------------------------------|-------------|--------|---------|---------|
| ref_name                                   | Ref ID      |        |         |         |
| assay_name                                 |             |        | pseudovirus |         |
| backbone                                   |             |        | VSV, HIV, lentivirus |         |
| cell line                                  | cell line name            |        |         |         |
| cell line ref.                             | cell line reference number            |   'NULL'     |         |         |
| LOD_low                                    | starting dilution            |        |         | do not account for further dilution after adding of virus    |
| LOD_high                                   | highest dilution            |        |         |         |
| dilution_fold                              |             |        |         |         |
| dilutions                                  | number of dilutions performed            |        |         |         |
| Vol. of serum dilution per well (μL)       |             |        |         |         |
| virus_amount                               |             | TCID50 or CCID50, or PFU       |         |         |
| cell_no.                                   |             |        |         |         |
| culture_time                               |             | hour       |         | just enter number, transfer to hours        |
| read_out                                   | method of assay result read out            |        | firefly luciferase, GFP    |         |
| measurement1                               |             |        |         |         |
| measurement2                               |             |        | NT50, NT80, NT90        |         |
| result_calculation_method                  |             |        |         |e. g. four-parameter non-linear regression|
| tool                                       | software used |        |         |e. g. GraphPad Prism |
| cutoff titer                               |             |        |         |         |
| treatment of negative values               |             |        |         |         |
| treatment of values above highest dilution |             |        |         |         |
| operator     |             | `Xxx Xxxxxx`                  |        |Spell your name                                 |

### [`中文`]
# 元数据表清单

包含以下表格：

- [`articles`](#articles)
- [`isolates`](#isolates)
- [`variants`](#variants)
- [`isolate_mutations`](#isolate_mutations)
- [`vaccines`](#vaccines)
- [`subjects`](#subjects)
- [`assay_live_virus`](#assay_live_virus)
- [`assay_pseudovirus`](#assay_pseudovirus)

---

## articles 表

关于如何创建新的 RefID，请参考：[如何命名新的文章 RefID](https://github.com/Jefflier/covid-drdb-payload/wiki/Name-a-new-article,-RefID)

| 列名           | 描述             | 格式                         | 默认值   | 备注 |
|----------------|------------------|------------------------------|----------|------|
| **ref_name**   | 引用ID           | 第一作者姓名+年份+(a/b等后缀) |          | 如 Cao22a, Yang25 |
| doi            | DOI编号          |                              |          | 如 10.1038/s41422-021-00514-9 |
| url            | 链接             |                              |          | 如果没有 DOI，请提供 URL |
| first_author   | 第一作者         | 姓, 首字母（不带点）         | NULL     | 如 Cao |
| year           | 年份             | `YYYY`                       |          | 如 2022 |
| date_added     | 添加日期         | `YYYY-MM-DD`                 |          | 如 2025/06/25 |
| date_updated   | 更新日期         | `YYYY-MM-DD`                 | NULL     |      |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

---

## isolates 表

[`isolates.d`](https://github.com/Jefflier/covid-drdb-payload/tree/master/tables/isolates.d) 用于按研究组织病毒株文件，所有文件将合并为 `isolates.csv`。

> 每条中和数据都应关联一个 **isolate**。  
> isolate 名称代表一组突变，可能属于某一变异株（variant）。

查找顺序如下：

1. **GISAID/GenBank**：若论文提供 ID，直接填写；
2. **突变列表**：若无数据库 ID，可填写文中列出的突变（需格式转换）；
3. **共识序列**：仅提供变异株名的情况，请使用如 “XBB Spike” 或 “XBB full genome”。

| 列名           | 描述                     | 格式  | 默认值 | 备注 |
|----------------|--------------------------|-------|--------|------|
| **iso_name**   | 病毒株名称               |       |        | 如 XBB Spike, S:136Y |
| var_name       | 变异株名                 |       | NULL   | 对应 variants 表 |
| site_directed  | 是否定点突变             |       | FALSE  | 实验构建的填 TRUE，其他为 FALSE |
| gisaid_id      | GISAID 编号（去掉前缀）  |       | NULL   | 如 2158617 |
| genbank_accn   | GenBank 编号             |       | NULL   | 如 LC644163 |
| sra_accn       | SRA 数据库编号           |       | NULL   | 如 MW822592.1 |
| expandable     | 是否可扩展               |       | TRUE   | 非SARS-CoV-2可设为 FALSE |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

---

## variants 表

| 列名                   | 描述                                       | 格式 | 默认值 | 备注 |
|------------------------|--------------------------------------------|------|--------|------|
| var_name               | 变异株名称（[命名规则](https://github.com/Jefflier/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations#naming-rules)） |      |        |      |
| as_wildtype            | 是否作为野生型（对照）                     |      | TRUE   | 多数为 TRUE |
| consensus_availability | 是否有共识序列                             |      | FALSE  | 多数为 FALSE |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

---

## isolate_mutations 表

> 本表不需你手动填写，需配合 `isolates` 中新增内容由 `isolate_mutations.d` 自动生成。

| 列名         | 描述                 | 格式 | 默认值 | 备注 |
|--------------|----------------------|------|--------|------|
| **iso_name** | 病毒株名称           |      |        |      |
| gene         | 基因名               |      |        |      |
| position     | 氨基酸位置           |      |        |      |
| amino_acid   | 氨基酸（单字母）     |      |        | 插入：ins，缺失：del，终止：stop |
| count        |                      | NULL |        |      |
| total        |                      | NULL |        |      |

---

## vaccines 表

> 只需填写 `vaccine_name` 一列，其他信息可补充。

| 列名             | 描述                    | 格式 | 默认值 | 备注 |
|------------------|-------------------------|------|--------|------|
| **vaccine_name** | 疫苗名称                |      |        | 如 BNT162b2 |
| vaccine_type     | 疫苗类型                | mRNA, 病毒载体, 蛋白亚单位, 灭活病毒, 混合, DNA |        |      |
| developer        | 开发机构                |      |        | 如 Moderna |
| developer_country| 所在国家                |      |        | 如 美国 |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

---

## [`subjects`](/Jefflier/covid-drdb-payload/blob/master/tables/subjects)

| 列名              | 描述                                      | 格式     | 默认值  | 备注                              |
|-------------------|-------------------------------------------|----------|---------|-----------------------------------|
| ref_name          | 引用编号（RefID）                         |          |         |                                   |
| subject_name      | 来自 `subject_plasma` 表中的受试者名称   |          |         |                                   |
| subject_species   | 受试者物种                                |          | Human   |                                   |
| birth_year        | 出生年份（计算方式：血浆采集年份 - 年龄） |          | `NULL`  | 可根据年龄和采样年份反推         |
| age               | 年龄                                      |          | `NULL`  | 单位为岁（years）                 |
| gender            | 性别                                      |          | `NULL`  | 如 Male, Female                   |
| underlying disease| 基础疾病                                  |          | `NULL`  | 如有高血压、糖尿病可填写         |
| BMI               | 身体质量指数                              |          | `NULL`  | 体重(kg)/身高²(m²)                |
| num_subjects      | 受试者人数                                |          | 1       | 单个记录对应多少人（通常为 1）   |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

## assay_live_virus 表（真实病毒中和实验）

信息常出现在**方法**或补充材料中：

| 列名                                 | 描述                                   | 格式 | 默认值 | 备注 |
|--------------------------------------|----------------------------------------|------|--------|------|
| ref_name                             | 引用ID                                 |      |        |      |
| assay_name                           | 实验方法名称                               |      | live_virus |     |
| cell line                            | 使用细胞系名称                         |      |        | 如 Vero |
| cell line ref.                       | 细胞系参考                             |      | NULL   | 如 ATCC |
| LOD_low                              | 起始稀释倍数                           |      | NULL   |      |
| LOD_high                             | 最高稀释倍数                           |      |        |      |
| dilution_fold                        | 稀释倍数                               |      |        |      |
| dilutions                            | 稀释次数                               |      |        |      |
| Vol. of serum dilution per well (μL) | 每孔血清体积（μL）                     |      |        |      |
| virus_amount                         | 每孔病毒量                             | TCID50, PFU等 |     |      |
| cell_no.                             | 每孔细胞数                             |      |        |      |
| culture_time                         | 培养时间（小时）                       | 小时 |        | 只填数字 |
| read_out                             | 结果读取方式                           |      | CPE, plaque等 |
| measurement1                         | 指标1                                  |      |        | 如 50%中和滴度 |
| measurement2                         | 指标2                                  |      | NT50 等 |
| result_calculation_method            | 计算方法                               |      |        | 如 Spearman-Karber |
| tool                                 | 使用软件                               |      |        | 如 R package |
| cutoff titer                         | 阈值                                   |      |        |      |
| treatment of negative values         | 阴性处理方式                           |      |        |      |
| treatment of values above highest dilution | 超值处理方式                      |      |        |      |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

---

## assay_pseudovirus 表（假病毒中和实验）

| 列名                                 | 描述                                   | 格式 | 默认值 | 备注 |
|--------------------------------------|----------------------------------------|------|--------|------|
| ref_name                             | 引用ID                                 |      |        |      |
| assay_name                           | 实验方法名称                               |      | pseudovirus |
| backbone                             | 病毒载体                               | VSV, HIV等 |     |      |
| cell line                            | 使用细胞系                             |      |        |      |
| cell line ref.                       | 参考编号                               | NULL |        |      |
| LOD_low                              | 起始稀释倍数                           |      |        |      |
| LOD_high                             | 最高稀释倍数                           |      |        |      |
| dilution_fold                        | 每次稀释倍数                           |      |        |      |
| dilutions                            | 稀释次数                               |      |        |      |
| Vol. of serum dilution per well (μL) | 每孔血清体积                           |      |        |      |
| virus_amount                         | 加入病毒量                             | TCID50, PFU 等 |     |      |
| cell_no.                             | 加入细胞数量                           |      |        |      |
| culture_time                         | 培养时间（小时）                       | 小时 |        |      |
| read_out                             | 读取方法                               |      |  |如 firefly luciferase
| measurement1                         | 指标1                                  |      |        |      |
| measurement2                         | 指标2                                  |      | NT50 等 |
| result_calculation_method            | 计算方法                               |      |        | 如 四参数非线性回归 |
| tool                                 | 软件名称                               |      |        | 如 GraphPad Prism |
| cutoff titer                         | 判定阈值                               |      |        |      |
| treatment of negative values         | 阴性值处理                             |      |        |      |
| treatment of values above highest dilution | 超值处理方式                      |      |        |      |
| operator       | 操作者姓名       | `Xxx Xxxxxx`                 |          | 请拼写出你的全名 |

