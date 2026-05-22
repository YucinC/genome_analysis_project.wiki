## 7. Tn-seq fitness analysis

### 7.1 Overview

Tn-seq analysis was performed to compare mutant insertion abundance across different growth conditions. Unlike RNA-seq, which measures gene expression, Tn-seq measures the relative abundance of transposon insertion mutants. Therefore, the DESeq2 analysis in this section should be interpreted as a mutant abundance or fitness-related analysis, not as a transcriptional expression analysis.

The overall Tn-seq workflow consisted of five main steps:

1. Trimming Tn-seq reads to remove barcode/adaptor-related sequence.
2. Mapping trimmed reads to the Canu assembly using `Bowtie2`.
3. Summarizing mapping quality after trimming.
4. Counting insertions at gene level using HTSeq-count.
5. Performing differential mutant abundance analysis using DESeq2.

The main biological interpretation is:

| Tn-seq DESeq2 result | Interpretation |
|---|---|
| Higher mutant abundance | Mutants are more abundant in the numerator condition |
| Lower mutant abundance | Mutants are depleted in the numerator condition |
| Significantly lower mutant abundance | Disruption of this gene may reduce fitness in the numerator condition |

For example, in the comparison `Serum_vs_BHI`, a negative log2 fold change means that mutants disrupted in that gene are less abundant in serum than in BHI. This may suggest that the gene is more important for fitness or survival in serum.

The Tn-seq analysis included three conditions:

| Dataset | Condition |
|---|---|
| `Tn-Seq_BHI` | Laboratory rich medium |
| `Tn-Seq_HSerum` | Heat-treated serum |
| `Tn-Seq_Serum` | Human serum |

The main pairwise comparisons were:

| Comparison | Interpretation of positive log2FC |
|---|---|
| `Serum_vs_BHI` | Higher mutant abundance in serum than BHI |
| `HSerum_vs_BHI` | Higher mutant abundance in heat-treated serum than BHI |
| `Serum_vs_HSerum` | Higher mutant abundance in serum than heat-treated serum |

---

### 7.2 Read trimming and read-structure inspection

An initial attempt to map the downloaded Tn-seq reads directly, or to process them like ordinary short reads, gave very poor mapping results. This suggested that the raw Tn-seq reads contained transposon-, barcode-, or adaptor-associated sequence that had to be removed before genomic alignment.

The original/general mapping command could therefore not be directly applied to our downloaded reads without Tn-seq-specific preprocessing. We did not assume that the original study was wrong. Instead, because the exact plasmid/transposon sequence used in the original experiment was not directly available to us, and because sequence information from related plasmids such as pGPA1 or the original delivery plasmid did not directly match the observed read structure, the trimming strategy was inferred from the reads themselves.

The raw read structure was checked by extracting sequences from FASTQ files, inspecting the first bases, summarizing common 5' prefixes, and searching for the putative transposon sequence or its reverse complement. Representative commands were:

```bash
zcat sample.fastq.gz | awk 'NR % 4 == 2' | head -20
zcat sample.fastq.gz | awk 'NR % 4 == 2 {print substr($0,1,12)}' | sort | uniq -c | sort -nr | head
zcat sample.fastq.gz | awk 'NR % 4 == 2' | grep -c 'PUTATIVE_TRANSPOSON_SEQUENCE'
```

Based on this inspection, the final trimming strategy removed the first 6 bp from the 5' end and trimmed the putative transposon sequence from the 3' end.

The key trimming parameters were:

```bash
TRANSPOSON_SEQ="ACAGGTTGGATGATAAGTCCCCGGTCT"

cutadapt \
    -u 6 \
    -a "$TRANSPOSON_SEQ" \
    --discard-untrimmed \
    -m 15
```

The meaning of the main parameters was:

| Parameter | Meaning |
|---|---|
| `-u 6` | Remove the first 6 bp from the 5' end |
| `-a "$TRANSPOSON_SEQ"` | Trim the specified 3' adapter/transposon-related sequence |
| `--discard-untrimmed` | Keep only reads containing the expected trimming sequence |
| `-m 15` | Discard reads shorter than 15 bp after trimming |

After trimming, Bowtie2 mapping rates improved to approximately 73-84% across samples, supporting the trimming strategy while leaving the exact transposon identity as a limitation.

---

### 7.3 Mapping trimmed Tn-seq reads using Bowtie2

Trimmed Tn-seq reads were mapped to the Canu assembly using `Bowtie2`. Bowtie2 was used instead of BWA in the final Tn-seq workflow because the trimmed Tn-seq reads are short and require more sensitive control of short-read alignment parameters.

The key Bowtie2 mapping parameters were:

```bash
bowtie2 \
    --end-to-end \
    -N 0 \
    -L 8 \
    -x "$INDEX_PREFIX" \
    -U "$FASTQ" \
    -p "$THREADS"
```

The most important parameters were:

| Parameter | Meaning |
|---|---|
| `--end-to-end` | Require the full read to align from one end to the other |
| `-N 0` | Allow no mismatches in the seed alignment |
| `-L 8` | Use a short seed length of 8 bp, suitable for short trimmed reads |
| `-U "$FASTQ"` | Input single-end trimmed Tn-seq reads |
| `-p "$THREADS"` | Use multiple CPU threads |

The Bowtie2 output was sorted using `samtools sort`:

```bash
samtools sort \
    -@ "$THREADS" \
    -m 1G
```

After mapping, BAM file integrity was checked using:

```bash
samtools quickcheck -v
```

Mapping statistics were generated using:

```bash
samtools flagstat
samtools idxstats
```

---

### 7.4 Mapping quality after trimming

After trimming, mapping rates were much higher than before trimming. The final mapping rate summary was:

| Condition | Sample | Total reads | Mapped reads | Mapping rate (%) |
|---|---:|---:|---:|---:|
| `Tn-Seq_BHI` | `ERR1801012` | 6,611,322 | 4,868,137 | 73.63 |
| `Tn-Seq_BHI` | `ERR1801013` | 6,375,076 | 4,687,731 | 73.53 |
| `Tn-Seq_BHI` | `ERR1801014` | 6,298,506 | 4,606,317 | 73.13 |
| `Tn-Seq_HSerum` | `ERR1801009` | 7,508,596 | 6,221,376 | 82.86 |
| `Tn-Seq_HSerum` | `ERR1801010` | 6,750,584 | 5,515,591 | 81.71 |
| `Tn-Seq_HSerum` | `ERR1801011` | 6,760,994 | 5,662,833 | 83.76 |
| `Tn-Seq_Serum` | `ERR1801006` | 6,918,570 | 5,567,102 | 80.47 |
| `Tn-Seq_Serum` | `ERR1801007` | 7,743,586 | 5,942,506 | 76.74 |
| `Tn-Seq_Serum` | `ERR1801008` | 4,213,055 | 3,149,758 | 74.76 |

The improved mapping rates indicated that trimming successfully removed non-genomic or transposon-associated sequence that interfered with alignment. Therefore, the trimmed Tn-seq reads were used for downstream insertion counting and DESeq2 analysis.

The mapping rates after trimming were consistently above 70% for all Tn-seq samples. This supports that the observed read-structure-based trimming removed sequence that interfered with alignment to the Canu assembly.

---

### 7.5 Counting insertion abundance

Two counting strategies were considered during the Tn-seq workflow:

1. Counting mapped reads in fixed 25 bp genomic windows.
2. Counting reads assigned to annotated genes using HTSeq-count.

The final DESeq2 analysis used gene-level HTSeq-count output. The 25 bp window strategy was useful as an intermediate way to summarize local insertion density across the genome, while HTSeq-count provided a gene-level count table that could be directly used for DESeq2.

#### 25 bp window counting

For the window-based analysis, the genome was divided into 25 bp windows:

```bash
WINDOW_SIZE=25
```

The genome windows were generated from the indexed Canu assembly. Mapped reads were assigned to windows based on their mapping position:

```bash
start=int((pos-1)/W)*W
end=start+W
```

This produced a count table with one row per 25 bp genomic window per sample.

The window-based approach was useful for checking local insertion distribution, but the final differential analysis focused on gene-level counts.

#### Window-to-gene annotation

To connect genomic windows to genes, 25 bp windows were intersected with Prokka CDS annotations. Since GFF uses 1-based inclusive coordinates and BED uses 0-based half-open coordinates, the CDS features were converted as follows:

```bash
BED_start = GFF_start - 1
BED_end   = GFF_end
```

The key overlap command was:

```bash
bedtools intersect \
    -a windows.bed \
    -b genes.bed \
    -wo
```

For windows overlapping multiple genes, the gene with the largest overlap was selected. This produced a window-to-gene annotation table.

---

### 7.6 Gene-level counting using HTSeq-count

The final Tn-seq DESeq2 analysis used gene-level HTSeq-count files. Similar to the RNA-seq workflow, HTSeq-count assigned mapped reads to annotated features from the Canu Prokka GFF file.

The Tn-seq HTSeq-count summary showed that only a small fraction of reads were assigned directly to annotated genes. This is expected because Tn-seq reads represent insertion sites rather than conventional gene expression reads, and many reads may fall outside annotated CDS features or fail the exact feature assignment rules.

The HTSeq-count summary was:

| Dataset | Sample | Total reads | Assigned to genes | Nonzero genes | Assigned rate (%) |
|---|---:|---:|---:|---:|---:|
| `Tn-Seq_BHI` | `ERR1801012_pass` | 6,840,756 | 66,578 | 357 | 0.97 |
| `Tn-Seq_BHI` | `ERR1801013_pass` | 6,522,419 | 64,381 | 580 | 0.99 |
| `Tn-Seq_BHI` | `ERR1801014_pass` | 6,438,334 | 58,003 | 472 | 0.90 |
| `Tn-Seq_HSerum` | `ERR1801009_pass` | 7,683,829 | 95,329 | 486 | 1.24 |
| `Tn-Seq_HSerum` | `ERR1801010_pass` | 6,962,156 | 44,185 | 283 | 0.63 |
| `Tn-Seq_HSerum` | `ERR1801011_pass` | 6,934,931 | 113,321 | 670 | 1.63 |
| `Tn-Seq_Serum` | `ERR1801006_pass` | 7,430,688 | 72,966 | 440 | 0.98 |
| `Tn-Seq_Serum` | `ERR1801007_pass` | 7,902,676 | 60,174 | 653 | 0.76 |
| `Tn-Seq_Serum` | `ERR1801008_pass` | 4,848,177 | 58,619 | 334 | 1.21 |

The assigned rate here should not be interpreted in the same way as RNA-seq counting efficiency. In RNA-seq, reads are expected to originate from expressed genes. In Tn-seq, the reads represent transposon insertion events, and the biological signal depends on insertion abundance across mutants rather than transcript abundance.

---

### 7.7 DESeq2 analysis of Tn-seq insertion counts

DESeq2 was used to compare gene-level mutant insertion abundance across the three Tn-seq conditions. The count matrix was built from HTSeq-count output files.

Before DESeq2 analysis, HTSeq summary rows were removed:

```r
df <- df[!grepl("^__", df$gene_id), ]
```

Feature identifiers were cleaned to improve matching with Prokka annotation:

```r
gene_id <- clean_htseq_gene_id(gene_id)
```

Low-count genes were filtered using:

```r
keep <- rowSums(count_matrix) >= 10
count_matrix_filtered <- count_matrix[keep, ]
```

The DESeq2 model design was:

```r
design = ~ condition
```

This means that insertion abundance was modeled as a function of the experimental condition.

The three pairwise comparisons were:

```r
Serum_vs_BHI    = c("condition", "Tn-Seq_Serum", "Tn-Seq_BHI")
HSerum_vs_BHI   = c("condition", "Tn-Seq_HSerum", "Tn-Seq_BHI")
Serum_vs_HSerum = c("condition", "Tn-Seq_Serum", "Tn-Seq_HSerum")
```

The interpretation of log2 fold change was:

| Direction | Interpretation |
|---|---|
| `log2FoldChange > 0` | Higher mutant/insertion abundance in the numerator condition |
| `log2FoldChange < 0` | Lower mutant/insertion abundance in the numerator condition |

The significance threshold was:

```r
padj < 0.05
abs(log2FoldChange) >= 1
```

Features passing this threshold were classified as:

| Category | Criteria | Interpretation |
|---|---|---|
| Higher mutant abundance | `padj < 0.05` and `log2FoldChange >= 1` | Mutants are enriched in the numerator condition |
| Lower mutant abundance | `padj < 0.05` and `log2FoldChange <= -1` | Mutants are depleted in the numerator condition |
| Not significant | Other features | No significant change under the selected thresholds |

A significantly lower mutant abundance may indicate that disruption of the corresponding gene reduces fitness in the numerator condition.

---

### 7.8 Annotation of Tn-seq DESeq2 results

The DESeq2 output initially used internal feature IDs derived from HTSeq-count. These IDs were matched to the Prokka annotation table from the same Canu assembly.

The main matching key was:

```r
HTSeq feature ID -> Prokka locus_tag
```

The annotation table was used to add:

| Annotation field | Meaning |
|---|---|
| `gene_name` | Gene name from Prokka, if available |
| `product_name` | Functional product description |
| `product_short` | Shortened function label for plotting |
| `COG` | COG category, if available |
| `EC_number` | Enzyme Commission number, if available |

The internal DESeq2 row names were kept as locus tags because they are stable and unique. However, the final output tables and plot labels used gene names and product descriptions when available.

If a gene name was missing, the product description was used as a fallback. If both gene name and product description were missing, the locus tag was retained.

The main output tables were:

| Output file | Content |
|---|---|
| `sample_metadata.csv` | Sample and condition information |
| `raw_count_matrix_gene_name_annotated.csv` | Raw count matrix with annotation |
| `normalized_counts_gene_name_annotated.csv` | DESeq2-normalized counts with annotation |
| `deseq2_size_factors.csv` | Size factors used by DESeq2 |
| `HTSeq_trimmed_Tnseq_DESeq2_result_summary.csv` | Summary of all pairwise comparisons |
| `*_HTSeq_trimmed_DESeq2_results_annotated.csv` | Full annotated result table for each comparison |
| `*_HTSeq_trimmed_significant_padj0.05_log2FC1_annotated.csv` | Significant features for each comparison |
| `*_HTSeq_trimmed_top20_by_padj_annotated.csv` | Top 20 features ranked by adjusted p-value |
| `*_HTSeq_trimmed_labeled_genes_in_plots.csv` | Genes selected for plot labels |

---

### 7.9 Sample-level quality assessment

Variance-stabilizing transformation was applied before sample-level visualization:

```r
vsd <- vst(dds, blind = FALSE)
```

The transformed insertion count matrix was used for PCA and sample distance analysis.

#### PCA plot

PCA was used to inspect whether Tn-seq samples separated by condition and whether replicates were consistent.

![tnseq_pca](images/PCA_plot_HTSeq_trimmed_Tnseq_labeled.png)

The PCA plot was used as a sample-level check of the VST-transformed insertion-count profiles. Separation by condition indicates that mutant abundance patterns differed among BHI, heat-treated serum, and serum samples.

#### Sample distance heatmap

A sample distance heatmap was generated from the VST-transformed insertion count matrix. This plot was used to evaluate replicate similarity and possible outliers.

![tnseq_sample_distance](images/Sample_distance_heatmap_HTSeq_trimmed_Tnseq.png)

The sample distance heatmap provided a complementary QC view. Samples with smaller distances have more similar insertion-count profiles, and condition-level clustering supports the pairwise DESeq2 comparisons.

---

### 7.10 Pairwise DESeq2 results

The three pairwise comparisons were analyzed separately:

1. `Serum_vs_BHI`
2. `HSerum_vs_BHI`
3. `Serum_vs_HSerum`

For each comparison, MA plots and volcano plots were generated. The plots used gene name and product/function labels when available.

---

#### 7.10.1 Serum vs BHI

This comparison tests which insertion mutants differ in abundance between serum and BHI. In this Tn-seq insertion-count analysis, positive log2 fold change means higher mutant/insertion abundance in serum, while negative log2 fold change means lower mutant/insertion abundance in serum.

| log2FC direction | Interpretation |
|---|---|
| `log2FoldChange > 0` | Mutants are more abundant in serum |
| `log2FoldChange < 0` | Mutants are less abundant in serum |

Using `padj < 0.05` and `abs(log2FoldChange) >= 1`, this comparison identified 47 significant features: 23 with higher mutant abundance in serum and 22 with lower mutant abundance in serum. The lower-abundance group is the main candidate set for reduced fitness in serum, because disruption of these genes may make mutants less competitive in the numerator condition.

| Gene/feature | Product | log2FC | padj | Tn-seq direction |
|---|---|---:|---:|---|
| `dgaR_2` | Transcriptional regulatory protein DagR | -5.61 | 8.9e-93 | Lower mutant abundance |
| `manZ_4` | PTS system mannose-specific EIID component | -5.17 | 7.2e-55 | Lower mutant abundance |
| `dacA` | D-alanyl-D-alanine carboxypeptidase DacA | 2.37 | 4.0e-39 | Higher mutant abundance |
| `purA` | Adenylosuccinate synthetase | -9.90 | 5.7e-32 | Lower mutant abundance |
| `hypothetical protein` | hypothetical protein | 1.65 | 7.4e-30 | Higher mutant abundance |
| `Alpha-monoglucosyldiacylglycerol synthase` | Alpha-monoglucosyldiacylglycerol synthase | 2.78 | 1.6e-10 | Higher mutant abundance |

The strongest serum-depleted mutant signals included `dgaR_2`, `manZ_4`, and `purA`. These annotations suggest possible roles for transcriptional regulation, carbohydrate transport through the mannose PTS system, and purine biosynthesis during serum growth. In contrast, mutants in genes such as `dacA` were more abundant in serum, so these should not be interpreted as reduced-fitness candidates for serum under this comparison.

![tnseq_serum_vs_bhi_ma](images/Serum_vs_BHI_HTSeq_trimmed_MA_plot_annotated.png)

![tnseq_serum_vs_bhi_volcano](images/Serum_vs_BHI_HTSeq_trimmed_volcano_plot_annotated.png)
---

#### 7.10.2 Heat-treated serum vs BHI

This comparison tests which insertion mutants differ in abundance between heat-treated serum and BHI. Positive log2 fold change means higher mutant/insertion abundance in heat-treated serum, while negative log2 fold change means lower mutant/insertion abundance in heat-treated serum.

| log2FC direction | Interpretation |
|---|---|
| `log2FoldChange > 0` | Mutants are more abundant in heat-treated serum |
| `log2FoldChange < 0` | Mutants are less abundant in heat-treated serum |

Using `padj < 0.05` and `abs(log2FoldChange) >= 1`, this comparison identified 42 significant features: 18 with higher mutant abundance in heat-treated serum and 23 with lower mutant abundance in heat-treated serum. Genes with significantly lower mutant abundance may represent functions needed for fitness in heat-treated serum compared with BHI.

| Gene/feature | Product | log2FC | padj | Tn-seq direction |
|---|---|---:|---:|---|
| `dgaR_2` | Transcriptional regulatory protein DagR | -5.41 | 1.7e-86 | Lower mutant abundance |
| `hypothetical protein` | hypothetical protein | 2.70 | 2.9e-81 | Higher mutant abundance |
| `manZ_4` | PTS system mannose-specific EIID component | -5.54 | 3.1e-63 | Lower mutant abundance |
| `dacA` | D-alanyl-D-alanine carboxypeptidase DacA | 2.93 | 1.2e-60 | Higher mutant abundance |
| `purA` | Adenylosuccinate synthetase | -15.13 | 2.4e-25 | Lower mutant abundance |
| `Alpha-monoglucosyldiacylglycerol synthase` | Alpha-monoglucosyldiacylglycerol synthase | 3.79 | 2.3e-20 | Higher mutant abundance |

The pattern was similar to Serum vs BHI for several top genes. Mutants disrupted in `dgaR_2`, `manZ_4`, and `purA` were also depleted in heat-treated serum, suggesting that these fitness effects may reflect serum medium conditions that remain after heat treatment, such as nutrient availability or non-heat-labile stress. Genes with higher mutant abundance, such as `dacA`, should be interpreted as enriched mutants rather than candidate required genes for heat-treated serum fitness.

![tnseq_hserum_vs_bhi_ma](images/HSerum_vs_BHI_HTSeq_trimmed_MA_plot_annotated.png)

![tnseq_hserum_vs_bhi_volcano](images/HSerum_vs_BHI_HTSeq_trimmed_volcano_plot_annotated.png)
---

#### 7.10.3 Serum vs heat-treated serum

This comparison tests which insertion mutants differ between untreated serum and heat-treated serum. Positive log2 fold change means higher mutant/insertion abundance in untreated serum, while negative log2 fold change means lower mutant/insertion abundance in untreated serum.

| log2FC direction | Interpretation |
|---|---|
| `log2FoldChange > 0` | Mutants are more abundant in untreated serum |
| `log2FoldChange < 0` | Mutants are less abundant in untreated serum |

Using `padj < 0.05` and `abs(log2FoldChange) >= 1`, this comparison identified 28 significant features: 17 with higher mutant abundance in untreated serum and 10 with lower mutant abundance in untreated serum. Features with lower mutant abundance in untreated serum may point to functions that are more important when heat-sensitive serum components are still active.

| Gene/feature | Product | log2FC | padj | Tn-seq direction |
|---|---|---:|---:|---|
| `hypothetical protein` | hypothetical protein | -1.05 | 4.6e-11 | Lower mutant abundance |
| `ybhL` | Inner membrane protein YbhL | -22.39 | 3.2e-08 | Lower mutant abundance |
| `pyrF` | Orotidine 5'-phosphate decarboxylase | 22.11 | 4.9e-08 | Higher mutant abundance |
| `hypothetical protein` | hypothetical protein | -22.94 | 1.4e-07 | Lower mutant abundance |
| `hypothetical protein` | hypothetical protein | -22.96 | 1.1e-06 | Lower mutant abundance |
| `pyrDA` | Dihydroorotate dehydrogenase A | -22.78 | 1.1e-06 | Lower mutant abundance |

The untreated-serum comparison highlighted several genes with very large fold changes but relatively low mean counts, so these candidates should be interpreted cautiously. Depletion of mutants in `ybhL` and `pyrDA` suggests possible roles for membrane-associated functions and pyrimidine metabolism in untreated serum relative to heat-treated serum. The higher abundance of `pyrF` mutants in untreated serum means that this signal is not evidence for reduced serum fitness for that gene.

![tnseq_serum_vs_hserum_ma](images/Serum_vs_HSerum_HTSeq_trimmed_MA_plot_annotated.png)

![tnseq_serum_vs_hserum_volcano](images/Serum_vs_HSerum_HTSeq_trimmed_volcano_plot_annotated.png)
---

### 7.11 Biological interpretation of Tn-seq results

Tn-seq identifies genes where disruption changes mutant abundance under different conditions. In this analysis, genes with significantly lower mutant abundance in serum are candidate fitness genes for growth or survival in serum. These genes may be involved in nutrient acquisition, stress response, cell envelope maintenance, metabolism, or resistance to serum-associated stress.

Across both Serum vs BHI and HSerum vs BHI, `dgaR_2`, `manZ_4`, and `purA` were among the strongest depleted mutant signals. `dgaR_2` encodes a DagR-family transcriptional regulator, suggesting that regulatory changes may affect serum fitness. `manZ_4` encodes a mannose-specific PTS component, linking carbohydrate uptake or transport to mutant survival. `purA` encodes adenylosuccinate synthetase, and its depletion is consistent with purine biosynthesis being important under serum-related conditions.

Heat-treated serum was included to help distinguish general serum medium effects from effects that may depend on heat-sensitive serum components. The overlap between Serum vs BHI and HSerum vs BHI suggests that part of the Tn-seq signal reflects serum-associated nutrient or stress conditions that remain after heat treatment. The Serum vs HSerum comparison was smaller, but candidates such as `ybhL` and `pyrDA` may represent functions that differ between untreated and heat-treated serum.

Because this is insertion-count analysis, genes with positive log2 fold change are not interpreted as upregulated genes. They indicate mutants that were more abundant in the numerator condition. The most direct reduced-fitness candidates are genes with significant negative log2 fold change in the condition of interest.

---

### 7.12 Integration with RNA-seq results

RNA-seq and Tn-seq provide complementary views of the serum response. RNA-seq identifies genes that are transcriptionally responsive to serum, while Tn-seq identifies genes whose disruption changes mutant abundance and therefore may affect fitness in serum.

A particularly strong candidate pattern is a gene that is upregulated in serum by RNA-seq but depleted in serum by Tn-seq. This suggests that the gene is both transcriptionally induced and functionally important under serum conditions. Genes depleted by Tn-seq but not induced by RNA-seq may still be important for fitness, but their importance may come from constitutive activity, post-transcriptional regulation, or pathway context. Genes induced by RNA-seq but not depleted by Tn-seq may be part of the response without being individually required under the tested condition.

Using the local RNA-seq Serum vs BH table and the Tn-seq Serum vs BHI table, seven genes matched the strongest combined pattern:

| Gene | RNA-seq log2FC Serum/BH | Tn-seq log2FC Serum/BHI | Product | Interpretation |
|---|---:|---:|---|---|
| `purA` | 1.70 | -9.90 | Adenylosuccinate synthetase | Induced in serum and mutant depleted in serum |
| `purQ` | 9.17 | -12.54 | Phosphoribosylformylglycinamidine synthase subunit PurQ | Induced in serum and mutant depleted in serum |
| `rpoN1` | 2.14 | -2.94 | RNA polymerase sigma-54 factor 1 | Induced in serum and mutant depleted in serum |
| `brnQ_1` | 2.54 | -1.99 | Branched-chain amino acid transport system carrier protein | Induced in serum and mutant depleted in serum |
| `pyrC` | 1.65 | -10.35 | Dihydroorotase | Induced in serum and mutant depleted in serum |
| `purH` | 8.32 | -4.93 | Bifunctional purine biosynthesis protein PurH | Induced in serum and mutant depleted in serum |
| `menE` | 1.74 | -1.72 | 2-succinylbenzoate--CoA ligase | Induced in serum and mutant depleted in serum |

This overlap highlights nucleotide biosynthesis genes (`purA`, `purQ`, `purH`, and `pyrC`), the sigma factor `rpoN1`, a branched-chain amino acid transporter (`brnQ_1`), and `menE` as candidate serum-response fitness genes. These genes are good follow-up candidates because the RNA-seq and Tn-seq evidence point in complementary directions: increased transcript abundance in serum and reduced mutant abundance when disrupted.

Some Tn-seq-depleted genes, including `dgaR_2`, `manZ_4`, and `ybhL`, were not among the serum-induced RNA-seq hits. These may still be important for serum fitness, but their contribution may not require transcriptional induction in this experiment.

### 7.13 Comparison with the original study

The original study also used RNA-seq and Tn-seq to study *Enterococcus faecium* response and fitness in serum-like conditions. Our workflow is reproduction-oriented but not an exact one-to-one replication, because reads were mapped to our Canu assembly and analyzed with a custom Bowtie2/HTSeq/DESeq2 workflow.

Therefore, direct numerical equality with the original paper is not expected. However, the biological logic is comparable: RNA-seq provides the transcriptional response to serum, while Tn-seq provides a functional fitness signal based on mutant abundance. The comparison below is conservative: genes were treated as matched only when the gene name was the same or clearly equivalent. Broad functional similarity alone was not counted as a match.

`log2FC` is used as the single quantitative column because it shows both direction and effect size. Adjusted p-value was used for ranking before applying the gene-name match filter.

#### Tn-seq comparison with the original study

For Tn-seq, negative log2FC in `HSerum_vs_BHI` or `Serum_vs_BHI` means lower mutant abundance in the serum condition. This may suggest reduced mutant fitness when the corresponding gene is disrupted.

Strict gene-name matching found three matched genes for heat-treated serum:

| rank | my gene | my locus | my result | fitness log2FC | paper gene | paper locus | paper result | possible biological role |
|---:|---|---|---|---:|---|---|---|---|
| 1 | `purA` | `purA` | reduced mutant fitness in HSerum | -15.13 | `purA` | `EfmE745_00013` | contributes to growth in human serum | purine biosynthesis |
| 2 | `pyrF` | `pyrF` | reduced mutant fitness in HSerum | -26.51 | `pyrF` | `EfmE745_01785` | contributes to growth in human serum | pyrimidine biosynthesis |
| 3 | `rpoN1` | `rpoN1` | reduced mutant fitness in HSerum | -3.44 | `rpoN1` | `EfmE745_01082` | contributes to growth in human serum | transcriptional regulation |

Strict gene-name matching found five matched genes for untreated serum:

| rank | my gene | my locus | my result | fitness log2FC | paper gene | paper locus | paper result | possible biological role |
|---:|---|---|---|---:|---|---|---|---|
| 1 | `purA` | `purA` | reduced mutant fitness in Serum | -9.90 | `purA` | `EfmE745_00013` | contributes to growth in human serum | purine biosynthesis |
| 2 | `purQ` | `purQ` | reduced mutant fitness in Serum | -12.54 | `purQ` | `EfmE745_01940` | contributes to growth in human serum | purine biosynthesis |
| 3 | `rpoN1` | `rpoN1` | reduced mutant fitness in Serum | -2.94 | `rpoN1` | `EfmE745_01082` | contributes to growth in human serum | transcriptional regulation |
| 4 | `ptsI` | `ptsI` | reduced mutant fitness in Serum | -7.04 | `ptsI` | `EfmE745_02204` | contributes to growth in human serum | carbohydrate uptake / PTS |
| 5 | `purH` | `purH` | reduced mutant fitness in Serum | -4.93 | `purH` | `EfmE745_01935` | contributes to growth in human serum | purine biosynthesis |

Important Tn-seq hits such as `dgaR_2`, `manZ_4`, `dacA`, `ybhL`, `arcA`, `sorA_1`, `iolU_1`, and unnamed hypothetical-protein loci were not included in the matched-gene tables because they were not matched by the same gene name in the paper table. `manZ_4` and `sorA_1` may point to carbohydrate transport or PTS-related biology, but they were not counted as matches because broad functional similarity alone is not enough.

The matched Tn-seq genes suggest that nucleotide biosynthesis and regulation may contribute to mutant fitness in serum-like conditions. Lower insertion abundance for `purA`, `purQ`, `purH`, and `pyrF` is consistent with disruption of purine or pyrimidine biosynthesis reducing fitness. `ptsI` points to carbohydrate uptake through the PTS system, while `rpoN1` suggests a regulatory contribution to serum fitness.

#### Human serum survival-associated genes

The following genes were identified in my Serum vs BHI Tn-seq result as lower-abundance mutants and could also be matched by gene name to the original study's human-serum growth table.

| rank | my gene | my locus | my result | fitness log2FC | paper gene | paper locus | paper evidence | possible biological role |
|---:|---|---|---|---:|---|---|---|---|
| 1 | `purA` | `purA` | lower mutant abundance in Serum | -9.90 | `purA` | `EfmE745_00013` | contributes to growth in human serum | purine biosynthesis |
| 2 | `purQ` | `purQ` | lower mutant abundance in Serum | -12.54 | `purQ` | `EfmE745_01940` | contributes to growth in human serum | purine biosynthesis |
| 3 | `rpoN1` | `rpoN1` | lower mutant abundance in Serum | -2.94 | `rpoN1` | `EfmE745_01082` | contributes to growth in human serum | transcriptional regulation |
| 4 | `ptsI` | `ptsI` | lower mutant abundance in Serum | -7.04 | `ptsI` | `EfmE745_02204` | contributes to growth in human serum | carbohydrate uptake / PTS |
| 5 | `purH` | `purH` | lower mutant abundance in Serum | -4.93 | `purH` | `EfmE745_01935` | contributes to growth in human serum | purine biosynthesis |

Unmatched survival-associated loci from my result include `dgaR_2`, `manZ_4`, `ybhL`, `sorA_1`, `metP_1`, `pyrDA`, and several hypothetical-protein loci. These may represent real fitness signals in my analysis, but under the strict gene-name rule they should be treated as not directly comparable to the paper until a reliable locus or orthology mapping is available.

#### Possible reasons for differences

Differences between this project and the original study may come from several sources. This analysis used a Canu assembly and project-specific Prokka annotation, so locus tags may differ from the original paper. Gene-name based matching is more conservative than locus-tag or broad-function matching, and some strong loci in my results lack gene names or are annotated as hypothetical proteins. RNA-seq measures transcript abundance, while Tn-seq measures mutant fitness or insertion abundance, so the two data types are not expected to match gene-by-gene. Different pipelines, filtering thresholds, statistical models, and the distinction between untreated serum and heat-treated serum may also affect which genes are recovered.

---

### 7.14 Summary of Tn-seq analysis

Overall, the Tn-seq workflow used Tn-seq-specific trimming, Bowtie2 mapping to the Canu assembly, gene-level HTSeq-counting, and DESeq2-based comparison of mutant insertion abundance across BHI, heat-treated serum, and serum conditions.

The main methodological points are:

1. Tn-seq reads required trimming before mapping because untrimmed reads showed poor alignment.
2. Bowtie2 mapping after trimming achieved approximately 73-84% mapping rates across samples.
3. Gene-level HTSeq-counts were used for DESeq2 analysis.
4. DESeq2 was used to identify genes with condition-dependent mutant abundance.
5. Lower mutant abundance in a condition may suggest reduced fitness when that gene is disrupted.
6. Prokka annotation was merged with DESeq2 results to support biological interpretation.
7. Tn-seq results can be integrated with RNA-seq results to identify candidate serum-response fitness genes.

The final Tn-seq analysis identified candidate genes whose disruption reduced mutant abundance in serum or heat-treated serum. The RNA-seq/Tn-seq combined interpretation is presented in the integration section above.
