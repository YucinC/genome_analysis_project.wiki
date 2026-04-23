## 4.1 QUAST

### Purpose

QUAST was used to compare the assemblies using standard assembly statistics, including:

- number of contigs
- total assembly length
- largest contig
- N50
- length distribution under different contig thresholds

### Reference genome

The public *E. faecium* E745 reference genome consists of one chromosome and six plasmids:

| Replicon | Size (bp) | Accession |
|---|---:|---|
| Chromosome | 2,765,010 | CP014529 |
| pE745-1 | 223,688 | CP014530 |
| pE745-2 | 32,423 | CP014531 |
| pE745-3 | 9,310 | CP014532 |
| pE745-4 | 17,254 | CP014533 |
| pE745-5 | 55,167 | CP014534 |
| pE745-6 | 65,558 | CP014535 |

Expected total genome size: **3,168,410 bp**

### QUAST comparison

| Assembly | Total length (bp) | Largest contig (bp) | Contigs (filtered) | Interpretation |
|---|---:|---:|---:|---|
| SPAdes | 3,126,575 | 714,133 | 36 | More fragmented |
| Canu | 3,115,034 | 2,762,475 | 10 | Much more contiguous |

### Interpretation

Both assemblies recovered most of the expected genome size, but both were slightly shorter than the public reference. This may reflect unresolved repeats, incomplete plasmid reconstruction, collapsed regions, or differences in assembly input and sequencing technology.

The main QUAST result is that the **Canu assembly was much more contiguous**, while the **SPAdes assembly remained more fragmented**.

### Conclusion

Based on QUAST, the final Canu assembly was the stronger draft assembly in terms of contiguity, although the public reference genome remained the best-resolved finished assembly.

---

## 4.2 BUSCO

### Purpose

BUSCO was used to evaluate assembly completeness based on expected conserved single-copy bacterial genes.

### BUSCO dataset

The lineage dataset used was: **`bacteria_odb12`**
This was appropriate because *E. faecium* is a bacterial genome.

### BUSCO comparison
canu

![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-21.png)

spades

![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-22.png)

| Assembly | Complete | Single-copy | Duplicated | Fragmented | Missing | Contigs | Total length (bp) |
|---|---:|---:|---:|---:|---:|---:|---:|
| SPAdes | 98.3% | 96.6% | 1.7% | 1.7% | 0.0% | 126 | 3,126,575 |
| Canu | 98.3% | 96.6% | 1.7% | 1.7% | 0.0% | 10 | 3,115,034 |

### Interpretation

BUSCO showed that both assemblies recovered nearly all expected conserved bacterial genes. Therefore, both assemblies were highly complete at the gene-content level.

However, BUSCO did not distinguish the two assemblies in terms of structural quality. Although the BUSCO scores were essentially identical, the QUAST results showed a clear difference in contiguity. This means that the main difference between SPAdes and Canu was not gene recovery, but fragmentation and large-scale assembly structure.

### Fragmented and duplicated BUSCO genes
canu
![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-18.png)
spades
![alt text](https://raw.githubusercontent.com/YucinC/genome_analysis_project/main/0_project_plan_and_other_files/image-19.png)


### Conclusion

BUSCO confirmed that both assemblies were highly complete, but when combined with QUAST, the final Canu assembly was still the preferred assembly because it had the same completeness with much stronger contiguity.

---

## Overall conclusion

Both SPAdes and Canu produced assemblies that recovered most of the *E. faecium* E745 genome. SPAdes generated a useful draft assembly with high completeness, but it remained fragmented. After rerunning with adjusted parameters, Canu produced a much more contiguous assembly while maintaining the same BUSCO completeness.

Therefore, the **final Canu assembly** was considered the more suitable assembly for downstream genome-level analyses in this project.
