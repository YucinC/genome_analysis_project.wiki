## 5.1 Prokka


---

## 5.2 EggNOGmapper

### Results interpretation

```bash
$ echo "Total Prokka proteins:"
grep -c "^>" /home/yuch3531/genome_analysis_project/5_genome_annotation/Prokka/E745_spades/E745_spades.faa
Total Prokka proteins:
3031
$ echo "eggNOG annotated proteins:"
grep -vc "^#" E745_spades_eggnog_hmmer.emapper.annotations
eggNOG annotated proteins:
2849
$ echo "Proteins with COG category:"
awk -F'\t' '!/^#/ && $7!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
Proteins with COG category:
2470
$ echo "Proteins with GO terms:"
awk -F'\t' '!/^#/ && $10!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
Proteins with GO terms:
440
$ echo "Proteins with EC number:"
awk -F'\t' '!/^#/ && $11!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
Proteins with EC number:
728
$ echo "Proteins with KEGG KO:"
awk -F'\t' '!/^#/ && $12!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
Proteins with KEGG KO:
1546
$ echo "Proteins with PFAM:"
awk -F'\t' '!/^#/ && $21!="-" {n++} END{print n}' E745_spades_eggnog_hmmer.emapper.annotations
Proteins with PFAM:
2455
```

Annotation rate for eggNOG is about **94%**.

#### CDG category distribution

```bash
awk -F'\t' '
!/^#/ && $7!="-" {
    split($7,a,"")
    for (i in a) c[a[i]]++
}
END {
    for (k in c) print k, c[k]
}' E745_spades_eggnog_hmmer.emapper.annotations | sort -k2,2nr
```
The COG category distribution of eggNOG-mapper annotated proteins is summarized below.

| COG category | Functional category | Count |
|---|---|---:|
| S | Function unknown | 614 |
| L | Replication, recombination and repair | 307 |
| G | Carbohydrate transport and metabolism | 266 |
| K | Transcription | 223 |
| J | Translation, ribosomal structure and biogenesis | 164 |
| E | Amino acid transport and metabolism | 140 |
| M | Cell wall/membrane/envelope biogenesis | 138 |
| P | Inorganic ion transport and metabolism | 125 |
| F | Nucleotide transport and metabolism | 96 |
| U | Intracellular trafficking, secretion, and vesicular transport | 82 |
| C | Energy production and conversion | 80 |
| T | Signal transduction mechanisms | 67 |
| O | Posttranslational modification, protein turnover, chaperones | 57 |
| I | Lipid transport and metabolism | 53 |
| H | Coenzyme transport and metabolism | 49 |
| D | Cell cycle control, cell division, chromosome partitioning | 45 |
| V | Defense mechanisms | 36 |
| Q | Secondary metabolites biosynthesis, transport and catabolism | 28 |
| N | Cell motility | 10 |

21.6% annonated genes' function remains unknown.





