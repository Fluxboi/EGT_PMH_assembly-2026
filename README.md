# EGT_PMH_assembly-2026
Assembled transcript clusters of Euglena gracilis SAG 1224-5/25 and their functional annotation.

# *Euglena gracilis* SAG 1224-5/25 transcriptome assembly and annotation

Assembled transcript clusters of *Euglena gracilis* SAG 1224-5/25 and their functional annotation.

## Files

| File | Content |
|---|---|
| `data/Egracilis_SAG1224-5-25_transcript_clusters_part1.fasta.gz` | Transcript sequences, part 1 of 2 (59,558 sequences) |
| `data/Egracilis_SAG1224-5-25_transcript_clusters_part2.fasta.gz` | Transcript sequences, part 2 of 2 (59,420 sequences) |
| `data/Egracilis_SAG1224-5-25_annotation.zip` | Functional annotation of each cluster (NR, NT, Swiss-Prot, Pfam, KOG, Gene Ontology, KEGG Orthology) |

The two gzip-compressed FASTA files together hold 118,978 sequences from 118,916 clusters; joined in order, they form the complete file. Each sequence name is the cluster identifier plus a suffix: `Cluster-3571.39909_1` is cluster `Cluster-3571.39909` in the `Genes` column of the annotation file. 62 clusters have a second sequence, ending in `_2`.

## Data acquisition

- **Strain:** *E. gracilis* SAG 1224-5/25, from the Culture Collection of Algae at the University of Göttingen (SAG).
- **Culture:** modified Hutner's medium (pH 6.5), photoautotrophic (P1–P3) or mixotrophic with 1% (v/v) ethanol (M1–M3); 150 mL cultures in 250 mL flasks, shaken at 120 rpm under continuous light of 300 µmol photons m⁻² s⁻¹; harvested on day 5, in mid-exponential phase.
- **Sequencing:** total RNA with DNase treatment, poly(A)⁺ cDNA libraries, paired-end reads on DNBSEQ-T7.
- **Assembly:** de novo with Trinity v2.15.1; transcripts clustered with Corset v1.09.
- **Annotation:** DIAMOND against NR, Swiss-Prot and KOG, and BLAST against NT (E-value ≤ 1e-5); HMMER against Pfam (E-value ≤ 0.01); Gene Ontology with Blast2GO; KEGG Orthology with KAAS.


