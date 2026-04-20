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
