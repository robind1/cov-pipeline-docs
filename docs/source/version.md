# Version

## Pipeline version

**2.0.0**

## Software

| Tool | Version |
| --- | --- |
| FastQC | 0.12.1 |
| fastp | 0.23.4 |
| NanoPlot | 1.48.0 |
| chopper | 0.12.0 |
| Hostile | 2.0.2 |
| Bowtie2 | 2.5.5 |
| minimap2 | 2.26 |
| samtools | 1.19.2 |
| iVar | 1.4.4 |
| Picard | 3.1.1 |
| mosdepth | 0.3.6 |
| bcftools | 1.19 |
| Medaka | 2.1.0 |
| snpEff | 5.2 |
| Nextclade | 3.29.1 |
| Cutadapt | 4.9 |
| MEGAHIT | 1.2.9 |
| BLAST+ | 2.16.0 |
| ABACAS | 1.3.1 |
| QUAST | 5.3.0 |
| MultiQC | 1.30 |
| HL7 FHIR validator | 6.5.26 |
| Python / Java | 3.12 / 21 |

The exact versions resolved in each run are recorded in `pipeline_info/software_versions.yml`.

## Reference data

### Reference genome and annotation

- Severe acute respiratory syndrome coronavirus 2 isolate Wuhan-Hu-1: GenBank
  [MN908947.3](https://www.ncbi.nlm.nih.gov/nuccore/MN908947.3) (`data/MN908947.3.fasta`,
  `data/MN908947.3.gff`), reported in FHIR as RefSeq
  [NC_045512.2](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512.2)

### Primer schemes

Bundled in `data/primer_schemes/`:
- `artic_v3`, `artic_v4_1`, `artic_v5_3_2` (ARTIC Network)
- `neb_vss2` (NEBNext ARTIC SARS-CoV-2 VarSkip Short v2)
- `neb_vsl1` (NEBNext ARTIC SARS-CoV-2 VarSkip Long v1)

### Lineage, host depletion and FHIR IG

- Nextclade dataset: `nextstrain/sars-cov-2` (fetched per run or staged via `--nextclade_dir`)
- WHO variant classification table: `data/who_variant_classification.csv`
- Hostile index: `human-t2t-hla`
- HL7 FHIR IG: `hl7.fhir.uv.genomics-reporting#3.0.0`

## Changelog

See [CHANGELOG.md](https://github.com/oucru-id/SARS-CoV-2-to-fhir-full/blob/main/CHANGELOG.md).

## References

1. Aksamentov, I., Roemer, C., Hodcroft, E. B., & Neher, R. A. (2021). *Nextclade: clade
   assignment, mutation calling and quality control for viral genomes*.
   [Journal of Open Source Software](https://doi.org/10.21105/joss.03773).
2. Langmead, B., & Salzberg, S. L. (2012). *Fast gapped-read alignment with Bowtie 2*.
   [Nature Methods](https://doi.org/10.1038/nmeth.1923).
3. Grubaugh, N. D., et al. (2019). *An amplicon-based sequencing framework for accurately measuring
   intrahost virus diversity using PrimalSeq and iVar*.
   [Genome Biology](https://doi.org/10.1186/s13059-018-1618-7).
4. Li, H. (2018). *Minimap2: pairwise alignment for nucleotide sequences*.
   [Bioinformatics](https://doi.org/10.1093/bioinformatics/bty191).
5. Li, H., et al. (2009). *The Sequence Alignment/Map format and SAMtools*.
   [Bioinformatics](https://academic.oup.com/bioinformatics/article/25/16/2078/204688).
6. Danecek, P., et al. (2021). *Twelve years of SAMtools and BCFtools*.
   [GigaScience](https://doi.org/10.1093/gigascience/giab008).
7. Cingolani, P., et al. (2012). *A program for annotating and predicting the effects of single
   nucleotide polymorphisms, SnpEff*.
   [Fly](https://doi.org/10.4161/fly.19695).
8. Constantinides, B., Hunt, M., & Crook, D. W. (2023). *Hostile: accurate decontamination of
   microbial host sequences*.
   [Bioinformatics](https://doi.org/10.1093/bioinformatics/btad728).
9. Chen, S., et al. (2018). *fastp: an ultra-fast all-in-one FASTQ preprocessor*.
   [Bioinformatics](https://doi.org/10.1093/bioinformatics/bty560).
10. Di Tommaso, P., et al. (2017). *Nextflow enables reproducible computational workflows*.
    [Nature Biotechnology](https://www.nature.com/articles/nbt.3820).
11. HL7 International. *Genomics Reporting Implementation Guide 3.0.0*.
    [hl7.org](https://hl7.org/fhir/uv/genomics-reporting/STU3/).
