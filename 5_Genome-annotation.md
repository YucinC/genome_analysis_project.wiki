Genome annotation was performed to convert the selected Canu assembly into a biologically interpretable gene catalogue. Prokka was used for structural and basic functional annotation of the assembled genome, and eggNOG-mapper was used to expand the functional annotation with orthology-based information.

The annotation results provide the reference framework for later RNA-seq and Tn-seq interpretation. The Prokka GFF file provides gene coordinates for read counting, while the Prokka and eggNOG-mapper tables provide gene names, product descriptions, COG categories, GO terms, EC numbers, KEGG identifiers, and PFAM domains when available.

---

## 5.1 Prokka annotation

Prokka was used to annotate the selected Canu assembly. The main input was the Canu contig file, and the main outputs included the GFF file, predicted protein sequences, nucleotide sequences of predicted genes, and tabular annotation files.

The most important Canu Prokka output files were:

| Output file | Description | Downstream use |
|---|---|---|
| `E745_canu.gff` | Genome feature annotation, including gene coordinates | Used for RNA-seq and Tn-seq read counting |
| `E745_canu.faa` | Predicted protein sequences | Input for eggNOG-mapper |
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

Prokka annotation alone only indicates the presence and predicted function of genes in the genome. It does not show whether genes are expressed, differentially expressed, or important for mutant fitness under serum conditions.

---

## 5.2 eggNOG-mapper functional annotation

The predicted protein sequences from the Canu Prokka annotation were further annotated using eggNOG-mapper in HMMER mode. The eggNOG-mapper command used the Canu protein FASTA file as input:

```bash
emapper.py \
  -i E745_canu.faa \
  --itype proteins \
  -m hmmer \
  -d 2 \
  --output E745_canu_eggnog_hmmer
```

The main eggNOG-mapper output files were:

| Output file | Description |
|---|---|
| `E745_canu_eggnog_hmmer.emapper.annotations` | Main functional annotation table |
| `E745_canu_eggnog_hmmer.emapper.seed_orthologs` | Seed ortholog assignments |
| `E745_canu_eggnog_hmmer.emapper.hits` | Search hit information |

### Annotation coverage

The annotation coverage was checked from the Canu Prokka protein FASTA file and the Canu eggNOG-mapper annotation table.

| Annotation category | Count |
|---|---:|
| Total Prokka-predicted proteins | 3093 |
| eggNOG-mapper annotated proteins | 2892 |
| Proteins with COG category | 2506 |
| Proteins with GO terms | 448 |
| Proteins with EC number | 734 |
| Proteins with KEGG KO | 1577 |
| Proteins with PFAM domain | 2487 |
| eggNOG annotation rate | 93.5% |

The annotation rate was calculated as:

```text
2892 / 3093 x 100 = 93.5%
```

This indicates that most Canu Prokka-predicted proteins received at least one eggNOG-mapper annotation. Some proteins remained without detailed functional annotation, which is expected for bacterial genomes and should be treated cautiously during biological interpretation.

### COG category distribution

The COG category distribution was summarized from the `COG_category` column of `E745_canu_eggnog_hmmer.emapper.annotations` and saved as `E745_canu_COG_category_distribution.tsv`.

| COG category | Functional category | Count |
|---|---|---:|
| S | Function unknown | 620 |
| L | Replication, recombination and repair | 320 |
| G | Carbohydrate transport and metabolism | 264 |
| K | Transcription | 218 |
| J | Translation, ribosomal structure and biogenesis | 164 |
| M | Cell wall/membrane/envelope biogenesis | 143 |
| E | Amino acid transport and metabolism | 141 |
| P | Inorganic ion transport and metabolism | 129 |
| F | Nucleotide transport and metabolism | 97 |
| U | Intracellular trafficking, secretion, and vesicular transport | 92 |
| C | Energy production and conversion | 81 |
| T | Signal transduction mechanisms | 68 |
| O | Posttranslational modification, protein turnover, chaperones | 57 |
| I | Lipid transport and metabolism | 53 |
| H | Coenzyme transport and metabolism | 51 |
| D | Cell cycle control, cell division, chromosome partitioning | 45 |
| V | Defense mechanisms | 37 |
| Q | Secondary metabolites biosynthesis, transport and catabolism | 29 |
| N | Cell motility | 13 |

The largest category was **S: Function unknown**, showing that many predicted proteins still lack a precise functional assignment. Other abundant categories included replication/recombination/repair, carbohydrate transport and metabolism, transcription, translation, cell wall or envelope biogenesis, amino acid metabolism, inorganic ion transport, and nucleotide metabolism. These categories are consistent with a broad bacterial functional gene catalogue.

---

## 5.3 Interpretation of the genome annotation

Prokka provided gene coordinates and basic product annotations for the selected Canu assembly. eggNOG-mapper expanded this annotation using orthology-based information, including COG categories, GO terms, EC numbers, KEGG orthology identifiers, and PFAM domains.

Together, the Canu Prokka and eggNOG-mapper results indicate that the Canu assembly contains a broad and biologically plausible bacterial functional gene catalogue. These annotations support later interpretation of RNA-seq and Tn-seq results by connecting gene IDs to predicted functions and broader functional categories.

However, annotation alone does not show whether a gene is expressed, differentially expressed, or essential under serum conditions. Condition-specific conclusions should come from the RNA-seq and Tn-seq result tables, with annotation used as supporting functional context.

