## 6.1 BWA gene mapping

input:
```bash
RNA-Seq_BH  RNA-Seq_Serum  Tn-Seq_BHI  Tn-Seq_HSerum  Tn-Seq_Serum

/home/yuch3531/genome_analysis_project/1_data/transcriptomics_data/RNA-Seq_BH/trimmed
```

reference genome:
```bash
/home/yuch3531/genome_analysis_project/4_genome_assembly/spades_4947505/spades_contigs.fasta

/home/yuch3531/genome_analysis_project/1_data/reference/E745_reference.fasta

```

output:
```bash
/home/yuch3531/genome_analysis_project/6_differential_gene_analysis/rna_mapping
/home/yuch3531/genome_analysis_project/6_differential_gene_analysis/tnseq_mapping
```

### Parameter setting

use BWA `mem` mode for it support the paired end input.
```bash
bwa mem \
    -M \
    -t "${THREADS}" \
    -R "${rg}" \
    "${REFERENCE_FASTA}" \
    "${r1}" \
    "${r2}" \
    2> "${log_file}" \
    | samtools sort \
        -@ "${THREADS}" \
        -o "${bam}" \
        -
```