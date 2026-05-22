# Restructured interpretation and question coverage

This page reorganizes the project interpretation around the required Grade 4 questions and the Grade 5 analyses that were actually performed or are supported by available results. It does not include plasmid identification or SNP-calling sections, because those analyses were not performed as standalone project analyses. Antibiotic resistance potential is updated using the available ResFinder and PointFinder output.

## 1. Data quality and preprocessing

### Evidence from FastQC

FastQC was used for the short-read datasets: Illumina genomic reads, RNA-seq reads, and Tn-seq reads. Nanopore reads were provided as FASTA files and therefore were not suitable for standard FastQC quality-score interpretation. PacBio read quality was considered mainly through assembly and assembly evaluation.

The Illumina genomic reads were generally acceptable, with the main issue being declining quality toward the 3' end of read 2. Raw RNA-seq reads showed stronger quality problems, including high adapter content of approximately 45%, declining terminal quality, and overrepresented sequences. Tn-seq reads did not show strong adapter contamination by standard FastQC, but later Tn-seq-specific inspection showed that they still required transposon/read-structure-specific trimming before mapping.

FastQC failures can arise from adapter contamination, low-quality read tails, overrepresented sequences, non-random base composition, and library-specific biases. In RNA-seq, per-base sequence content and GC warnings are not always evidence of poor data because transcript abundance and library preparation can make RNA-seq reads non-random. The most important FastQC modules for trimming decisions were adapter content, per-base sequence quality, and overrepresented sequences.

### Trimming and read retention

Trimmomatic was used for short-read preprocessing with the key parameters:

```bash
ILLUMINACLIP:<adapters>:2:30:10
TRAILING:20
SLIDINGWINDOW:4:20
MINLEN:36
```

The Q20 threshold was chosen as a balance between removing unreliable bases and retaining enough data. A lower threshold would retain more noisy sequence, while a higher threshold could discard too much useful sequence.

| dataset | input read pairs | both surviving | forward only | reverse only | dropped |
|---|---:|---:|---:|---:|---:|
| Illumina genomic DNA | 1,666,667 | 1,666,564 (99.99%) | 103 (0.01%) | 0 (0.00%) | 0 (0.00%) |
| RNA-seq BHI combined | 74,272,401 | 39,023,215 (52.54%) | 30,694,214 (41.33%) | 421,697 (0.57%) | 4,133,275 (5.57%) |

Trimming improved RNA-seq read quality by reducing adapter content from about 45% to below 5% and reducing terminal quality decay. The trade-off was loss of paired-end information, especially in RNA-seq, where many reads survived only as singletons. This can reduce effective read depth and affect downstream mapping or differential expression power, but trimming was justified because the untrimmed reads had clear technical problems.

## 2. Genome assembly and assembly evaluation

### Assembly approaches

Two assembly strategies were compared. SPAdes was used as a graph-based assembler and produced a more fragmented assembly. Canu was used for long-read assembly and produced fewer, longer contigs. Canu includes a read-correction step in which overlaps among long reads are used to reduce sequencing errors before contig construction.

K-mers are fixed-length subsequences used by de Bruijn graph assemblers such as SPAdes. Small k-mers improve graph connectivity in low-coverage regions but can make repeats more ambiguous. Large k-mers can resolve repeats better but require higher read quality and coverage. SPAdes uses multiple k-mer sizes to balance these trade-offs.

### Assembly results

| assembly | total length (bp) | largest contig (bp) | contigs | main interpretation |
|---|---:|---:|---:|---|
| SPAdes | 3,126,575 | 714,133 | 36 filtered / 126 raw | more fragmented but showed clearer direct E745 collinearity |
| Canu | 3,115,034 | 2,762,475 | 10 | more contiguous and selected for downstream analysis |
| public E745 reference | 3,168,410 | 2,765,010 chromosome | 1 chromosome + 6 plasmids | finished reference remains more complete/resolved |

Both assemblies recovered most of the expected *E. faecium* E745 genome size. Both were slightly shorter than the public reference, which may reflect unresolved repeats, incomplete plasmid reconstruction, collapsed regions, or differences in sequencing data and assembly methods.

BUSCO with `bacteria_odb12` showed 98.3% completeness for both SPAdes and Canu, with 96.6% single-copy, 1.7% duplicated, 1.7% fragmented, and 0.0% missing BUSCOs. This suggests that both assemblies recovered most conserved bacterial gene content, while QUAST and MUMmer highlighted differences in contiguity and structure.

### Reference comparison and assembly choice

MUMmer/NUCmer alignments were filtered with `delta-filter -q -r` to keep best reciprocal alignments before plotting. SPAdes showed clearer direct collinearity to the published E745 reference but was more fragmented. Canu showed higher contiguity and a largest contig close to the expected chromosome size, but its E745 MUMmerplot was less straightforward and required cautious interpretation.

For downstream annotation, RNA-seq, and Tn-seq analyses, the Canu assembly was selected because its contiguity made it more practical as a working reference. The public reference remains the best-resolved finished genome, and the less linear Canu-vs-reference MUMmerplot remains a limitation.

## 3. Genome annotation and annotation refinement

### Prokka and eggNOG annotation

Prokka was used to annotate the selected Canu assembly. It predicted 3,093 CDS features, 3,164 genes, 70 tRNAs, and 1 tmRNA. Prokka provided the gene coordinates used for RNA-seq and Tn-seq counting.

eggNOG-mapper was run on the Canu Prokka protein set and annotated 2,892 of 3,093 predicted proteins, giving an annotation rate of 93.5%. Functional annotation included COG categories, GO terms, EC numbers, KEGG KO identifiers, and PFAM domains when available.

| annotation category | count |
|---|---:|
| Total Prokka-predicted proteins | 3,093 |
| eggNOG-mapper annotated proteins | 2,892 |
| Proteins with COG category | 2,506 |
| Proteins with GO terms | 448 |
| Proteins with EC number | 734 |
| Proteins with KEGG KO | 1,577 |
| Proteins with PFAM domain | 2,487 |
| eggNOG annotation rate | 93.5% |

The largest COG category was `S: Function unknown` with 620 proteins. This is expected for bacterial genome annotation and explains why some genes remain difficult to interpret. Hypothetical or poorly annotated genes can be followed up using eggNOG, BLAST, conserved-domain searches, KEGG mapping, synteny, and experimental validation.

### Annotation refinement example

One useful eggNOG-supported example is the nucleotide biosynthesis group, including `purA`, `purQ`, and `purH`. These genes were important in the integrated RNA-seq/Tn-seq interpretation and are associated with purine biosynthesis. KEGG KO, EC, and COG annotations help connect these genes to metabolic pathway context rather than only a single product name. This supports their interpretation as metabolism-related candidates, but annotation alone does not show expression or fitness importance; that evidence comes from RNA-seq and Tn-seq.

### Vancomycin-related annotation

eggNOG annotation included vancomycin-resistance-associated terms such as `vanB`, `vanZ`, `vanS`, and VanY-related functions. ResFinder later provided stronger supplementary evidence for glycopeptide resistance through `VanHAX` hits. Operon completeness and exact genomic organization still require more detailed inspection.

## 4. Mapping, read counting, and expression analysis

### Mapping and replicate structure

RNA-seq reads were mapped to the Canu assembly using BWA, counted with HTSeq-count against Canu Prokka CDS features, and analyzed with DESeq2. RNA-seq PCA showed clear separation between BH and serum samples along PC1, which explained 99.23% of the variance. The sample distance heatmap also clustered samples by condition, suggesting that condition was the dominant source of expression variation.

Tn-seq reads required additional read-structure-specific trimming. After trimming, Bowtie2 mapping rates improved to about 73-84%, supporting the trimming strategy. Tn-seq PCA and sample distance plots were used as sample-level checks for insertion-count profiles.

### Read counting and normalization

HTSeq-count produced gene-level count tables. For RNA-seq, low-count genes were filtered before DESeq2 using a total-count threshold of at least 10 counts across samples. DESeq2 requires normalization because sequencing depth and library composition differ among samples. DESeq2 estimates size factors and normalizes counts before differential testing.

For differential expression, DESeq2 results were sorted by adjusted p-value because this prioritizes genes with the strongest statistical evidence after multiple-testing correction. Effect size was interpreted using log2 fold change.

### RNA-seq results and comparison with the paper

The RNA-seq analysis identified 1,246 significant genes using `padj < 0.05` and `abs(log2FoldChange) >= 1`: 630 genes were upregulated in serum and 616 were higher in BH/BHI. Differences from the published article may be caused by different assemblies and annotations, different mapping/counting workflows, different statistical tools and thresholds, and conservative gene-name matching.

The strict gene-name comparison with the original paper supported overlap for genes such as `purN`, `gspA_1`, `gspA_2`, `dppE`, `dppC`, `oppB`, `oppD_2`, `lacC_1`, `yclQ`, and `bioY2`. These matched genes point to purine biosynthesis, peptide transport, stress response, carbohydrate metabolism, and nutrient acquisition.

To increase statistical power in expression analysis, the most useful improvements would be more biological replicates, better-balanced experimental design, consistent read quality, careful control of batch effects, and validation of selected genes by qRT-PCR.

## 5. Tn-seq: conditionally important genes for growth or survival in human serum

Tn-seq measures mutant insertion abundance, not gene expression. A negative log2 fold change in `Serum_vs_BHI` means that mutants disrupted in that gene were less abundant in serum than in BHI. Such genes may be conditionally important for growth or survival in serum, but they should not be called universally essential.

| rank | gene/locus | condition | Tn-seq evidence | possible role in serum fitness | comparison with original study |
|---:|---|---|---|---|---|
| 1 | `purA` | Serum and HSerum | lower mutant abundance in serum-related comparisons | purine biosynthesis | matched original serum-growth table |
| 2 | `purQ` | Serum | lower mutant abundance in Serum | purine biosynthesis | matched original serum-growth table |
| 3 | `purH` | Serum | lower mutant abundance in Serum | purine biosynthesis | matched original serum-growth table |
| 4 | `pyrF` | HSerum | lower mutant abundance in HSerum | pyrimidine biosynthesis | matched original serum-growth table |
| 5 | `rpoN1` | Serum and HSerum | lower mutant abundance in serum-related comparisons | transcriptional regulation | matched original serum-growth table |
| 6 | `ptsI` | Serum | lower mutant abundance in Serum | carbohydrate uptake / PTS | matched original serum-growth table |
| 7 | `pyrC` | Serum | RNA-seq induced and Tn-seq depleted in integrated local analysis | pyrimidine biosynthesis | not in the strict matched paper table used here |
| 8 | `brnQ_1` | Serum | RNA-seq induced and Tn-seq depleted in integrated local analysis | branched-chain amino acid transport | not in the strict matched paper table used here |
| 9 | `menE` | Serum | RNA-seq induced and Tn-seq depleted in integrated local analysis | menaquinone-related metabolism | not in the strict matched paper table used here |
| 10 | `dgaR_2` | Serum and HSerum | strong lower mutant abundance in serum-related comparisons | transcriptional regulation | not directly matched by gene name |
| 11 | `manZ_4` | Serum and HSerum | lower mutant abundance in serum-related comparisons | PTS carbohydrate transport | not directly matched by gene name |
| 12 | `ybhL` | Serum / Serum vs HSerum | lower mutant abundance in serum comparisons | inner membrane function | not directly matched by gene name |

The Tn-seq workflow included read-structure inspection, Tn-seq-specific trimming, Bowtie2 mapping to the Canu assembly, gene-level HTSeq-counting, and DESeq2 analysis. The Tn-seq PCA, sample-distance heatmap, MA plots, and volcano plots in the Tn-seq page support the conclusion by showing condition-level differences and significant features with lower mutant abundance in serum-related conditions.

## 6. Integrated biological interpretation

The combined RNA-seq and Tn-seq results suggest that *E. faecium* responds to serum through changes in metabolism, nutrient acquisition, stress response, and regulation. RNA-seq identifies transcriptionally responsive genes, while Tn-seq identifies genes whose disruption changes mutant fitness.

Genes supported by both evidence layers, such as `purA`, `purQ`, `purH`, `pyrC`, `rpoN1`, `brnQ_1`, and `menE`, are stronger follow-up candidates than genes supported by only one data type. However, RNA-seq induction does not prove essentiality, and Tn-seq depletion does not by itself prove mechanism.

These mechanisms may help *E. faecium* adapt to host-associated or bloodstream-like environments by supporting nutrient acquisition, nucleotide metabolism, and stress adaptation. This is a pathogenicity-related interpretation, not a direct virulence claim. Experimental validation would be needed to connect these genes to infection outcomes.

## 7. Antibiotic resistance potential using ResFinder and PointFinder

ResFinder and PointFinder results provide stronger AMR evidence than annotation alone. The results should still be interpreted as genotype-based predictions, not phenotypic susceptibility testing.

### Acquired resistance genes detected by ResFinder

| class | determinant | identity / coverage | contig | predicted phenotype |
|---|---|---|---|---|
| Aminoglycoside | `aac(6')-Ii` | 99.64% identity, 100% coverage | `tig00000001` | tobramycin, dibekacin, gentamicin, sisomicin, netilmicin |
| Macrolide / streptogramin B | `msr(C)` | 98.99% identity, 100% coverage | `tig00000001` | erythromycin, telithromycin, quinupristin, pristinamycin IA, virginiamycin S |
| Glycopeptide | `VanHAX` | 100% identity, 100% coverage | `tig00000005` | vancomycin, teicoplanin |
| Glycopeptide | `VanHAX` | 99.96% identity, 99.96% coverage | `tig00000005` | vancomycin, teicoplanin |

The species-specific phenotype table for *E. faecium* predicted resistance to 6 of 12 listed antimicrobials: erythromycin, teicoplanin, ciprofloxacin, ampicillin, vancomycin, and gentamicin. It reported no detected resistance for chloramphenicol, linezolid, tigecycline, tetracycline, quinupristin+dalfopristin, and fosfomycin. The "No resistance" category means that no known determinant was detected in the database, not that resistance is impossible.

### PointFinder mutations

PointFinder reported known mutations in `gyrA`, `parC`, and `pbp5`.

| gene | mutation | amino acid change | predicted resistance |
|---|---|---|---|
| `gyrA` | `gyrA p.E87G` | E -> G | nalidixic acid, ciprofloxacin |
| `parC` | `parC p.S80I` | S -> I | nalidixic acid, ciprofloxacin |
| `pbp5` | multiple listed mutations, including `p.V24A`, `p.S27G`, `p.R34Q`, `p.G66E`, `p.A68T`, and others | multiple | ampicillin |

PointFinder used `blast` as the mapping method according to `PointFinder_table.txt`. These mutation results support predicted fluoroquinolone and ampicillin resistance. They are distinct from acquired resistance genes detected by ResFinder.

### Why AMR evaluation matters

Evaluating antibiotic resistance potential is important because *E. faecium* is a clinically relevant opportunistic pathogen. AMR predictions help interpret treatment challenges, infection-control risk, and whether serum-adaptation genes occur in a strain with clinically important resistance determinants. Final resistance conclusions should ideally be supported by curated AMR screening and phenotypic susceptibility testing.


## Question coverage checklist

| question | current status | evidence file or result used | what is missing | suggested action |
|---|---|---|---|---|
| G4 Q1 data quality | answered | `2_Data-preprocessing.md`, FastQC summaries | raw FastQC HTML not embedded | keep images/reports available |
| G4 Q2 FastQC fails | answered | `2_Data-preprocessing.md` | exact overrepresented sequences not identified | inspect FastQC HTML if needed |
| G4 Q3 reads discarded after trimming | partially answered | Trimmomatic summary in `2_Data-preprocessing.md` | full RNA serum/Tn-seq trimming counts not summarized in one table | add all trimming logs if required |
| G4 Q4 trimming effect | answered | `2_Data-preprocessing.md` | none major | no action |
| G4 Q5 quality after trimming | answered | re-FastQC section | some images only, limited quantitative summary | add MultiQC table if available |
| G4 Q6 trimming thresholds | answered | Trimmomatic parameters | none major | no action |
| G4 Q7 assembler plots/reports | answered | SPAdes/Canu logs and assembly pages | raw logs not fully summarized | no action |
| G4 Q8 informative assembly steps | answered | Canu correction error/log, SPAdes outputs, QUAST/BUSCO | none major | no action |
| G4 Q9 expected vs obtained contigs | answered | reference genome and QUAST | none major | no action |
| G4 Q10 assembler differences | answered | SPAdes vs Canu comparison | none major | no action |
| G4 Q11 k-mers | answered | SPAdes section | none major | no action |
| G4 Q12 read correction | answered | Canu section | none major | no action |
| G4 Q13 assembly vs reference | answered | QUAST/MUMmer | detailed misassembly table not included | optional QUAST misassembly summary |
| G4 Q14 better/worse than public reference | answered | assembly evaluation conclusion | public reference remains finished assembly | no action |
| G4 Q15 annotation feature types/trust | answered | Prokka/eggNOG section | feature-confidence discussion could be longer | optional expansion |
| G4 Q16 annotation quality | answered | eggNOG annotation rate, COG distribution | no independent manual validation | optional BLAST/domain validation |
| G4 Q17 feature counts vs authors | answered / partially limited | Prokka `E745_canu.tsv`; `8_Interpretation_supporting_tables/prokka_feature_counts.tsv` | exact published feature-count table not directly available | use Prokka counts and explain differences cautiously |
| G4 Q18 hypothetical proteins | answered | Prokka `E745_canu.tsv`; `8_Interpretation_supporting_tables/hypothetical_protein_summary.tsv` | none major | integrate exact count and percentage into annotation section |
| G4 Q19 mapping percentage | answered | RNA/Tn-seq mapping sections | RNA mapping rate details less explicit than Tn-seq | add RNA mapping-rate table if available |
| G4 Q20 coverage differences | partially answered | mapping/QC and MUMmer/coverage discussion | genome-wide coverage plot/table not clearly summarized | add coverage plot/table if available |
| G4 Q21 replicate differences | answered | RNA PCA/sample distance; Tn-seq PCA/sample distance | none major | no action |
| G4 Q22 counts per gene | partially answered | DESeq2 filtering and count matrices | histogram/count distribution not shown here | add count histogram if required |
| G4 Q23 expression differs from paper | answered | RNA comparison section | none major | no action |
| G4 Q24 sample clustering | answered | PCA/sample-distance plots | none major | no action |
| G4 Q25 sorting DE results | answered | DESeq2 sections | none major | no action |
| G4 Q26 normalization | answered | DESeq2 size factors | none major | no action |
| G4 Q27 statistical power | answered | expression analysis discussion | none major | no action |
| G5 1.1 downstream assembly choice | answered | QUAST/BUSCO/MUMmer | none major | no action |
| G5 1.2 largest contigs | answered | SPAdes/Canu assembly pages | none major | no action |
| G5 1.3 assembly accuracy | answered cautiously | MUMmer and BUSCO | no polishing validation | note limitation |
| G5 1.4 total length vs expected | answered | QUAST/reference table | none major | no action |
| G5 2.1 BUSCO dataset | answered | `bacteria_odb12` | none major | no action |
| G5 2.2 fragmented BUSCO gene | partially answered | BUSCO screenshots | specific gene name/function not transcribed | extract BUSCO full table |
| G5 2.3 multi-copy BUSCO gene | partially answered | BUSCO screenshots | specific gene name/copy count/function not transcribed | extract BUSCO full table |
| G5 2.4 synteny filtering | answered | MUMmer `delta-filter -q -r` | none major | no action |
| G5 2.5 rearrangements | answered cautiously | MUMmerplot interpretation | exact breakpoints not listed | optional detailed alignment table |
| G5 3.1 eggNOG protein investigation | partially answered | `purA/purQ/purH` discussion | one protein could be expanded with exact OG/KO/reaction IDs | add focused example if needed |
| G5 3.2 vancomycin operon genes | partially answered | eggNOG + ResFinder `VanHAX` | operon completeness not fully mapped | inspect genomic context |
| G5 3.3 KEGG pathway completeness | missing | eggNOG KEGG annotations available | KEGG Mapper analysis not documented | run/record KEGG Mapper or mark not performed |
| G5 6.1 resistant/sensitive antibiotics | answered | `pheno_table_enterococcus_faecium.txt` | phenotypic testing absent | report as WGS-predicted only |
| G5 6.2 `gyrA`/`parC` mutations | answered | `PointFinder_table.txt` | no independent SNP workflow | report as PointFinder result |
| G5 6.3 ResFinder mapping method | answered | `PointFinder_table.txt` shows `blast` for PointFinder; ResFinder output is sequence matching | exact ResFinder parameter log not included | add command/log if available |
| G5 6.4 AMR importance | answered | AMR interpretation | none major | no action |
| G5 7.1 Tn-seq data type | answered | Tn-seq section | none major | no action |
| G5 7.2 Tn-seq goal | answered | Tn-seq section | none major | no action |
| G5 7.3 serum-fitness genes and plot | answered | Tn-seq DESeq2 tables and plots | plots are referenced in page 7, not duplicated here | keep links available |
| G5 8 polishing | not applicable / not performed | no polishing outputs found | all correction counts and before/after QUAST missing | mark as future work |
| Plasmid identification | not applicable / not performed | no dedicated analysis | not required per current instruction | do not include as completed |
| SNP calling | not applicable / not performed | no VCF workflow | not required per current instruction | do not include as completed |

