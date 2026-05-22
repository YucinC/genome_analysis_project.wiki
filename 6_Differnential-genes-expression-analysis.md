## 6. RNA-seq differential expression analysis

### 6.1 Overview

RNA-seq analysis was performed to identify genes that were differentially expressed between the BH and serum conditions. In this project, the RNA-seq reads were mapped to the Canu assembly, and the resulting alignments were used for gene-level read counting and differential expression analysis.

The RNA-seq workflow consisted of three main steps:

1. Mapping trimmed paired-end RNA-seq reads to the Canu assembly using `BWA mem`.
2. Counting reads assigned to annotated coding sequences using `HTSeq-count`.
3. Performing differential expression analysis between serum and BH conditions using `DESeq2`.

The main comparison was:

Note: the RNA-seq result files use BH in the comparison name, while the biological medium corresponds to BHI/rich medium in the project description.


| Comparison | Interpretation |
|---|---|
| Serum vs BH | Positive log2 fold change means higher expression in serum |
| Serum vs BH | Negative log2 fold change means higher expression in BH |

The RNA-seq analysis included two input datasets:

| Dataset | Condition |
|---|---|
| `RNA-Seq_BH` | BH |
| `RNA-Seq_Serum` | Serum |

Although an earlier mapping script template also contained optional Tn-seq dataset names, these Tn-seq lines were commented out and were not included in the final RNA-seq analysis.

---

### 6.2 RNA-seq read mapping using BWA

Trimmed paired-end RNA-seq reads were mapped to the Canu assembly using `BWA mem`. The Canu assembly fasta file was used as the mapping reference, the input RNA-seq reads were taken from the trimmed transcriptomics data directory, the mapped BAM files were written to the Canu RNA mapping directory.


Before mapping, the script checked whether the Canu reference fasta file existed and whether a BWA index had already been generated. If the BWA index was missing, it was created automatically:

```bash
if [[ ! -s "${REF}.bwt" ]]; then
    bwa index "$REF"
fi
```

For each sample, paired-end read files were identified from the trimmed RNA-seq folders. The script searched for files matching the following pattern:

```bash
trim_paired_*_1.fastq.gz
```

The corresponding R2 file was inferred by replacing `_1.fastq.gz` with `_2.fastq.gz`.

The key mapping command was:

```bash
bwa mem \
    -t "$THREADS" \
    "$REF" \
    "$R1" \
    "$R2" \
    2> "$BWA_LOG" | \
samtools sort \
    -@ "$THREADS" \
    -m 1G \
    -T "$SORT_TMP_BASE" \
    -o "$OUTBAM" \
    -
```

The most important parameters were:

| Parameter | Meaning |
|---|---|
| `bwa mem` | Align paired-end reads to the Canu assembly |
| `-t "$THREADS"` | Use two CPU threads for BWA mapping |
| `2> "$BWA_LOG"` | Save BWA mapping messages and statistics to a log file |
| `samtools sort` | Sort the alignment output by genomic position |
| `-@ "$THREADS"` | Use two threads for BAM sorting |
| `-m 1G` | Use up to 1 GB memory per sorting thread |
| `-T "$SORT_TMP_BASE"` | Set temporary file prefix for sorting |
| `-o "$OUTBAM"` | Write the final sorted BAM file |

When available, the script used `SNIC_TMP` as the temporary sorting location. This reduces temporary I/O on the shared filesystem during `samtools sort`.

After mapping, each BAM file was checked using:

```bash
samtools quickcheck -v "$OUTBAM"
```

This step was used to detect incomplete or corrupted BAM files. Valid BAM files were then indexed:

```bash
samtools index "$OUTBAM"
```

The final mapping script processed only the RNA-seq datasets:

```bash
map_dataset "RNA-Seq_BH"
map_dataset "RNA-Seq_Serum"
```

The Tn-seq datasets were excluded from the final RNA-seq analysis:

```bash
# map_dataset "Tn-Seq_BHI"
# map_dataset "Tn-Seq_HSerum"
# map_dataset "Tn-Seq_Serum"
```

The main output files from this step were:

| Output file | Content |
|---|---|
| `sample.canu.sorted.bam` | Sorted BAM file for each RNA-seq sample |
| `sample.canu.sorted.bam.bai` | BAM index file |
| `sample.canu.bwa.log` | BWA mapping log file |

---

### 6.3 Gene-level read counting using HTSeq-count

After mapping, gene-level read counts were generated from the sorted BAM files using `HTSeq-count`.

The mapped RNA-seq BAM files were read from:

```bash
RNA_BAM_BASE="${PROJECT_DIR}/6_differential_gene_analysis/rna_mapping/canu"
```

The count files were written to:

```bash
COUNT_OUT_BASE="${PROJECT_DIR}/6_differential_gene_analysis/rna_counting/canu"
```

The Prokka annotation file for the Canu assembly was used as the annotation input:

```bash
GFF="${PROJECT_DIR}/5_genome_annotation/Prokka/E745_canu/E745_canu.no_fasta.gff"
```

The script first checked that the RNA BAM directory and the GFF annotation file existed. It also checked that `htseq-count` was available before running the counting step.

The BAM files used for counting were selected using:

```bash
find "$RNA_BAM_BASE" -name "*.canu.sorted.bam"
```

For each BAM file, the sample name was extracted by removing the `.canu.sorted.bam` suffix. The dataset name was extracted from the parent directory structure, so the count files were grouped into `RNA-Seq_BH` and `RNA-Seq_Serum` output folders.

The key `HTSeq-count` command was:

```bash
htseq-count \
    -f bam \
    -r pos \
    -s no \
    -t CDS \
    -i ID \
    "$BAM" \
    "$GFF" \
    > "$OUTCOUNT" \
    2> "$LOG"
```

The most important `HTSeq-count` parameters were:

| Parameter | Meaning |
|---|---|
| `-f bam` | Input file format is BAM |
| `-r pos` | BAM file is sorted by genomic position |
| `-s no` | Reads are treated as unstranded |
| `-t CDS` | Count reads overlapping `CDS` features in the GFF file |
| `-i ID` | Use the `ID` attribute in the GFF file as the feature identifier |
| `> "$OUTCOUNT"` | Save gene-level counts to the output count file |
| `2> "$LOG"` | Save HTSeq-count messages and summary information to the log file |

The `-t CDS` option means that the analysis focused on protein-coding regions annotated by Prokka. The `-i ID` option means that the identifiers used in the count files were derived from the `ID` field of the Prokka GFF file. These identifiers were later matched to Prokka annotation information during the DESeq2 analysis.

Each sample produced two main output files:

| Output file | Content |
|---|---|
| `sample.canu.htseq.counts.txt` | Gene-level HTSeq-count result |
| `sample.canu.htseq.log` | HTSeq-count log file |

The count files also contained HTSeq summary rows, such as:

```text
__no_feature
__ambiguous
__too_low_aQual
__not_aligned
__alignment_not_unique
```

These rows were useful for checking mapping and counting quality, but they were removed before building the DESeq2 count matrix because they are not gene features.

---

### 6.4 Differential expression analysis using DESeq2

Differential expression analysis was performed in R using `DESeq2`. The analysis compared RNA-seq expression between serum and BH conditions using the HTSeq-count output files generated from the Canu-based mapping workflow.

The R analysis used `DESeq2` for differential expression analysis, `ggplot2` and `ggrepel` for plotting, `pheatmap` for the sample distance heatmap, and `dplyr` / `readr` for table processing.

The HTSeq-count files were searched under the current working directory. The Prokka annotation table from the Canu assembly was also used to add gene names and functional descriptions to the DESeq2 output. The final DESeq2 results and plots were saved into a separate output directory named:

```text
deseq2_rna_canu_results
```

The HTSeq-count files were detected recursively using the `.counts.txt` suffix. Sample names were extracted from the count file names, and the condition of each sample was assigned according to the dataset folder name. Files from `RNA-Seq_BH` were assigned to the BH condition, while files from `RNA-Seq_Serum` were assigned to the serum condition.

The metadata table contained three main columns:

| Column | Meaning |
|---|---|
| `sample` | Sample name extracted from the HTSeq-count file name |
| `dataset` | Original dataset folder, either `RNA-Seq_BH` or `RNA-Seq_Serum` |
| `condition` | Experimental condition used by DESeq2, either `BH` or `Serum` |

The condition factor was explicitly ordered as BH followed by serum:

```r
metadata$condition <- factor(metadata$condition, levels = c("BH", "Serum"))
```

The DESeq2 model design was:

```r
design = ~ condition
```

This means that gene expression was modeled as a function of the experimental condition. Since the design only included `condition`, the analysis tested whether each gene showed a systematic expression difference between BH and serum samples.

The DESeq2 dataset was constructed from the filtered count matrix and sample metadata:

```r
dds <- DESeqDataSetFromMatrix(
  countData = round(count_matrix_filtered),
  colData = metadata,
  design = ~ condition
)
```

DESeq2 was then run using:

```r
dds <- DESeq(dds)
```

The contrast was defined as serum versus BH:

```r
res <- results(dds, contrast = c("condition", "Serum", "BH"))
```

With this contrast, the interpretation of `log2FoldChange` is:

| log2FoldChange direction | Interpretation |
|---|---|
| `log2FoldChange > 0` | Higher expression in serum |
| `log2FoldChange < 0` | Higher expression in BH |

The results were ordered by adjusted p-value:

```r
res <- res[order(res$padj), ]
```

The unannotated DESeq2 result table was saved first. Then the result table was merged with the Prokka annotation table to add gene names, product descriptions, COG information, and EC numbers.

---

### 6.5 Building the count matrix and filtering low-count genes

Each HTSeq-count file was read as a two-column table containing `gene_id` and `count`. HTSeq summary rows were removed before building the DESeq2 input matrix, because rows such as `__no_feature`, `__ambiguous`, and `__not_aligned` are not genes.

The summary rows were removed using:

```r
df <- df[!grepl("^__", df$gene_id), ]
```

The count matrix was built by combining all gene IDs detected across the samples. Genes were stored as rows, and samples were stored as columns. If a gene was absent from one sample count file, its count was filled as zero in that sample.

The count matrix was then reordered to match the metadata table:

```r
count_matrix <- count_matrix[, rownames(metadata)]
```

This step was important because the sample order in the count matrix must match the sample order in the DESeq2 metadata table.

Before running DESeq2, low-count genes were filtered out:

```r
keep <- rowSums(count_matrix) >= 10
count_matrix_filtered <- count_matrix[keep, ]
```

Only genes with at least 10 total counts across all samples were retained. This prefiltering step reduces noise from genes with extremely low read support and improves the stability of the differential expression analysis.

The following count-related output files were generated:

| Output file | Content |
|---|---|
| `sample_metadata.csv` | Sample information used by DESeq2 |
| `raw_count_matrix.csv` | Raw count matrix before low-count filtering |
| `raw_count_matrix_filtered.csv` | Count matrix after low-count filtering |
| `normalized_counts.csv` | DESeq2-normalized count matrix |
| `deseq2_size_factors.csv` | DESeq2 size factors for library-size normalization |

---

### 6.6 Annotation of DESeq2 results

The DESeq2 output initially used the gene identifiers from the HTSeq-count files. These identifiers were matched to the Prokka annotation table from the Canu assembly.

The Prokka annotation table contained information such as:

| Column | Meaning |
|---|---|
| `locus_tag` | Prokka locus tag used for matching |
| `gene` | Gene name, if available |
| `product` | Functional product description |
| `COG` | COG functional category, if available |
| `EC_number` | Enzyme Commission number, if available |

The main matching key was the Prokka `locus_tag`, because the HTSeq-count gene IDs were derived from the Prokka GFF annotation.

A simplified annotation table was generated with the following key fields:

| Output column | Meaning |
|---|---|
| `gene_id` | Gene identifier used in the count matrix and DESeq2 result |
| `gene_name` | Gene name from Prokka, if available |
| `product_name` | Full product description |
| `product_short` | Shortened product description for plotting |
| `plot_label` | Label used in MA and volcano plots |
| `COG` | COG annotation |
| `EC_number` | EC annotation |

The DESeq2 result table was then merged with this simplified annotation table. If no gene name was available, the locus tag was retained as the fallback identifier.

The main annotated result file was:

```text
Serum_vs_BH_all_results_annotated.csv
```

This file contains the DESeq2 statistics together with gene annotation information and was used as the main table for biological interpretation.

---

### 6.7 Significant gene selection

Genes were considered significantly differentially expressed using the following thresholds:

```r
padj < 0.05
abs(log2FoldChange) >= 1
```

Therefore, significant genes were defined as genes with an adjusted p-value below 0.05 and at least a two-fold expression difference between serum and BH.

The direction of differential expression was assigned as:

| Category | Criteria | Interpretation |
|---|---|---|
| Up in Serum | `padj < 0.05` and `log2FoldChange >= 1` | Higher expression in serum |
| Higher in BH | `padj < 0.05` and `log2FoldChange <= -1` | Higher expression in BH |
| Not significant | Other genes | No significant expression change under the selected thresholds |

The main output tables were:

| Output file | Content |
|---|---|
| `Serum_vs_BH_all_results_unannotated.csv` | Full DESeq2 result table before annotation |
| `Serum_vs_BH_all_results_annotated.csv` | Full DESeq2 result table with Prokka annotation |
| `Serum_vs_BH_significant_padj0.05_log2FC1_annotated.csv` | Significant genes using `padj < 0.05` and `abs(log2FoldChange) >= 1` |
| `Serum_vs_BH_up_in_serum_annotated.csv` | Significant genes upregulated in serum |
| `Serum_vs_BH_higher_in_BH_annotated.csv` | Significant genes with higher expression in BH |
| `Serum_vs_BH_top20_by_padj_annotated.csv` | Top 20 genes ranked by adjusted p-value |
| `prokka_annotation_simplified.csv` | Simplified Prokka annotation table used for result annotation |

The DESeq2 analysis identified 1,246 significant genes using `padj < 0.05` and `abs(log2FoldChange) >= 1`. Among them, 630 genes were upregulated in serum, while 616 genes showed higher expression in BH.

---

### 6.8 RNA-seq sample-level quality assessment

To evaluate the global similarity between RNA-seq samples, variance-stabilizing transformation was applied to the DESeq2 object:

```r
vsd <- vst(dds, blind = FALSE)
```

The transformed counts were then used for PCA and sample distance analysis.

#### PCA plot

Principal component analysis was used to inspect whether samples separated according to experimental condition and whether replicates showed consistent expression profiles.

![rna_pca](./images/PCA_plot_Serum_vs_BH_labeled.png)

The PCA plot showed clear separation between BH and serum samples along PC1, which explained 99.23% of the variance. This indicates that condition was the dominant source of variation in the RNA-seq dataset.

#### Sample distance heatmap

A sample-to-sample distance heatmap was generated using the VST-transformed count matrix. This plot was used as a complementary sample-level QC plot to evaluate replicate similarity and possible outliers.

![rna_sample_distance](./images/Sample_distance_heatmap.png)

The sample distance heatmap agreed with the PCA result: samples from the same condition clustered together and were more similar to each other than to samples from the other condition.

---

### 6.9 MA plot

An MA plot was generated to visualize differential expression across the range of average normalized expression levels. In this plot, the x-axis represents the mean normalized expression level, while the y-axis represents the log2 fold change between serum and BH.

The log2 fold change direction was:

| Direction | Interpretation |
|---|---|
| Positive log2 fold change | Higher expression in serum |
| Negative log2 fold change | Higher expression in BH |

The MA plot used dashed horizontal lines to mark:

```r
log2FoldChange = 1
log2FoldChange = -1
```

Genes passing the significance threshold were highlighted according to expression direction. A limited number of top significant genes were labeled to keep the plot readable.

![rna_ma_plot](images/MA_plot_Serum_vs_BH_annotated.png)

The MA plot showed many significant genes across a broad range of normalized counts. Genes above zero were more highly expressed in serum, while genes below zero were higher in BH; the significant set was nearly balanced between the two directions.

---

### 6.10 Volcano plot

A volcano plot was generated to show both the magnitude and statistical significance of differential expression. The x-axis represents log2 fold change, while the y-axis represents the negative log10 adjusted p-value.

The threshold lines were:

```r
abs(log2FoldChange) >= 1
padj < 0.05
```

In this plot:

| Region | Interpretation |
|---|---|
| Upper right | Genes significantly upregulated in serum |
| Upper left | Genes significantly higher in BH |
| Lower middle | Genes without strong or significant differential expression |

![rna_volcano_plot](images/Volcano_plot_Serum_vs_BH_annotated.png)

The volcano plot highlighted genes with both large fold changes and strong statistical support. The right side represents genes upregulated in serum, and the left side represents genes higher in BH.

---

### 6.11 Biological interpretation of differentially expressed genes

The annotated DESeq2 result table was used to interpret the biological meaning of the differentially expressed genes. Using `padj < 0.05` and `abs(log2FoldChange) >= 1`, the RNA-seq analysis identified 1,246 significant genes: 630 upregulated in serum and 616 higher in BH.

Top serum-upregulated genes included `yfiY`, `argS`, `gdhIV`, `glcU_1`, and `E745S_00192`. These results indicate a broad transcriptional shift in serum, including genes related to amino acid metabolism, carbon metabolism, transport, and stress-associated adaptation. Genes with higher expression in BH included `rpsB`, `tig`, `glcR`, `lacC_1`, and `fruA_1`, consistent with a different metabolic state in rich laboratory medium.

| Gene | log2FC Serum/BH | RNA-seq direction |
|---|---:|---|
| `yfiY` | 3.83 | Up in Serum |
| `argS` | 3.10 | Up in Serum |
| `rpsB` | -2.77 | Higher in BH |
| `gdhIV` | 2.61 | Up in Serum |
| `glcU_1` | 3.14 | Up in Serum |
| `tig` | -2.11 | Higher in BH |
| `glcR` | -5.41 | Higher in BH |
| `lacC_1` | -6.02 | Higher in BH |

Overall, the RNA-seq results support that serum exposure caused a strong transcriptional response compared with BH/BHI.

---

### 6.12 Comparison with the original study

The original study also reported RNA-seq changes under serum-related conditions. To keep this comparison conservative, genes were treated as matched only when the gene name was the same or clearly equivalent. Locus tags are shown as supporting identifiers because our analysis used the Canu assembly and Prokka annotation, so locus names are not expected to match the paper one-to-one.

`log2FC` is used as the single quantitative column because it shows both direction and effect size. Adjusted p-value was used for ranking before applying the gene-name match filter.

#### RNA-seq comparison with the original study

| rank | my gene | my locus | my result | log2FC | paper gene | paper locus | paper result | possible biological role |
|---:|---|---|---|---:|---|---|---|---|
| 1 | `purN` | `E745S_00588` | higher expression in Serum | 8.09 | `purN` | `EfmE745_01936` | higher expression in HSerum | purine biosynthesis |
| 2 | `gspA_1` | `E745S_00314` | higher expression in Serum | 7.36 | `gspA_1` | `EfmE745_01664` | higher expression in HSerum | stress response |
| 3 | `dppE` | `E745S_02295` | higher expression in Serum | 7.32 | `dppE` | `EfmE745_00882` | higher expression in HSerum | peptide transport |
| 4 | `gspA_2` | `E745S_00315` | higher expression in Serum | 7.03 | `gspA_2` | `EfmE745_01665` | higher expression in HSerum | stress response |
| 5 | `oppB` | `E745S_02297` | higher expression in Serum | 6.99 | `oppB` | `EfmE745_00884` | higher expression in HSerum | peptide transport |
| 6 | `dppC` | `E745S_02298` | higher expression in Serum | 6.38 | `dppC` | `EfmE745_00885` | higher expression in HSerum | peptide transport |
| 7 | `oppD_2` | `E745S_02299` | higher expression in Serum | 6.03 | `oppD_2` | `EfmE745_00886` | higher expression in HSerum | peptide transport |
| 8 | `lacC_1` | `E745S_00196` | lower expression in Serum | -6.02 | `lacC_1` | `EfmE745_01547` | lower expression in HSerum | carbohydrate metabolism |
| 9 | `yclQ` | `E745S_01544` | higher expression in Serum | 5.96 | `yclQ` | `EfmE745_00121` | higher expression in HSerum | transport |
| 10 | `bioY2` | `E745S_01562` | higher expression in Serum | 5.92 | `bioY2` | `EfmE745_00139` | higher expression in HSerum | vitamin/solute transport |

Several strong RNA-seq hits were not included because they could not be matched conservatively by gene name. For example, `E745S_00533` showed a strong change but had no reliable gene name in my table. `E745S_00317` was annotated as a CorA-like transporter, but because the gene name was missing or not clearly `corA`, it was not treated as a paper-level match. These genes may still be important in my analysis, but they should be discussed as annotation-specific or unmapped results.

The matched RNA-seq genes point mainly to purine biosynthesis, stress response, peptide transport, and carbohydrate metabolism. `purN` suggests nucleotide biosynthesis changes under serum-related conditions. The `dpp` and `opp` genes indicate altered peptide or nutrient uptake. `gspA_1` and `gspA_2` suggest stress-associated transcriptional changes, while `lacC_1` represents a carbohydrate metabolism gene with lower expression in my Serum comparison and also lower expression in the paper HSerum comparison.

---

### 6.13 Summary of RNA-seq analysis

Overall, the RNA-seq workflow mapped trimmed paired-end reads to the Canu assembly, counted reads assigned to Prokka-annotated CDS features, and used DESeq2 to compare gene expression between serum and BH conditions.

The main strengths of this workflow are:

1. The same Canu assembly was used consistently for mapping, counting, and annotation.
2. HTSeq-count provided gene-level count tables based on Prokka CDS features.
3. DESeq2 accounted for library-size differences through size-factor normalization.
4. PCA and sample distance plots were used to check global sample relationships.
5. MA and volcano plots were used to visualize both the magnitude and significance of differential expression.
6. Prokka annotation was merged with DESeq2 results to support biological interpretation.

The final RNA-seq analysis therefore provided both statistical and functional information about how gene expression differed between serum and BH conditions.

The final DESeq2 result suggested that serum exposure caused a strong transcriptional shift compared with BH/BHI. Integration with Tn-seq is discussed in the Tn-seq integration section.
