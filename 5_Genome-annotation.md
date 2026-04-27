## 5. Genome annotation

Genome annotation was performed to convert the selected SPAdes assembly into a biologically interpretable gene catalogue. Prokka was used for structural and basic functional annotation of the assembled genome, while eggNOG-mapper was used to provide additional orthology-based functional annotation of the predicted proteins.

The annotation results are important for two reasons. First, they provide an overview of the gene content and functional potential of the assembled *E. faecium* E745 genome. Second, the annotation files, especially the Prokka GFF file, are required for downstream RNA-seq read counting and differential expression analysis.

---

## 5.1 Prokka annotation

Prokka was used to annotate the selected SPAdes assembly. The main input was the assembled contig file, and the main outputs included the GFF file, predicted protein sequences, nucleotide sequences of predicted genes, and tabular annotation files.

The most important Prokka output files were:

| Output file | Description | Downstream use |
|---|---|---|
| `E745_spades.gff` | Genome feature annotation, including gene coordinates | Used for RNA-seq read counting |
| `E745_spades.faa` | Predicted protein sequences | Used as input for eggNOG-mapper |
| `E745_spades.ffn` | Nucleotide sequences of predicted genes | Gene sequence reference |
| `E745_spades.tsv` | Tabular summary of annotated features | Used for quick inspection of gene products |
| `E745_spades.gbk` | GenBank-format annotation file | Genome visualization / record keeping |

The number of annotated feature types was counted from the Prokka table output:

```bash
awk -F'\t' 'NR>1 {count[$2]++} END {for (i in count) print i, count[i]}' E745_spades.tsv | sort
```

The Prokka annotation summary is shown below.

| Feature type | Count |
|---|---:|
| CDS | 3031 |
| gene | 3087 |
| tmRNA | 1 |
| tRNA | 55 |

Prokka predicted **3031 protein-coding sequences (CDS)** in the selected SPAdes assembly. In addition, 55 tRNA genes and 1 tmRNA gene were detected. These results indicate that the selected assembly could be successfully annotated as a bacterial genome and could be used as a reference for downstream functional and RNA-seq analyses.

Some gene groups relevant to the biological context of this project were also inspected manually from the Prokka annotation table. For example, several purine biosynthesis genes were identified, including `purE`, `purK`, `purB`, `purC`, and `purS`. Multiple transporter-related genes were also found, including calcium-transporting ATPases, riboflavin transporters, folate transporters, ABC transporter-related proteins, sugar transport system permeases, and nucleobase transporters. The annotation also recovered `vanA`, which encodes a vancomycin/teicoplanin A-type resistance protein and is consistent with the known vancomycin-resistant phenotype of *E. faecium* E745.

However, Prokka annotation alone only indicates the presence and predicted function of genes in the genome. It does not provide information about whether these genes are expressed or differentially expressed under different experimental conditions. Therefore, these annotations need to be combined with RNA-seq read mapping and differential expression analysis for biological interpretation of condition-specific gene expression.

---

## 5.2 eggNOG-mapper functional annotation

The predicted protein sequences from Prokka were further annotated using eggNOG-mapper. The input file was:

```bash
/home/yuch3531/genome_analysis_project/5_genome_annotation/Prokka/E745_spades/E745_spades.faa
```

eggNOG-mapper was run in HMMER mode using a bacterial taxonomic database. The main output files were:

| Output file | Description |
|---|---|
| `E745_spades_eggnog_hmmer.emapper.annotations` | Main functional annotation table |
| `E745_spades_eggnog_hmmer.emapper.seed_orthologs` | Seed ortholog assignments |
| `E745_spades_eggnog_hmmer.emapper.hits` | Search hit information |

The main file used for interpretation was:

```bash
E745_spades_eggnog_hmmer.emapper.annotations
```

### Annotation coverage

The number of Prokka-predicted proteins and eggNOG-mapper annotated proteins was counted as follows:

```bash
echo "Total Prokka proteins:"
grep -c "^>" /home/yuch3531/genome_analysis_project/5_genome_annotation/Prokka/E745_spades/E745_spades.faa

echo "eggNOG annotated proteins:"
grep -vc "^#" E745_spades_eggnog_hmmer.emapper.annotations
```

Additional functional annotation categories were counted using the eggNOG-mapper annotation table:

```bash
echo "Proteins with COG category:"
awk -F'\t' '!/^#/ && $7!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations

echo "Proteins with GO terms:"
awk -F'\t' '!/^#/ && $10!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations

echo "Proteins with EC number:"
awk -F'\t' '!/^#/ && $11!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations

echo "Proteins with KEGG KO:"
awk -F'\t' '!/^#/ && $12!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations

echo "Proteins with PFAM:"
awk -F'\t' '!/^#/ && $21!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
```

The eggNOG-mapper annotation coverage is summarized below.

| Annotation category | Count |
|---|---:|
| Total Prokka-predicted proteins | 3031 |
| eggNOG-mapper annotated proteins | 2849 |
| Proteins with COG category | 2470 |
| Proteins with GO terms | 440 |
| Proteins with EC number | 728 |
| Proteins with KEGG KO | 1546 |
| Proteins with PFAM domain | 2455 |

The eggNOG-mapper annotation rate was calculated as:

```text
2849 / 3031 × 100 = 94.0%
```

Therefore, approximately **94.0%** of the Prokka-predicted proteins received eggNOG-mapper annotations. This indicates that most predicted proteins in the selected assembly could be assigned orthology-based functional information.

### COG category distribution

The COG category distribution was summarized using the following command:

```bash
awk -F'\t' '
!/^#/ && $7!="-" {
    split($7,a,"")
    for (i in a) c[a[i]]++
}
END {
    for (k in c) print k, c[k]
}' E745_spades_eggnog_hmmer.emapper.annotations | sort -k2,2nr
```

The COG category distribution of eggNOG-mapper annotated proteins is summarized below.

| COG category | Functional category | Count |
|---|---|---:|
| S | Function unknown | 614 |
| L | Replication, recombination and repair | 307 |
| G | Carbohydrate transport and metabolism | 266 |
| K | Transcription | 223 |
| J | Translation, ribosomal structure and biogenesis | 164 |
| E | Amino acid transport and metabolism | 140 |
| M | Cell wall/membrane/envelope biogenesis | 138 |
| P | Inorganic ion transport and metabolism | 125 |
| F | Nucleotide transport and metabolism | 96 |
| U | Intracellular trafficking, secretion, and vesicular transport | 82 |
| C | Energy production and conversion | 80 |
| T | Signal transduction mechanisms | 67 |
| O | Posttranslational modification, protein turnover, chaperones | 57 |
| I | Lipid transport and metabolism | 53 |
| H | Coenzyme transport and metabolism | 49 |
| D | Cell cycle control, cell division, chromosome partitioning | 45 |
| V | Defense mechanisms | 36 |
| Q | Secondary metabolites biosynthesis, transport and catabolism | 28 |
| N | Cell motility | 10 |

The most abundant COG category was **S: Function unknown**, with 614 assigned proteins or category assignments. This corresponds to approximately **21.6%** of all eggNOG-mapper annotated proteins. If calculated only among proteins with COG category assignments, this represents approximately **24.9%**. The presence of many proteins with unknown function is common in bacterial genome annotation and indicates that a substantial fraction of predicted proteins still lack specific functional characterization.

Other abundant categories included **replication, recombination and repair (L)**, **carbohydrate transport and metabolism (G)**, **transcription (K)**, and **translation, ribosomal structure and biogenesis (J)**. These categories represent core bacterial cellular processes. Categories related to metabolism and environmental adaptation were also detected, including **amino acid transport and metabolism (E)**, **cell wall/membrane/envelope biogenesis (M)**, **inorganic ion transport and metabolism (P)**, **nucleotide transport and metabolism (F)**, and **defense mechanisms (V)**.

Overall, the eggNOG-mapper results suggest that the selected assembly contains a broad and biologically plausible set of bacterial genes, including genes involved in metabolism, transport, transcriptional regulation, genome maintenance, cell envelope processes, and defense mechanisms. These annotations provide useful functional labels for interpreting the downstream RNA-seq differential expression results.

---

## 5.3 Interpretation of the genome annotation

The Prokka and eggNOG-mapper results together show that the selected SPAdes assembly can be converted into a functional gene catalogue. Prokka provided the gene coordinates and basic gene product annotations, while eggNOG-mapper expanded the functional annotation using orthology-based information such as COG categories, GO terms, EC numbers, KEGG orthology identifiers, and PFAM domains.

Several biologically relevant gene groups were identified in the annotation. Purine biosynthesis genes, including `purE`, `purK`, `purB`, `purC`, and `purS`, were detected in the genome. These genes are potentially relevant to bacterial nucleotide metabolism and may be useful for interpreting RNA-seq results if they show condition-specific expression changes. Multiple transporter-related genes were also annotated, suggesting that the genome encodes diverse nutrient uptake and ion transport systems. Stress response regulators and two-component regulatory systems were also identified, which may contribute to environmental adaptation.

The annotation also identified `vanA`, encoding a vancomycin/teicoplanin A-type resistance protein. This is consistent with the known vancomycin-resistant phenotype of *E. faecium* E745 and provides a useful sanity check that the annotation recovered an expected biologically relevant resistance determinant.

However, genome annotation alone only describes the presence and predicted function of genes. It does not indicate whether these genes are expressed, nor whether they are upregulated or downregulated under specific conditions. Therefore, the annotation results should not be interpreted as evidence of condition-specific activity by themselves. Instead, they provide the reference framework for RNA-seq read counting and for functional interpretation of differentially expressed genes in the subsequent analysis.