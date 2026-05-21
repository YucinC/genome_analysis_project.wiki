Genome annotation was performed to convert the selected Canu assembly into a biologically interpretable gene catalogue. Prokka was used for structural and basic functional annotation of the assembled genome.

The annotation results are important for two reasons. First, they provide an overview of the gene content and functional potential of the assembled *E. faecium* E745 genome. Second, the annotation files, especially the Prokka GFF file, are required for downstream RNA-seq and Tn-seq read counting.

---

## 5.1 Prokka annotation

Prokka was used to annotate the selected Canu assembly. The main input was the Canu contig file, and the main outputs included the GFF file, predicted protein sequences, nucleotide sequences of predicted genes, and tabular annotation files.

The most important Prokka output files were:

| Output file | Description | Downstream use |
|---|---|---|
| `E745_canu.gff` | Genome feature annotation, including gene coordinates | Used for RNA-seq and Tn-seq read counting |
| `E745_canu.faa` | Predicted protein sequences | Input for optional functional annotation |
| `E745_canu.ffn` | Nucleotide sequences of predicted genes | Gene sequence reference |
| `E745_canu.tsv` | Tabular summary of annotated features | Used for quick inspection of gene products |
| `E745_canu.gbk` | GenBank-format annotation file | Genome visualization / record keeping |

The number of annotated feature types was counted from the Canu Prokka table output:

```bash
awk -F'\t' 'NR>1 {count[$2]++} END {for (i in count) print i, count[i]}' E745_canu.tsv | sort
```

The Prokka annotation summary is shown below.

| Feature type | Count |
|---|---:|
| CDS | 3093 |
| gene | 3164 |
| tmRNA | 1 |
| tRNA | 70 |

Prokka predicted **3093 protein-coding sequences (CDS)** in the selected Canu assembly. In addition, 70 tRNA genes and 1 tmRNA gene were detected. These results indicate that the selected Canu assembly could be annotated as a bacterial genome and used as the reference framework for downstream RNA-seq and Tn-seq analyses.

Some gene groups relevant to the biological context of this project were inspected from the Prokka annotation table. These annotations are useful as functional labels, but Prokka annotation alone only indicates the presence and predicted function of genes in the genome. It does not provide information about whether these genes are expressed, differentially expressed, or important for mutant fitness under different experimental conditions.

---

## 5.2 eggNOG-mapper functional annotation

TODO: Confirm whether eggNOG-mapper was run on the final Canu Prokka protein file (`E745_canu.faa`). The available downstream RNA-seq and Tn-seq result tables use Canu/Prokka gene annotations, but a Canu-specific eggNOG-mapper result file was not confirmed during this consistency pass.

Because the final downstream assembly is Canu, SPAdes eggNOG-mapper results should not be presented as the functional annotation used for downstream RNA-seq or Tn-seq interpretation unless they are clearly labeled as a separate exploratory analysis.

---

## 5.3 Interpretation of the genome annotation

The Canu Prokka annotation provided gene coordinates and basic gene product annotations for the downstream RNA-seq and Tn-seq workflows. These annotations were used to connect DESeq2 result rows to gene names and product descriptions where available.

Genome annotation alone only describes the presence and predicted function of genes. It does not indicate whether genes are expressed, upregulated, downregulated, or important for fitness under a specific condition. Therefore, condition-specific biological interpretation should rely on the RNA-seq and Tn-seq result tables, with Prokka annotation used as supporting functional context.