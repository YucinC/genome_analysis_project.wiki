

# 1. Data preprocessing

## 1.1 FastQC

### Purpose

FastQC was used as the first quality control step for the **short-read datasets** in this project.  
The main goal was to detect technical problems before downstream analyses such as trimming, assembly, and read mapping.

The FastQC reports were used to inspect:

- per base sequence quality
- per sequence quality scores
- adapter content
- overrepresented sequences
- per base sequence content
- sequence duplication levels
- sequence length distribution

### Input data checked

FastQC was applied to the short-read datasets, including:

- Illumina genomic reads
- RNA-seq raw reads from BHI
- RNA-seq raw reads from serum
- RNA-seq trimmed reads
- Tn-seq reads

FastQC was **not considered appropriate for Nanopore reads** in this project, because the Nanopore data were provided as `.fasta.gz` files and therefore did not contain per-base quality scores.  
PacBio long reads were also not the main focus of FastQC-based quality interpretation here, because the main quality assessment for long-read assembly was instead reflected during assembly and assembly evaluation.

### How is the quality of the data?

#### Illumina genomic reads

The Illumina genomic reads showed overall acceptable quality.  
The main issue was that **read 2 showed a decline in quality toward the 3′ end**, suggesting that trimming of low-quality trailing bases was necessary.  
Adapter contamination appeared to be limited, so the main problem was not adapters but declining terminal quality.

#### Raw RNA-seq reads

For both the BHI and serum RNA-seq raw reads, the FastQC reports suggested that the raw data required trimming.

Main observations:

- **high adapter content**, around **45%**
- declining sequence quality toward the read ends
- some overrepresented sequences

For RNA-seq, a warning or fail in **Per Base Sequence Content** is not automatically a sign of bad data.  
RNA-seq libraries are not expected to behave like random genomic shotgun libraries, because transcript abundance, transcript structure, and library preparation biases can produce non-uniform base composition across read positions.  
For that reason, the most informative FastQC modules for trimming decisions were:

- **Per Base Sequence Quality**
- **Adapter Content**
- **Overrepresented Sequences**

#### Trimmed RNA-seq reads

After trimming, the RNA-seq read quality improved clearly.

Observed changes:

- adapter content dropped to **below 5%**
- terminal read quality improved
- the trimmed data were more suitable for mapping and expression analysis

#### Tn-seq reads

The Tn-seq datasets did not show strong evidence of adapter contamination.  
Based on the low adapter content, these datasets appeared less affected by the types of technical contamination seen in the raw RNA-seq data.

### What can generate FastQC “fails”, and do they matter?

The FastQC “fails” observed in this project can be explained by several different causes:

1. **low-quality 3′ read tails**  
   This is common in Illumina sequencing and can reduce mapping quality or introduce noise in assembly if not trimmed.

2. **adapter contamination**  
   Adapter sequence can interfere with alignment, inflate overrepresented-sequence warnings, and cause false sequence content patterns.

3. **overrepresented sequences**  
   These may represent adapter-derived fragments, but in RNA-seq they can also reflect highly abundant transcripts rather than contamination.

4. **non-random base composition in RNA-seq**  
   A fail in *Per Base Sequence Content* is common in RNA-seq and does not necessarily indicate poor-quality data.

So, not every FastQC fail has the same meaning.  
Some fails reflect **real technical problems that should be corrected**, while others are expected because of the biological or library-specific properties of the dataset.

### Conclusion

The FastQC step showed that:

- the genomic Illumina reads mainly needed **3′ quality trimming**
- the raw RNA-seq reads needed **adapter removal and quality trimming**
- the trimmed RNA-seq reads were substantially improved
- Tn-seq data showed relatively low adapter contamination
- Nanopore FASTA data were not suitable for standard FastQC interpretation

This step directly informed the trimming strategy used in the next stage.

---

## 1.2 Trimmomatic

### Purpose

Trimmomatic was used to remove technical artifacts and low-quality sequence from the short-read datasets before downstream analysis.  
The main aims were:

- remove adapter contamination
- trim low-quality trailing bases
- improve the overall quality of reads used for assembly and mapping
- discard reads that became too short after trimming

### Why trimming was needed

The FastQC reports suggested two main reasons for trimming:

- **quality decay toward the 3′ end**, especially in Illumina read 2 and raw RNA-seq reads
- **substantial adapter contamination** in the raw RNA-seq libraries

Therefore, trimming was expected to improve the reliability of downstream assembly and alignment-based analyses.

### Key parameters and rationale

The following Trimmomatic-related settings were used or considered central in this project:

- `ILLUMINACLIP`  
  removes adapter sequences

- `TRAILING:20`  
  removes low-quality bases from the 3′ end when the Phred score is below 20

- `SLIDINGWINDOW:4:20`  
  scans reads with a 4-base window and cuts when the average quality in the window falls below 20

- `MINLEN:36`  
  discards reads shorter than 36 bp after trimming

- `-phred33`  
  specifies Phred+33 quality encoding, which is standard for modern Illumina data

### What quality threshold was chosen, and why?

A threshold of **Q20** was used for trailing and sliding-window trimming.  
This is a common compromise between retaining enough data and removing clearly unreliable base calls.

The logic was:

- a **lower threshold** would keep more reads but also retain more sequencing noise
- a **higher threshold** would be more conservative but could remove too much useful sequence

Using `TRAILING:20` and `SLIDINGWINDOW:4:20` therefore provided a reasonable balance between read retention and quality improvement.

### How many reads were discarded after trimming?

`TODO: insert the exact number or percentage of discarded reads from the Trimmomatic summary or MultiQC report.`

This is an important point to report, because the amount of discarded data affects how much coverage remains for downstream analyses.

### How can trimming affect downstream analyses?

Trimming has both benefits and trade-offs.

#### Benefits

- improves read quality before mapping or assembly
- reduces technical artifacts caused by adapters
- decreases the number of unreliable terminal bases
- can improve alignment accuracy and reduce false positives in downstream analyses

#### Trade-offs

- reduces the total number of retained reads
- may reduce effective depth if trimming is very aggressive
- if over-trimmed, short fragments may be lost and assembly contiguity or quantification sensitivity may be affected

In this project, trimming was justified because the quality issues detected by FastQC were likely to interfere with later analyses if left uncorrected.

### How is the quality after trimming?

Post-trimming FastQC indicated that the read quality improved substantially.

Main improvements:

- adapter content in the RNA-seq data dropped from ~45% to **<5%**
- the strong 3′-end quality deterioration was reduced
- the trimmed reads became more suitable for downstream mapping and assembly

This supports the conclusion that the trimming step successfully removed the main technical issues without obviously over-processing the data.

### Conclusion

Trimmomatic was an important preprocessing step because it converted technically problematic short-read data into cleaner input for downstream analyses.  
The FastQC re-check after trimming showed that the preprocessing strategy worked as intended.

---

# 2. Gene assembly

## Overview

Two assemblers were used in this project:

- **SPAdes**
- **Canu**

These two assemblies were informative to compare because they differ both in **assembly algorithm** and in the **type of sequencing reads emphasized**.

A biologically realistic expectation for *E. faecium* E745 is not an assembly with hundreds of contigs.  
The public reference consists of:

- **1 chromosome**
- **6 plasmids**

So, a near-complete assembly would ideally approach **7 complete replicons**, although in practice repeats, coverage limitations, unresolved plasmids, and sequencing errors often increase fragmentation.

---

## 2.1 SPAdes

### Purpose

SPAdes was used to generate an assembly from short-read-supported data, with a workflow suitable for bacterial genome assembly.  
In this project, the assembly was run using:

- paired-end Illumina genomic reads
- PacBio reads merged into a single file for the hybrid assembly input

The `--isolate` mode was used because the target was a bacterial isolate genome.

### Why SPAdes?

SPAdes is widely used for bacterial genome assembly and is particularly suitable when accurate short reads are available.  
It is based on a **de Bruijn graph** strategy and performs well for microbial genomes, especially when read quality is high and coverage is sufficient.

### What information can be obtained from assembler output?

SPAdes produces several useful outputs and intermediate files, including:

- `contigs.fasta`
- `scaffolds.fasta`
- assembly graph files
- log files reporting k-mer stages and progress

These outputs help evaluate:

- assembly contiguity
- total assembly size
- number of contigs/scaffolds
- whether graph complexity suggests unresolved repeats or ambiguous structures

### What intermediate steps generate informative output?

SPAdes is informative because it reports progress through multiple internal stages, such as:

- read error correction
- graph construction
- graph simplification
- iterative assembly over multiple k-mer sizes

These steps can reveal whether the assembly is being limited by low coverage, graph ambiguity, or unresolved repeats.

### What are k-mers, and why do they matter?

A **k-mer** is a sequence fragment of length *k*.  
In de Bruijn graph assembly, reads are broken into overlapping k-mers to reconstruct the genome.

#### Small k-mers

Benefits:

- connect reads more easily
- help in low-coverage regions

Problems:

- increase ambiguity in repetitive regions
- can collapse similar sequences together

#### Large k-mers

Benefits:

- better resolution of repeats
- more specific graph connections

Problems:

- require better coverage and higher read quality
- may fragment the assembly if the data are noisy or sparse

SPAdes addresses this by using **multiple k-mer sizes**, which is one reason it works well for bacterial assemblies.

### Assembly result

The SPAdes assembly was more fragmented than the final Canu assembly.

Results from later evaluation showed:

- **126 contigs** in the BUSCO-evaluated assembly output
- **total length:** 3,126,575 bp
- **N50:** 293 kb
- **BUSCO completeness:** 98.3%

In a later QUAST-based comparison using filtered contig thresholds, the SPAdes assembly corresponded to:

- **36 contigs**
- **largest contig:** 714,133 bp

This shows that the raw assembly was fragmented, but a subset of longer contigs contained most of the assembled sequence.

### Interpretation

The SPAdes assembly recovered a large proportion of the genome and achieved high BUSCO completeness, which suggests that most expected bacterial core genes were present.  
However, the assembly remained fragmented compared with the more contiguous Canu result.

This fragmentation is likely related to:

- repeat structures
- plasmid complexity
- limitations of short-read graph resolution
- differences in input data type and assembly strategy

### Conclusion

SPAdes produced a biologically informative draft assembly with high completeness, but it was clearly more fragmented than the final Canu assembly.  
Its main strength is likely higher short-read-supported local sequence accuracy, while its main limitation here was lower contiguity.

---

## 2.2 Canu

### Purpose

Canu was used for long-read assembly of the *E. faecium* genome using Nanopore data.

Input used here:

- Nanopore reads: `E745_all.fasta.gz`
- estimated genome size: **2.8 Mb**

### Why Canu?

Canu is designed for noisy long-read data and follows an **overlap-layout-consensus (OLC)** strategy rather than a de Bruijn graph strategy.  
This makes it especially useful for resolving large repetitive structures and producing longer contigs from long sequencing reads.

### What does the read-correction step do?

Some assemblers, including Canu, perform **read correction** before the actual assembly.  
This step attempts to improve raw long reads by using overlaps between reads to reduce sequencing errors.

In practical terms, read correction:

- identifies agreement among overlapping reads
- corrects likely sequencing mistakes
- improves the reliability of the reads entering assembly
- can increase assembly contiguity and reduce false branches

This is especially important for Nanopore data, which usually have higher raw error rates than Illumina data.

### Initial assembly problem

The first Canu run reported that the read coverage was too low:

- read coverage: **2.59**
- default `stopOnLowCoverage = 10`

This suggested that either:

- the effective coverage was too low
- the genome size estimate and usable read content were mismatched
- the read set was insufficiently informative for standard correction/assembly settings

To continue the run, the low-coverage thresholds had to be relaxed.

### First Canu result

The first assembly attempt was clearly poor.

Results:

- **44 contigs**
- **total length:** 367,099 bp
- **N50:** 10 kb
- **BUSCO:**  
  - Complete: 0.0%  
  - Fragmented: 5.2%  
  - Missing: 94.8%

This indicated that the assembly was incomplete and unsuitable for downstream analysis.

### Final Canu result

After revising the run and redoing the assembly, the final Canu assembly improved dramatically.

Results:

- **10 contigs**
- **total length:** 3,115,034 bp
- **N50:** ~2 Mb
- **largest contig:** 2,762,475 bp
- **BUSCO completeness:** 98.3%

This final result was much more contiguous and much more complete than the initial Canu attempt.

### Do different assemblers give the same result?

No.  
Even when they target the same genome, different assemblers often produce different results because they differ in:

- assembly algorithm
- assumptions about sequencing errors
- handling of repeats
- internal correction strategies
- sensitivity to coverage and read length

In this project, the comparison is also influenced by the fact that the assemblies were not purely built from the exact same input data types.  
Therefore, the observed differences reflect both:

- **assembler-specific behavior**
- **differences between short-read-supported and long-read-supported assembly input**

### Which assembly is more suitable for downstream analyses?

The **final Canu assembly** was more suitable for downstream analyses that benefit strongly from contiguity, such as:

- structural interpretation
- plasmid/chromosome organization
- genome-wide annotation on longer continuous contigs

This is because it had:

- fewer contigs
- a much larger largest contig
- a much higher N50
- the same BUSCO completeness as the SPAdes assembly

### Which assembly is more accurate?

This depends on what is meant by “accurate”.

- If **structural contiguity** is the priority, the final Canu assembly appears better.
- If **single-base accuracy** is the priority, short-read-supported assemblies can sometimes have an advantage because Illumina reads usually have lower raw error rates.

So, in this project:

- **Canu** appears more accurate at the large-scale structural level
- **SPAdes/hybrid short-read-supported assembly** may still be relevant when discussing local nucleotide accuracy

### Compare total assembly length to expected genome size

The expected genome structure from the public reference is:

- chromosome: 2,765,010 bp
- plasmids: 223,688 + 32,423 + 9,310 + 17,254 + 55,167 + 65,558 bp

Expected total size:

- **3,168,410 bp**

Compared with this:

- **SPAdes:** 3,126,575 bp
- **Canu:** 3,115,034 bp

So both assemblies were slightly shorter than the public reference, suggesting that some sequence may still be collapsed, fragmented, filtered, or not fully recovered.

### Conclusion

The final Canu assembly was the best assembly for downstream genome-level interpretation in this project because it combined:

- high completeness
- low fragmentation
- large contigs
- a chromosome-sized largest contig

However, the comparison should be interpreted carefully because the assemblies do not reflect only algorithmic differences; they also reflect different sequencing inputs.

---

# 3. Assembly evaluation

## 3.1 QUAST

### Purpose

QUAST was used to evaluate assembly quality by comparing general assembly statistics and, where relevant, by comparing the assemblies with the public reference genome.

Key QUAST-style metrics include:

- number of contigs
- total assembly length
- largest contig
- N50
- length distribution of contigs above different thresholds

### Reference assembly used for comparison

The public *E. faecium* E745 reference consists of one chromosome and six plasmids:

| Replicon | Size (bp) | Accession |
|---|---:|---|
| Chromosome | 2,765,010 | CP014529 |
| pE745-1 | 223,688 | CP014530 |
| pE745-2 | 32,423 | CP014531 |
| pE745-3 | 9,310 | CP014532 |
| pE745-4 | 17,254 | CP014533 |
| pE745-5 | 55,167 | CP014534 |
| pE745-6 | 65,558 | CP014535 |

Expected total reference size:

- **3,168,410 bp**

### How do the assemblies compare with the reference?

#### SPAdes

- total length: **3,126,575 bp**
- more fragmented
- largest contig: **714,133 bp** in the filtered comparison

#### Canu

- total length: **3,115,034 bp**
- much fewer contigs
- largest contig: **2,762,475 bp**

### What could explain the differences from the reference assembly?

Several factors may explain why the student assemblies differ from the public reference:

1. **repeat resolution**
   repetitive genomic or plasmid regions may remain unresolved or collapsed

2. **plasmid complexity**
   plasmids can be fragmented, missed, or merged incorrectly in draft assemblies

3. **coverage limitations**
   long-read assembly quality is highly sensitive to usable read coverage

4. **different sequencing technologies**
   long reads help contiguity, while short reads help local accuracy; each technology introduces different strengths and limitations

5. **lack of manual finishing**
   a published reference genome is usually more polished and carefully curated than a coursework draft assembly

6. **filtering thresholds**
   QUAST statistics can change depending on whether very short contigs are included or excluded

### Is the student assembly better or worse than the public assembly?

The public reference assembly is still better as a **finished reference genome**, because it resolves the genome into the expected chromosome-plus-plasmid structure.

However, the final Canu assembly is still a strong draft assembly for coursework purposes because it is:

- highly complete by BUSCO
- much more contiguous than the SPAdes draft
- close to chromosome-scale for its largest contig

So the best conclusion is:

- **the public assembly is better as a finished reference**
- **the final Canu assembly is the stronger draft assembly among the student-generated assemblies**

### Conclusion

QUAST showed that both assemblies recovered most of the genome, but the final Canu assembly had much stronger contiguity, while the public reference remained the most complete and best-resolved genome representation overall.

---

## 3.2 BUSCO

### Purpose

BUSCO was used as an additional assembly evaluation method to estimate how complete the assemblies were in terms of expected conserved single-copy bacterial genes.

### Which BUSCO dataset was used, and why?

The BUSCO lineage used for this bacterial genome was:

- **`bacteria_odb12`**

This is appropriate because *Enterococcus faecium* is a bacterium, so a bacterial conserved ortholog set provides a relevant completeness benchmark.

### Final BUSCO results

#### Canu assembly

- Complete BUSCOs: **98.3%**
- Single-copy: **96.6%**
- Duplicated: **1.7%**
- Fragmented: **1.7%**
- Missing: **0.0%**
- Number of contigs: **10**
- Total length: **3,115,034 bp**

#### SPAdes assembly

- Complete BUSCOs: **98.3%**
- Single-copy: **96.6%**
- Duplicated: **1.7%**
- Fragmented: **1.7%**
- Missing: **0.0%**
- Number of contigs: **126**
- Total length: **3,126,575 bp**

### Interpretation

Both assemblies achieved essentially the same BUSCO completeness, which means that both recovered nearly all expected conserved bacterial genes.

This suggests that:

- the assemblies are both **gene-complete enough** for many downstream analyses
- the main difference between them is not core gene recovery
- the main difference is **contiguity**

Therefore, BUSCO alone does not tell the whole story.  
Two assemblies can have similar BUSCO scores but still differ strongly in:

- fragmentation
- structural correctness
- plasmid resolution
- repeat resolution

That is exactly what happened here: SPAdes and Canu looked similar by BUSCO, but Canu was much better by contiguity metrics.

### Fragmented and multi-copy BUSCO genes

`TODO: inspect the full BUSCO table and record:`

- one BUSCO gene marked as **Fragmented**
- why it may have been marked as fragmented
- one BUSCO gene marked as **Duplicated / Multi-copy**
- how many copies were detected
- the likely function of that gene

These points are required if the BUSCO section is used as one of the additional analyses for a grade 5 answer.

### Conclusion

BUSCO confirmed that both assemblies are highly complete at the conserved-gene level.  
However, when BUSCO is interpreted together with QUAST, the **final Canu assembly** is still preferred because it combines high completeness with much stronger contiguity.

---

# Final summary

The preprocessing and assembly workflow can be summarized as follows:

1. **FastQC** identified the major technical issues in the short-read data.
2. **Trimmomatic** removed low-quality tails and adapters, improving the data for downstream analyses.
3. **SPAdes** produced a highly complete but fragmented draft assembly.
4. **Canu** initially failed because of low effective coverage, but after rerunning it produced a much more contiguous final assembly.
5. **QUAST** and **BUSCO** together showed that the final Canu assembly was the best student-generated draft assembly, although it still did not surpass the published reference genome as a finished assembly.

---

# Items to complete later

To make this Wiki section fully ready for submission, the following details should still be added:

- exact number or percentage of reads discarded after trimming
- exact Trimmomatic summary values
- any post-trimming MultiQC summary plots if you want visual support
- the specific BUSCO IDs for fragmented and duplicated genes
- optional QUAST screenshots or tables for direct comparison
