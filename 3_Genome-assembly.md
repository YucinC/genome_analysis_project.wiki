
## 3.1 Genome assembly with SPAdes

### Purpose

SPAdes was used to generate a hybrid bacterial genome assembly from paired-end Illumina reads and PacBio reads. The `--isolate` mode was selected because the target genome was a bacterial isolate.

### Assembly strategy

SPAdes uses a **de Bruijn graph** approach. In this method, reads are split into overlapping **k-mers**, which are then used to reconstruct the genome.

- **Small k-mers** improve connectivity in low-coverage regions, but can increase ambiguity in repeats.
- **Large k-mers** improve repeat resolution, but require better read quality and coverage.
- SPAdes addresses this by using **multiple k-mer sizes** internally.

### Main output files

The main SPAdes output files were:

- `contigs.fasta`
- `scaffolds.fasta`
- assembly graph files
- log files

These files are useful for checking assembly contiguity, graph complexity, and the overall progress of the assembly.

### Raw assembly result

The raw SPAdes assembly contained **126 contigs**, which can be checked directly from `contigs.fasta` by counting sequence headers. The **largest contig** was **714,133 bp**.

![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-16.png)
![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-17.png)

### Interpretation

The SPAdes assembly recovered a large proportion of the genome, but it was still relatively fragmented. This is likely related to repeat structure, plasmid complexity, and the limitations of graph-based assembly in difficult regions.

### Transition to evaluation

A more formal comparison of assembly quality was performed using **QUAST** and **BUSCO**, as raw assembler output alone is not sufficient to assess overall assembly quality.

---

## 3.2 Genome assembly with Canu

### Purpose

Canu was used for long-read assembly based on Nanopore reads.

Input used in this analysis:

- Nanopore reads: `E745_all.fasta.gz`
- estimated genome size: **2.8 Mb**

### Assembly strategy

Canu uses an **overlap-layout-consensus (OLC)** strategy, which is well suited for noisy long-read data. Unlike de Bruijn graph assemblers, Canu is designed to use long-read overlap information to build more contiguous assemblies.

Canu also performs **read correction** before the final assembly step. This correction step reduces sequencing errors by comparing overlaps among reads and improves the quality of the input used for contig construction.

### Initial assembly problem

The first Canu run report error.
```bash
-- Corrected reads saved in 'E745_canu.correctedReads.fasta.gz'. 
-- Finished stage 'cor-dumpCorrectedReads', reset canuIteration. 
-- -- ERROR: Read coverage (2.59) lower than allowed. -- ERROR: stopOnLowCoverage = 10 
-- ERROR: 
-- ERROR: This could be caused by an incorrect genomeSize or poor 
-- ERROR: quality reads that cound not be sufficiently corrected. 
-- ERROR: 
-- ERROR: You can force Canu to continue by decreasing parameter 
-- ERROR: stopOnLowCoverage (and possibly minInputCoverage too). 
-- ERROR: Be warned that the quality of corrected reads and/or 
-- ERROR: contiguity of contigs will be poor. 
-- ABORT: ABORT: canu 2.3 ABORT: Don't panic, but a mostly harmless error occurred and Canu stopped. ABORT: Try restarting. If that doesn't work, ask for help. ABORT:
```
- reported read coverage: **2.59**
- default `stopOnLowCoverage`: **10**

This suggested that the usable long-read coverage was insufficient under the default settings, so the low-coverage thresholds had to be relaxed before rerunning the assembly. So the  `stopOnLowCoverage` is changed to 2.

```bash
canu \
  -p "${PREFIX}" \
  -d "${OUTDIR}" \
  genomeSize="${GENOME_SIZE}" \  # 2.8m
  useGrid=false \
  maxThreads=2 \
  corThreads=2 \
  corConcurrency=1 \
  stopOnLowCoverage=2 \
  minInputCoverage=1 \
  samtools="$(which samtools)" \
  -pacbio "${PACBIO_MERGED}"
```

### Assembly result

After parameter adjustment and rerunning, the final Canu assembly improved substantially:
![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-2.png)
- **10 contigs**
- **total length:** 3,115,034 bp
- **largest contig:** 2,762,475 bp
- **N50:** ~2 Mb
- **BUSCO completeness:** 98.3%



### Interpretation

Compared with SPAdes, the final Canu assembly was much more contiguous and structurally more suitable for downstream analyses such as chromosome-level interpretation, plasmid organization, and genome annotation on longer contigs.

### Transition to evaluation

Because raw assembly size and contig count alone are not enough to judge assembly quality, the final comparison was based on **QUAST** and **BUSCO** results.
