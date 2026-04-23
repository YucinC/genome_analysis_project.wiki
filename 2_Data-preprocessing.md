## 2.1 FastQC

### Purpose

FastQC was used as the first quality control step for the **short-read datasets** in this project. The main goal was to detect technical problems before downstream analyses such as trimming, assembly, and read mapping.

The FastQC reports were used to inspect:

- per base sequence quality
- per sequence quality scores
- adapter content
- overrepresented sequences
- per base sequence content
- sequence duplication levels
- sequence length distribution

### Input data

FastQC was applied to the short-read datasets, including:

- Illumina genomic reads
- RNA-seq raw reads from BHI & serum
- RNA-seq trimmed reads BHI & serum
- Tn-seq reads from BHI & serum & high nutrition serum

**To be mentioned:**
1. FastQC was **not considered appropriate for Nanopore reads** in this project, because the Nanopore data were provided as `.fasta.gz` files and therefore did not contain per-base quality scores.  
2. PacBio long reads were also not the main focus of FastQC-based quality interpretation here, because the main quality assessment for long-read assembly was instead reflected during assembly and assembly evaluation.

### Quality of the data

#### Illumina genomic reads

The Illumina genomic reads showed overall acceptable quality.  
The main issue was that **read 2 showed a decline in quality toward the 3′ end**, suggesting that trimming of low-quality trailing bases was necessary.  
Adapter contamination appeared to be limited, so the main problem was not adapters but declining terminal quality.

**And the results are shown as below:**
![alt text](../genome_analysis_project_wiki/images/image-1.png)
Two sequence have < 1% reads made up of overrepresented sequence.
For more detailed results, can check `7_results_git\preprocessing\multiqc_report_illumina.html`



#### Raw RNA-seq reads

For both the BHI and serum RNA-seq raw reads, the FastQC reports suggested that the raw data required trimming. Results are summarized and shown as below:

1. Results for rna_bh
![alt text](../genome_analysis_project_wiki/images/image-3.png)
![alt text](../genome_analysis_project_wiki/images/image-4.png)
1. Results for rna_serum
![alt text](../genome_analysis_project_wiki/images/image-5.png)

Raw RNA data show **high adapter content**, around **45%**, declining sequence quality toward the read ends and some with high overrepresented sequences. 
``For the overrepresented sequence, whether they are repilcation of genes or the adaptors sequence are unknown. And may need further check the sequence with known adaptor sequences.``

**To be mentioned:**
For RNA-seq, a warning or fail in **Per Base Sequence Content** is not automatically a sign of bad data.  
RNA-seq libraries are not expected to behave like random genomic shotgun libraries, because transcript abundance, transcript structure, and library preparation biases can produce non-uniform base composition across read positions.  
For that reason, the most informative FastQC modules for trimming decisions were: `Per Base Sequence Quality, Adapter Content and Overrepresented Sequences`

#### Trimmed RNA-seq reads
The trimmed RNA-seq read quality improved clearly.
1. Results for rna_bh_trimmed
![alt text](../genome_analysis_project_wiki/images/image-9.png)
![alt text](../genome_analysis_project_wiki/images/image-10.png)
2. Resultes for rna_serum_trimmed
![alt text](../genome_analysis_project_wiki/images/image-11.png)
![alt text](../genome_analysis_project_wiki/images/image-12.png)

Observed changes:
- adapter content dropped to **below 5%**
- terminal read quality improved
- the trimmed data were more suitable for mapping and expression analysis

**Problems in trimming rna_serum_raw data:**
When deal with `trim_single_ERR1797971_pass_2.fastq.gz
 ` and  `trim_single_ERR1797970_pass_1.fastq.gz`, error file shows `Ran out of data in the middle of a fastq entry`.

Use `gzip -t *.fastq.gz` to check if the files are broken. And use
```bash
# code
for f in *.fastq.gz
do
    echo "Checking $f"
    zcat "$f" | awk 'END {print "lines=" NR, "mod4=" NR%4}'
done

# results
Checking ERR1797969_1.fastq.gz
lines=103749472 mod4=0
Checking ERR1797969_2.fastq.gz
lines=103749472 mod4=0
Checking ERR1797970_1.fastq.gz
lines=106537520 mod4=0
Checking ERR1797970_2.fastq.gz
lines=106537520 mod4=0
Checking ERR1797971_1.fastq.gz
lines=110438460 mod4=0
Checking ERR1797971_2.fastq.gz
lines=110438460 mod4=0
```
The results seem to be normal, so **run trimmomatic bash in RNA seq data of ER1797971 again** to see if the data can be normally trimmed.



#### Tn-seq reads
1. Results for tn_seq_bh
![alt text](../genome_analysis_project_wiki/images/image-6.png)
2. Results for tn_seq_hserum
![alt text](../genome_analysis_project_wiki/images/image-7.png)
3. Results for tn_seq_serum
![alt text](../genome_analysis_project_wiki/images/image-8.png)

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


---

## 2.2 Trimmomatic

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

### Parameters setting
```bash

TRIM_PARAMS="ILLUMINACLIP:${ADAPTERS}:2:30:10 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:36"
```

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

**Trimmomatic summary for DNA and RNA datasets**

| Data class | Dataset / sample | Input read pairs | Both surviving | Forward only surviving | Reverse only surviving | Dropped |
|---|---|---:|---:|---:|---:|---:|
| DNA | Illumina genomic DNA | 1,666,667 | 1,666,564 (99.99%) | 103 (0.01%) | 0 (0.00%) | 0 (0.00%) |
| RNA | RNA-seq BHI, ERR1797972 | 27,078,884 | 13,467,546 (49.73%) | 11,817,441 (43.64%) | 148,033 (0.55%) | 1,645,864 (6.08%) |
| RNA | RNA-seq BHI, ERR1797973 | 23,953,340 | 13,413,988 (56.00%) | 9,231,519 (38.54%) | 145,982 (0.61%) | 1,161,851 (4.85%) |
| RNA | RNA-seq BHI, ERR1797974 | 23,240,177 | 12,141,681 (52.24%) | 9,645,254 (41.50%) | 127,682 (0.55%) | 1,325,560 (5.70%) |
| RNA | RNA-seq BHI, combined summary | 74,272,401 | 39,023,215 (52.54%) | 30,694,214 (41.33%) | 421,697 (0.57%) | 4,133,275 (5.57%) |

**Interpretation**

- **Illumina genomic DNA** was only minimally affected by trimming.  
  Almost all read pairs (99.99%) remained as proper paired-end reads, and no read pairs were completely discarded.

- **RNA-seq BHI** was much more affected by trimming. Although only 4.85%–6.08% of read pairs were completely dropped, a large proportion of reads lost one mate and survived only as singleton reads.

- Across the three **RNA-seq BHI** samples combined, only **52.54%** of input read pairs remained as proper paired-end reads, while **41.33%** survived only as forward reads.

- This pattern is consistent with the **FastQC** results, which showed high adapter content and declining quality toward the 3′ ends in the raw RNA-seq data.

- The difference between the DNA and RNA datasets is technically reasonable: the genomic DNA library was cleaner and more stable, whereas the RNA-seq libraries showed stronger adapter contamination and more pronounced end-quality decay.



### How can trimming affect downstream analyses?

1. For downstream analyses, the **DNA dataset** retained almost all paired-end information after trimming, which is favorable for assembly and mapping. For example, in the Illumina genomic DNA sample, **99.99%** of read pairs remained as proper pairs and **0.00%** were completely dropped.

2. In contrast, the **RNA-seq BHI datasets** were much more strongly affected. Although only **4.85%–6.08%** of read pairs were completely dropped, many reads lost one mate and survived only as singleton reads. Across the three RNA-seq BHI samples combined, only **52.54%** of input read pairs remained as proper pairs, while **41.33%** survived only as forward reads.

3. Trimming improved data quality by removing adapters and low-quality terminal bases, which reduced technical artifacts and made the reads more suitable for downstream mapping and assembly.

4. This improvement is consistent with the post-trimming FastQC results: in the RNA-seq data, **adapter content decreased from ~45% to <5%**, and the strong **3′-end quality decline** was clearly reduced.

5. However, trimming also reduced the amount of retained paired-end data, especially in RNA-seq. Therefore, trimming was beneficial overall, but it came with the trade-off of reduced effective read depth and loss of some pairing information.

6. In this project, trimming was justified because the FastQC results showed clear quality problems that were likely to interfere with downstream analyses if left uncorrected.

---

## 2.3 Re-FastQC

### Illumina
The paired sequences are of relatively good quality, and the sequence_2 didn't show better per base sequence quality afer trimming.
before trimming
![alt text](../genome_analysis_project_wiki/images/image-15.png)
after trimming
![alt text](../genome_analysis_project_wiki/images/image-14.png)
And trimming of Illumina data leaves a forward only surviving sequence of 103bp.
![alt text](../genome_analysis_project_wiki/images/image-13.png)
![alt text](../genome_analysis_project_wiki/images/image-23.png)
Considering the original data is of overall good quality, so we **use the orginal Illumina data for afterwards genome assembly**.

---

### RNA raw reads

Notably decrease the adaptor content and overrepresented sequence

rna_bh
![alt text](../genome_analysis_project_wiki/images/image-24.png)
![alt text](../genome_analysis_project_wiki/images/image-25.png)

rna_serum

The trimmed files seem to be broken and the quality check for rna_serum data always break in the middle or find the files are not complete.

```bash
# error message exapmle
Failed to process file trim_paired_ERR1797969_pass_2.fastq.gz
uk.ac.babraham.FastQC.Sequence.SequenceFormatException: Ran out of data in the middle of a fastq entry.  Your file is probably truncated
```
So we go back to the trimmed files and try to check if they are complete.

```bash
$ for f in *.fastq.gz; do
    echo "===== $f ====="
    gzip -t "$f" && echo "gzip: OK" || echo "gzip: BROKEN"
done
```

And the results show:
```bash
===== trim_paired_ERR1797969_pass_1.fastq.gz =====

gzip: trim_paired_ERR1797969_pass_1.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_paired_ERR1797969_pass_2.fastq.gz =====

gzip: trim_paired_ERR1797969_pass_2.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_paired_ERR1797970_pass_1.fastq.gz =====

gzip: trim_paired_ERR1797970_pass_1.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_paired_ERR1797970_pass_2.fastq.gz =====

gzip: trim_paired_ERR1797970_pass_2.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_paired_ERR1797971_1.fastq.gz =====
gzip: OK
===== trim_paired_ERR1797971_2.fastq.gz =====
gzip: OK
===== trim_single_ERR1797969_pass_1.fastq.gz =====

gzip: trim_single_ERR1797969_pass_1.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_single_ERR1797969_pass_2.fastq.gz =====

gzip: trim_single_ERR1797969_pass_2.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_single_ERR1797970_pass_1.fastq.gz =====

gzip: trim_single_ERR1797970_pass_1.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_single_ERR1797970_pass_2.fastq.gz =====

gzip: trim_single_ERR1797970_pass_2.fastq.gz: unexpected end of file
gzip: BROKEN
===== trim_single_ERR1797971_1.fastq.gz =====
gzip: OK
===== trim_single_ERR1797971_2.fastq.gz =====
gzip: OK
```
To check if the orginal gzip is complete or not
```bash
for f in *ERR1797969* *ERR1797970* *ERR1797971*; do
    echo "===== $f ====="
    gzip -t "$f" && echo "gzip: OK" || echo "gzip: BROKEN"
done

for f in *ERR1797969* *ERR1797970* *ERR1797971*; do
    echo "===== $f ====="
    zcat "$f" > /dev/null && echo "zcat: OK" || echo "zcat: BROKEN"
done
```

The raw rna_serum seq data is complete, so we need to rerun the trimmomatic process for `ERR1797969` and `ERR1797970`.

Final QC result for trimmed rna_serum raw data:
![alt text](../genome_analysis_project_wiki/images/image26.png)
![alt text](../genome_analysis_project_wiki/images/image27.png)

The FastQC summary shows that all RNA-seq samples failed the **Overrepresented sequences** module. This indicates that some sequences occur at unusually high frequency in the libraries. In RNA-seq data, this is often associated with residual rRNA contamination, polyA/polyT enrichment, highly abundant transcripts, or other library-specific technical biases. Because the **Adapter content** module passed, these overrepresented sequences are less likely to be caused by leftover adapter contamination and are more likely to reflect biological composition or library preparation bias. To confirm this, the detailed FastQC HTML reports should be checked to identify the specific overrepresented sequences and their possible source annotations.

Some samples also showed warnings or failures in **Per base sequence content** and **Per sequence GC content**. This is common in RNA-seq data and does not necessarily indicate poor data quality. Unlike whole-genome resequencing, RNA-seq libraries are strongly influenced by transcript composition, gene expression differences, library construction bias, primer bias, and possible 5′/3′ coverage bias. As a result, sequence content and GC distribution often deviate from the ideal random model expected by FastQC. These deviations were more pronounced in singleton reads, which is expected because singleton reads are usually fewer in number and more variable in length after trimming. Overall, these warnings should be noted, but they are not by themselves sufficient to reject the dataset.