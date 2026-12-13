# Inputs

Provide samples either in a CSV samplesheet (recommended) or in directories using fixed filename
conventions. Reference files (`MN908947.3.fasta`, `MN908947.3.gff`, WHO classification table, and
five primer schemes) ship with the pipeline in `data/`.

## Samplesheet

The samplesheet schema (`assets/schema_input.json`) supports 11 columns:
`sample,platform,protocol,primer_scheme,medaka_model,fastq_1,fastq_2,fasta,vcf,min_len,max_len`.
Only `sample` and `platform` are required in every row; unused columns may be left blank.

```text
sample,platform,protocol,primer_scheme,medaka_model,fastq_1,fastq_2,fasta,vcf,min_len,max_len
COV001,illumina,amplicon,artic_v3,,/data/COV001_1.fastq.gz,/data/COV001_2.fastq.gz,,,,
COV002,ont,amplicon,artic_v4_1,r1041_e82_400bps_sup_variant_v5.0.0,/data/COV002.fastq.gz,,,,300,700
COV003,fasta,assembled,none,,,,/data/COV003.fasta,,,
COV004,vcf,vcf,none,,,,,/data/COV004.vcf.gz,,
```

```bash
nextflow run oucru-id/SARS-CoV-2-to-fhir-full -r v2.0.0 -profile docker \
  --input samplesheet.csv --outdir results
```

| `platform` | Required files / settings |
| --- | --- |
| `illumina` | paired-end reads in `fastq_1` and `fastq_2` (`.fastq.gz` or `.fq.gz`) |
| `ont` or `nanopore` | single-end reads in `fastq_1` (`.fastq.gz` or `.fq.gz`), and `medaka_model` (per-sample or `--medaka_model`) |
| `fasta` | consensus genome in `fasta` (`.fasta`, `.fa`, `.fna`, `.fas`, optionally `.gz`) |
| `vcf` | variants in `vcf` (`.vcf` or `.vcf.gz`) |

**Sample ids** must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,39}$` (1–40 characters) and must remain
unique after conversion to a FHIR id (non-alphanumeric characters other than `-` become `-`, so
`COV_1` and `COV.1` both normalize to `COV-1` and are rejected).

```{warning}
Use laboratory accessions as sample ids. Sample ids appear in the PHI-free genomic FHIR output.
The pipeline emits a warning if a sample id is 16 digits long (looks like an Indonesian national ID
number / NIK).
```

## Legacy folder inputs

```bash
nextflow run . -profile docker \
  --reads_dir /data/NGS --fasta_dir /data/FASTA --vcf_dir /data/VCF --outdir results
```

Files discovered in directories must use these names:

- Illumina: `<id>_1_illumina.fastq.gz` and `<id>_2_illumina.fastq.gz`
- ONT: `<id>_ont.fastq.gz`
- FASTA: `<id>.fasta`, `<id>.fa`, `<id>.fna`, or `<id>.fas`
- VCF: `<id>.vcf` or `<id>.vcf.gz`

Global defaults `--protocol`, `--primer_scheme`, `--primer_bed`, `--medaka_model`,
`--nanopore_min_l`, and `--nanopore_max_l` apply to directory inputs.

## Primer schemes and read length windows

Five SARS-CoV-2 primer schemes ship under `data/primer_schemes/`, each with `primer.bed` and
`primers.fasta`:

| `primer_scheme` | Description | Default ONT `min_len`–`max_len` (bp) |
| --- | --- | --- |
| `artic_v3` | ARTIC Network v3 (~400 bp amplicons) | `300`–`700` |
| `artic_v4_1` | ARTIC Network v4.1 (~400 bp amplicons) | `300`–`700` |
| `artic_v5_3_2` | ARTIC Network v5.3.2 (~400 bp amplicons) | `300`–`700` |
| `neb_vss2` | NEBNext ARTIC SARS-CoV-2 VarSkip Short v2 | `300`–`700` |
| `neb_vsl1` | NEBNext ARTIC SARS-CoV-2 VarSkip Long v1 (~1.5 kb) | `1400`–`2300` |
| `none` | Untrimmed / custom (no primer BED) | `--nanopore_min_l` (`200`)–`--nanopore_max_l` (`3000`) |

- Setting `protocol` to `metagenomic` automatically forces `primer_scheme` to `none` and skips
  primer clipping (`iVar trim` / `samtools ampliconclip`).
- Leaving `primer_scheme` blank uses `--primer_scheme` (default `none`). Setting `--primer_bed`
  overrides the primer BED file for all `amplicon` samples.
- Setting `min_len` or `max_len` in the samplesheet overrides the scheme window per ONT sample.

### Detecting an unknown primer scheme

If archived FASTQ files lack documented primer kit records, `tools/primers/detect_primer_scheme.py`
subsamples reads, aligns them to `data/MN908947.3.fasta`, and scores read start/end coordinates
against all bundled schemes in `data/primer_schemes/`:

```bash
python3 tools/primers/detect_primer_scheme.py \
  --reads /data/SAMPLE_1.fastq.gz --reads2 /data/SAMPLE_2.fastq.gz
```

## Nanopore reads

ONT samples require a Medaka model either in the samplesheet `medaka_model` column or via
`--medaka_model`. Basecaller/pore-specific models vary across datasets; see
[Medaka models in containers](limitations.md#medaka-models-in-containers) for container compatibility.

## FASTA and VCF inputs

- **FASTA (`platform=fasta`)**: `PREPARE_CONSENSUS` normalizes the FASTA header to the sample id
  and computes length, completeness, `N%`, and `GC%` without running read alignment or `Medaka`.
  `Nextclade` determines lineage, clade, WHO tier, and amino acid changes directly. Variant
  Observations in the FHIR bundle are emitted from Nextclade amino acid mutations (`48018-6`,
  `48005-3`, `48013-7`, `48019-4`).

```{warning}
**VCF input (`platform=vcf`) cannot establish lineage or consensus completeness.** Because a VCF
contains only called variants without alignment depth or an assembled sequence, coverage status is
recorded as `submitted_vcf` (`assessed: false`), consensus completeness cannot be computed, and the
lineage Classification Observation is always reported as **Indeterminate** (`qc_status: FAIL`).
Variant annotation (`snpEff`) and variant Observations in the FHIR bundle remain fully populated.
```

## Clinical metadata (optional)

Patient, organization, and practitioner tables turn the PHI-free genomic reports into linked FHIR
`transaction` bundles. They contain personal data and are documented in
[Clinical metadata](clinical_metadata.md).
