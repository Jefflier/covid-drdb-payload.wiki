## List of metadata tables
## - [`中文`](#中文)
- [`articles`](#articles)
- [`isolates`](#isolates)
- [`variants`](#variants)
- [`isolate_mutations`](#isolate_mutations)
- [`vaccines`](#vaccines)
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
| var_name     |                                             |        | `NULL`  | Please see `variants` table.   e. g. Delta, Omicron/BA.5                                |
| site_directed|Site-directed mutagenesis indicator|        |         | `TRUE` for virus with single mutation created in lab, else `FALSE`, mostly FALSE|
| gisaid_id    | GISAID ID **without** the prefix `EPI_ISL_` |        | `NULL`  |e. g. 2158617|
| genbank_accn | Genbank accession number                    |        | `NULL`  |LC644163|
| sra_accn     | SRA accession number                        |        | `NULL`  |MW822592.1|
| expandable   |                                             |        |         | `TRUE` for most case; `FALSE` for non-SARS-CoV-2 viruses           |


### [`variants`](/Jefflier/covid-drdb-payload/blob/master/tables/variants.csv)

| Column name            | Description                                                                                                       | Format | Default | Comment |
|------------------------|-------------------------------------------------------------------------------------------------------------------|--------|---------|---------|
| var_name               | Variant name ([naming rules](/Jefflier/covid-drdb-payload/wiki/Record-Variants,-isolates,-and-mutations#naming-rules)) |        |         |         |
| as_wildtype            | `TRUE` if this variant should be treated as a wild type; else `FALSE`                                             |        |         |mostly TRUE|
| consensus_availability |                                                                                                                   |        | `FALSE` |mostly FALSE|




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
| developer| Company or institution name                                                                                                                                                                                     |        |         |e. g. Moderna|
| developer_country| Country name of Company |        |         |e. g. United States|
| st_shot|           |        |         |         |
| priority|          |        |         |         |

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
