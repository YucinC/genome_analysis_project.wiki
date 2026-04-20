## 1. Data preprocessing

### 1.1 FastQC

#### Purpose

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

#### Input data checked

FastQC was applied to the short-read datasets, including:

- Illumina genomic reads
- RNA-seq raw reads from BHI
- RNA-seq raw reads from serum
- RNA-seq trimmed reads
- Tn-seq reads

FastQC was **not considered appropriate for Nanopore reads** in this project, because the Nanopore data were provided as `.fasta.gz` files and therefore did not contain per-base quality scores.  
PacBio long reads were also not the main focus of FastQC-based quality interpretation here, because the main quality assessment for long-read assembly was instead reflected during assembly and assembly evaluation.

#### How is the quality of the data?

##### Illumina genomic reads

The Illumina genomic reads showed overall acceptable quality.  
The main issue was that **read 2 showed a decline in quality toward the 3′ end**, suggesting that trimming of low-quality trailing bases was necessary.  
Adapter contamination appeared to be limited, so the main problem was not adapters but declining terminal quality.

##### Raw RNA-seq reads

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

##### Trimmed RNA-seq reads

After trimming, the RNA-seq read quality improved clearly.

Observed changes:

- adapter content dropped to **below 5%**
- terminal read quality improved
- the trimmed data were more suitable for mapping and expression analysis

##### Tn-seq reads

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

#### Conclusion

The FastQC step showed that:

- the genomic Illumina reads mainly needed **3′ quality trimming**
- the raw RNA-seq reads needed **adapter removal and quality trimming**
- the trimmed RNA-seq reads were substantially improved
- Tn-seq data showed relatively low adapter contamination
- Nanopore FASTA data were not suitable for standard FastQC interpretation

This step directly informed the trimming strategy used in the next stage.

---

### 1.2 Trimmomatic

#### Purpose

Trimmomatic was used to remove technical artifacts and low-quality sequence from the short-read datasets before downstream analysis.  
The main aims were:

- remove adapter contamination
- trim low-quality trailing bases
- improve the overall quality of reads used for assembly and mapping
- discard reads that became too short after trimming

#### Why trimming was needed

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

#### What quality threshold was chosen, and why?

A threshold of **Q20** was used for trailing and sliding-window trimming.  
This is a common compromise between retaining enough data and removing clearly unreliable base calls.

The logic was:

- a **lower threshold** would keep more reads but also retain more sequencing noise
- a **higher threshold** would be more conservative but could remove too much useful sequence

Using `TRAILING:20` and `SLIDINGWINDOW:4:20` therefore provided a reasonable balance between read retention and quality improvement.

### How many reads were discarded after trimming?

`TODO: insert the exact number or percentage of discarded reads from the Trimmomatic summary or MultiQC report.`

This is an important point to report, because the amount of discarded data affects how much coverage remains for downstream analyses.

#### How can trimming affect downstream analyses?

Trimming has both benefits and trade-offs.

##### Benefits

- improves read quality before mapping or assembly
- reduces technical artifacts caused by adapters
- decreases the number of unreliable terminal bases
- can improve alignment accuracy and reduce false positives in downstream analyses

##### Trade-offs

- reduces the total number of retained reads
- may reduce effective depth if trimming is very aggressive
- if over-trimmed, short fragments may be lost and assembly contiguity or quantification sensitivity may be affected

In this project, trimming was justified because the quality issues detected by FastQC were likely to interfere with later analyses if left uncorrected.

#### How is the quality after trimming?

Post-trimming FastQC indicated that the read quality improved substantially.

Main improvements:

- adapter content in the RNA-seq data dropped from ~45% to **<5%**
- the strong 3′-end quality deterioration was reduced
- the trimmed reads became more suitable for downstream mapping and assembly

This supports the conclusion that the trimming step successfully removed the main technical issues without obviously over-processing the data.

#### Conclusion

Trimmomatic was an important preprocessing step because it converted technically problematic short-read data into cleaner input for downstream analyses.  
The FastQC re-check after trimming showed that the preprocessing strategy worked as intended.

---


----

### 2. Gene assembly

#### 2.1 Spades

#### 2.2 Canu

---

### 3. Assembly evaluation

#### 3.1 QUAST


#### 3.2 BUSCO