## 1. Analyses in original research
#### 1.  How can a reliable reference genome of *E. faecium* be assembled, evaluated, and annotated?

**Hybrid genome sequencing and assembly**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Build a complete reference genome for downstream RNA-seq and Tn-seq mapping | PacBio RS II SMRT; Oxford Nanopore MinION (R7 chemistry); Illumina HiSeq; **Celera assembler v8.1**; **BWA v0.7.9a**; **SPAdes v3.0**; **SAMtools v0.1.18**; **Prokka v1.10**; **ResFinder** | Short reads, long reads, assembled contigs, corrected consensus sequence | Sequencing data generated from *E. faecium* E745; contig homology checked against **NCBI GenBank**; final assembly deposited in **NCBI GenBank CP014529–CP014535** | Clinical VRE isolate *E. faecium* E745, isolated from a rectal swab of a hospitalized patient during a Dutch hospital outbreak |

**Key experimental design details:**  
Corrected PacBio reads were assembled first. Illumina reads were aligned back for correction using BWA-MEM (`-M`). Low-coverage contigs were discarded. An unresolved plasmid gap was closed by assembling Illumina and MinION reads with SPAdes. Read coverage and base errors were checked with SAMtools. Final annotation was performed with Prokka, and resistance genes were identified with ResFinder.

**Result and interpretation:**  
A complete reference genome was generated, consisting of a closed chromosome of **2,765,010 nt** plus **6 complete plasmids** ranging from **9.3 kbp to 223.7 kbp**, with **3095 predicted coding sequences** in total. The assembly also revealed clinically relevant features, including the **vanA** resistance locus on plasmid **pE745-2**, **dfrG** on **pE745-6**, chromosomal **msrC**, and a pathogenicity island containing **esp**. This shows that the study obtained a finished and biologically interpretable reference genome rather than a draft assembly.

**Assembly finishing and plasmid validation**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Resolve plasmid structure and close remaining gaps | **NCBI GenBank** comparison; gap-spanning PCR; sequencing of PCR products; **SPAdes v3.0** | Non-overlapping plasmid contigs; Illumina reads; MinION 2D reads | Remaining contigs were compared against known plasmid sequences in GenBank, especially **pMG1** | Same E745 isolate; genomic DNA |

**Key experimental design details:**  
Five remaining contigs were found to correspond to plasmid **pMG1**. Their presumed order was inferred by homology and checked by gap-spanning PCR and sequencing. One unresolved gap was finally closed by hybrid assembly of Illumina and MinION reads using SPAdes.

**Result and interpretation:**  
This finishing step enabled completion of an additional plasmid sequence and explains how the study successfully bridged a plasmid gap using different sequencing technologies in a complementary way. Long reads helped resolve structure, short reads improved accuracy, and targeted PCR confirmed the inferred contig order.

---

#### 2. How does the assembled genome position within the phylogenetic and mobile genetic element context of related *E. faecium* strains?

**Core-genome phylogenetic placement**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Determine the evolutionary placement of E745 within global *E. faecium* diversity | **ParSNP**; **MEGA 7.0.26** | Complete genome sequence of E745 plus reference genomes | E745 genome generated in this study plus **72 published *E. faecium* genomes** representing global diversity | Genome sequences; no additional wet-lab tissue source for this analysis |

**Key experimental design details:**  
A core genome alignment was generated with ParSNP using `-c` and `-x`. A maximum-likelihood phylogeny was produced and visualized in MEGA with midpoint rooting.

**Result and interpretation:**  
E745 clustered within **clade A-1**, the hospital-associated lineage of *E. faecium*. This does not represent a full pairwise comparative genomics workflow, but it does establish the evolutionary context of the assembled genome and supports its relevance as a clinically adapted strain.

**Targeted homology comparison of mobile genetic elements**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Compare specific plasmid and prophage-associated regions to related known sequences | NCBI GenBank homology comparison | Plasmid contigs; prophage-like genomic region sequence | GenBank reference plasmid **pMG1**; published genomes including *E. faecium* **ATCC 700221** | Genome features of E745 |

**Key experimental design details:**  
Five unresolved plasmid contigs matched the known plasmid **pMG1**. In addition, a **58.4 kbp prophage-like cluster** induced in serum was found to have an essentially identical counterpart in *E. faecium* **ATCC 700221** with **99% nucleotide identity**.

**Result and interpretation:**  
These comparisons show that important mobile genetic elements in E745 are related to previously characterized elements in other *E. faecium* strains. The analysis is therefore best interpreted as contextual comparison of mobile regions rather than a full whole-genome comparison to one closely related isolate.

---

#### 3. How does gene expression in *E. faecium* differ between rich medium (BHI) and heat-inactivated human serum?

**RNA-seq differential expression analysis**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Compare transcriptomes between rich medium and serum growth | **Illumina HiSeq 2500**; ScriptSeq Complete Kit (Bacteria); **Rockhopper** (default strand-specific settings) | Total RNA, rRNA-depleted RNA, strand-specific cDNA libraries, paired-end RNA-seq reads | RNA generated from E745 cultures grown in **BHI** and **heat-inactivated human serum**; sequence reads deposited in **ENA PRJEB19025** | *E. faecium* E745 cultured in vitro in BHI broth and heat-inactivated type-AB human serum |

**Key experimental design details:**  
Approximately **3 × 10^7 cfu** were inoculated into **14 ml** BHI or heat-inactivated serum and grown at **37°C** to exponential phase. RNA was extracted after flash-freezing. **2.5 μg** total RNA was used for rRNA removal, and approximately **100 ng** rRNA-depleted RNA was used for strand-specific library preparation. Sequencing was **100 bp paired-end** with **3 biological replicates**.

**Result and interpretation:**  
RNA-seq generated **99.9 million** aligned reads in total and identified **3217 transcription units** and **651 predicted operons**. A total of **860 genes** were significantly differentially expressed between BHI and serum using the thresholds **q < 0.001** and fold change **>2 or <0.5**. This demonstrates that serum induces extensive transcriptional reprogramming in E745, consistent with major physiological adaptation to a nutrient-limited bloodstream-like environment.

**qRT-PCR validation of RNA-seq**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Independently confirm RNA-seq expression results | Maxima SYBR Green/ROX qPCR Master Mix; **StepOnePlus**; **StepOne analysis software v2.2**; **REST 2009 v2.0.13** | cDNA from RNA samples; qPCR Ct values | Same RNA preparations and biological comparison used for RNA-seq | Same E745 cultures grown in BHI and heat-inactivated serum |

**Key experimental design details:**  
**tufA** was used as the housekeeping control. Validation was performed with **3 biological replicates**.

**Result and interpretation:**  
RNA-seq and qRT-PCR measurements were highly concordant, with **r² = 0.98**. This provides strong technical support that the observed serum-responsive expression differences are reliable rather than artifacts of sequencing or normalization.

---

#### 4. Which genes and pathways are differentially expressed under serum conditions?

**Functional interpretation of RNA-seq results**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Identify major serum-responsive genes and pathways | Rockhopper output interpreted together with genome annotation and coverage plots | Differentially expressed gene list; annotated genome; transcript coverage patterns | RNA-seq dataset generated in this study, mapped onto the finished E745 genome | Same E745 strain grown in BHI and serum |

**Key experimental design details:**  
Differential expression was defined using **q < 0.001** and fold change **>2 or <0.5**. Serum-induced regions were inspected in the genome-wide expression plots.

**Result and interpretation:**  
The most prominent serum-responsive signal was the induction of a **purine biosynthesis gene cluster**, indicating increased demand for de novo nucleotide synthesis under serum conditions. In addition, a **58.4 kbp prophage-like region** showed elevated expression in serum. The paper therefore emphasizes pathway-level metabolic adaptation and mobile element-associated responses rather than only listing isolated genes.

**Integration of RNA-seq with Tn-seq hits**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Highlight genes whose serum-induced expression is linked to functional importance for serum growth | Cross-comparison of RNA-seq and Tn-seq outputs | Differential expression results plus serum-fitness gene set | Both datasets were generated within this study | Same E745 strain under the same comparison of BHI versus serum |

**Key experimental design details:**  
The authors explicitly compared genes upregulated in serum with genes whose disruption impaired fitness in serum.

**Result and interpretation:**  
**purD, purH, and purL** were both upregulated in serum and required for growth in serum, which strongly supports **nucleotide biosynthesis** as a central adaptive pathway. This overlap is one of the strongest integrative findings of the paper because it connects transcriptional change directly to phenotype.

---

#### 5. What regulatory or functional mechanisms may underlie these differential expression patterns?

**Tn-seq screen for serum fitness determinants**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Identify genes conditionally essential for growth in serum and infer the functional basis of serum adaptation | Mariner transposon system; modified delivery vectors **pZXL5 / pGPA1**; **Illumina HiSeq 2500**; **Galaxy**; **Bowtie 2**; **IGV**; **Cyber-T** | Transposon mutant library genomic DNA; Tn-seq single-end reads; mapped insertion counts; RPKM-normalized gene abundance values | Mariner transposon mutant library generated in E745; human serum from Sigma **H4522**; BHI controls | *E. faecium* mutant pools grown in BHI, native human serum, or heat-inactivated human serum |

**Key experimental design details:**  
For essentiality in BHI, **10 replicate** libraries were used. For serum fitness, washed mutant pools were inoculated into **14 ml** BHI or serum and incubated for **24 h at 37°C** without shaking. Sequencing was **50 nt single-end**. Reads were mapped using **16-nt genomic tags**. Insertion counts were summarized in **25-nt windows**. Insertions in the last 10% of genes were excluded. The significance threshold was **Benjamini-Hochberg corrected P < 0.05** with abundance difference **>2**.

**Result and interpretation:**  
The screen identified **37 genes** that significantly contributed to growth in human serum. Key categories included **carbohydrate uptake genes** such as **manZ_3, manY_2, ptsL**, a putative regulator **algB**, and multiple **purine/pyrimidine biosynthesis genes** including **guaB, purA, pyrF, pyrK_2, purD, purH, purL, purQ, purC**. Together, these results indicate that serum adaptation depends primarily on metabolic functions, especially **de novo nucleotide biosynthesis** and **PTS-mediated carbohydrate uptake**, rather than on a single classical virulence determinant.

**Functional interpretation of Tn-seq and RNA-seq together**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Infer mechanistic explanations for the observed expression and fitness patterns | Comparative biological interpretation; no dedicated regulatory network inference software reported | Tn-seq fitness genes; RNA-seq differential expression patterns; annotated genome | Internal integration of datasets generated in this paper plus prior literature-based biological knowledge | Same E745 strain; serum treated as a bloodstream-like nutrient-poor environment |

**Key experimental design details:**  
The authors interpreted the data in the context of serum nutrient limitation and bacterial metabolic adaptation.

**Result and interpretation:**  
The paper supports several mechanistic interpretations. First, serum appears to impose **nucleotide limitation**, explaining why de novo purine and pyrimidine biosynthesis genes are both induced and required. Second, **PTS-related carbohydrate uptake** likely becomes critical because serum contains limited freely available carbohydrates, especially glucose. Third, several mutations in genes involved in **cell wall or membrane remodeling** increased fitness slightly in serum, suggesting that some non-essential envelope remodeling processes may impose costs under nutrient-poor conditions. Finally, induction of a prophage-like region suggests a possible host-environment response, although this was not mechanistically dissected further. The study therefore explains these patterns mainly at the **functional** level rather than through formal reconstruction of a gene regulatory network.

---

#### 6. How may these serum-responsive genes and mechanisms contribute to pathogenicity in humans, and what implications might they have for future therapeutic or preventive strategies?

**Isolation of individual transposon mutants and growth validation**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Confirm that candidate genes truly affect serum growth at the single-mutant level | PCR-based mutant retrieval from pooled library; colony PCR; viable count assay; Student’s *t*-test | Targeted transposon mutants; viable CFU measurements in BHI and serum | Mutants were recovered directly from the E745 transposon library | Individual E745 mutant strains grown in BHI and heat-inactivated serum |

**Key experimental design details:**  
Five mutants were isolated: **purD, purH, pyrF, pyrK_2, and manY_2**. Approximately **3 × 10^5 cfu** were inoculated into **1.4 ml** medium. Cultures were grown for **24 h at 37°C** without shaking in triplicate.

**Result and interpretation:**  
All five mutants showed growth comparable to wild type in BHI but were significantly impaired in human serum. This confirms that the serum-associated fitness genes identified by Tn-seq are genuine contributors to growth under bloodstream-like conditions rather than only statistical signals from pooled mutant analysis.

**Zebrafish intravenous infection model**

| Purpose in the paper | Software / platform (version) | Input data type | Input data source | Biological source / material |
|---|---|---|---|---|
| Test whether serum-fitness genes also contribute to virulence in vivo | Zebrafish infection assay; Log-rank (Mantel-Cox) test with Bonferroni correction | Wild-type and mutant bacterial suspensions; host survival data | WT E745 and selected mutants generated in this study; zebrafish embryos from The Bateson Center | **London wild-type zebrafish embryos** injected into the circulation |

**Key experimental design details:**  
The **pyrK_2** and **manY_2** mutants were tested. Embryos were injected at **30 h post fertilization** with approximately **1.2 × 10^4 CFU** and monitored up to **90 h post infection**. Experiments were performed in triplicate.

**Result and interpretation:**  
Both mutants were significantly attenuated in virulence compared with wild type. At **92 h post infection**, survival was **53%** for embryos infected with WT E745, compared with **88%** for the **manY_2** mutant and **83%** for the **pyrK_2** mutant. This links serum adaptation directly to pathogenicity and supports the conclusion that **nucleotide biosynthesis** and **carbohydrate metabolism** are promising target areas for future anti-infective development against multidrug-resistant *E. faecium* bloodstream infection.

---

## 2. Project plan - Yuxin Cheng
### 1. Aim of project

The overall aim of this project is to reproduce the main analyses of the study on E. faecium survival and growth in human serum, and to further extend the study through additional analyses in order to better understand the genetic basis and biological mechanisms underlying bloodstream adaptation and pathogenicity.

**More specifically, the project aims to:**
-  Reproduce the key results related to genes associated with E. faecium growth in human serum;
-  Examine the biological functions and pathways of candidate genes involved in serum survival and proliferation;
-  Perform additional analyses to further evaluate the robustness, functional relevance, or broader pathogenic significance of these genes.

**And the aim can be specify to listed questions:**
1. How can a reliable reference genome of E. faecium be assembled, evaluated, and annotated?
2. How does the assembled genome position within the phylogenetic and mobile genetic element context of related E. faecium strains?
3. How does gene expression in E. faecium differ between rich medium (BHI) and heat-inactivated human serum?
4. Which genes and pathways are differentially expressed under serum conditions?
5. What regulatory or functional mechanisms may underlie these differential expression patterns?
6. How may these serum-responsive genes and mechanisms contribute to pathogenicity in humans, and what implications might they have for future therapeutic or preventive strategies?

The following plan is designed based on the specified questions. And question 1-5 are the main part for analysis.

---

### 2. Analysis

| Analysis block | Analysis method in this project | Software in this project | Input data | Data source | Reason for the project choice | Estimated time (2 cores) |
|---|---|---|---|---|---|---|
| Reads quality control | Quality check of Illumina reads before and after preprocessing | FastQC | Raw Illumina DNA-seq reads and RNA-seq reads (FASTQ) | RNA-seq reads from ENA PRJEB19025; Illumina reads generated from E. faecium E745 genome sequencing (as described in the paper) | This is required by the project and is a standard first step for reproducible downstream analysis. | ~10 min |
| Short reads preprocessing | Adapter and quality trimming of Illumina short reads | Trimmomatic | Raw Illumina reads (FASTQ) | Same Illumina sequencing datasets used for genome polishing and RNA-seq in the paper | The paper used Illumina reads in downstream assembly correction and RNA-seq analysis, so trimming is a reasonable standard preprocessing step in the project workflow. | ~30 min per file |
| DNA assembly | PacBio-based bacterial genome assembly | Canu | PacBio long reads (FASTQ/FASTA) | PacBio RS II SMRT sequencing data generated from E. faecium E745 (paper dataset) | Canu is the closest long-read assembler in the provided software list for reproducing the PacBio-led assembly logic of the paper. | ~6 h |
| Assembly evaluation | Statistical assembly evaluation | QUAST | Assembled genome contigs (FASTA) | Assembly generated in this project (based on PacBio reads) | QUAST provides a standardized evaluation of contiguity and assembly quality suitable for a course project. | <10 min |
| Structural and functional annotation | Structural and functional annotation of the assembled bacterial genome | Prokka | Assembled genome (FASTA) | Final assembled genome corresponding to E. faecium E745 (reference deposited in NCBI GenBank CP014529–CP014535) | This directly matches the paper and is the most appropriate bacterial annotation tool in the provided list. | <5 min |
| Genome comparison | Genome comparison with a closely related genome | BLAST | Annotated genome (FASTA) + reference genome sequences | Reference genomes and plasmids from NCBI GenBank (e.g. pMG1 plasmid; E. faecium ATCC 700221) | BLAST is explicitly listed in the project software sheet and is a direct executable option for sequence-level genome comparison. | <1 min |
| RNA-seq read alignment | Alignment of bacterial RNA-seq reads against the assembled genome | BWA | Clean RNA-seq reads (FASTQ) + assembled genome (FASTA) | RNA-seq dataset from ENA PRJEB19025; reference genome from this study | Among the provided aligners, BWA is the most suitable listed option for bacterial RNA reads aligned to a bacterial reference genome. | ~15–20 min per paired-end dataset |
| Differential expression analysis | Read counting followed by differential expression testing | HTSeq + DESeq2 | Aligned RNA-seq reads (BAM) + genome annotation (GFF) | BAM files generated from RNA-seq alignment + annotation from Prokka | Since Rockhopper is not in the provided software sheet, HTSeq + DESeq2 is the clearest standard replacement using the available tools. | ~4h |
 
### 3. Extra analyses

| Analysis question | Software | Required input | Expected output | Estimated time (2 cores) |
|---|---|---|---|---|
| Genome assembly with Illumina and Nanopore reads |  SPAdes | Trimmed Illumina reads; trimmed/filterted Nanopore reads | Alternative assembled contigs/scaffolds for comparison with the main assembly | ~4–8 h |
| Assembly evaluation (extra methods) | BUSCO | Assembled genome FASTA file | BUSCO completeness report with proportions of complete, fragmented, and missing benchmark genes | ~1 h |
| Annotation refinement | eggNOGmapper | Predicted protein sequences from the assembled and annotated genome | Refined functional annotation table with orthologous groups and functional categories | ~ 13 h |
| Plasmid identification | BLAST | Assembled contigs or suspected plasmid sequences in FASTA format | BLAST hits indicating similarity to known plasmid sequences or plasmid-associated genes | ~1 min |
| SNP calling | BCFtools | Mapped reads in BAM format; reference genome FASTA | VCF file containing called SNPs and small variant statistics | ~1 h |
| Evaluate antibiotic resistance potential | BLAST | Assembled genome sequence or predicted gene sequences in FASTA format; reference resistance gene database | BLAST hit table of candidate antibiotic resistance genes and their sequence similarity | ~1 min |
| Identify essential genes for growth in human serum based on the Tn-Seq data analysis | DESeq2 | Gene-level count matrix derived from Tn-seq insertion data; sample information table | Differential abundance results highlighting genes significantly depleted after growth in human serum | few min |

---
### 4. Planned Analyses sequence
| Step | Research content | Software | Estimated time (2 cores) |
|---|---|---|---|
| 1 | Quality check of Illumina reads before and after preprocessing | FastQC | ~10 min |
| 2 | Adapter and quality trimming of Illumina short reads | Trimmomatic | ~30 min per file |
| 3 | PacBio-based bacterial genome assembly | Canu | ~6 h |
| 4 | Alternative genome assembly using Illumina and Nanopore reads | SPAdes | ~4–8 h |
| 5 | Statistical assembly evaluation | QUAST | <10 min |
| 6 | Additional assembly completeness evaluation | BUSCO | ~1 h |
| 7 | Structural and functional annotation of the assembled bacterial genome | Prokka | <5 min |
| 8 | Functional annotation refinement | eggNOGmapper | ~1–3 h |
| 9 | Genome comparison with a closely related genome | BLAST | <1 min |
| 10 | Alignment of bacterial RNA-seq reads against the assembled genome | BWA | ~15–20 min per paired-end dataset |
| 11 | Read counting and differential expression analysis | HTSeq + DESeq2 | ~4 h |
| 12 | Identification of candidate genes important for growth in human serum based on Tn-seq count analysis | DESeq2 | ~30 min–2 h |

#### Flowchart for project
![project_image](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_literature/flowchart.jpg)


---

### 5. Time frame and checkpoints 



| Time point | Project milestone | Required analysis before checkpoint |
|---|---|---|
| 10/4 | Complete project plan | — |
| 21/4 | Complete Genome assembly | FastQC, Trimmomatic, Canu, SPAdes |
| 24/4 | Complete Genome masking | QUAST, BUSCO |
| 28/4 | Complete Genome annotation | Prokka, eggNOGmapper |
| 05/5 | Complete Comparative Genome assembly | BLAST |
| 11/5 | Complete RNA mapping | BWA |
| 13/5 | Reading Counting | HTSeq |
| 19/5 | Differential Gene Expression analysis | DESeq2 |
| 22/5 | Wiki | — |
| 26/5 | Project presentation | — |




---

### 6. Project directory and file arrangement
![project_image](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_literature/image.png)

The folder `0_project_plan_and_literature` contains the planning documents, research questions, literature files, and background materials that define the scope of the project.

The folder `1_data` is intended for data organization and indexing rather than for storing the full raw datasets. 

The folder `2_code` is intended for scripts organization and all codes for the whole ananlyses workflow will be stored in the file. 

The remaining folders store the output results, parameter setting and sumamry tables for each step in the work flow.

`file.gitignore` records the file types don't need to sync with github, eg. `1_data`.

`readme` file offers instruction for the whole repository desgin and some useful linux commands.
