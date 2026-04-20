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
