# Pipeline components

The Nextflow code is organized into single-tool modules under `modules/local/` and subworkflows
under `subworkflows/local/`. See [Pipeline architecture](architecture.md) for the overall graph.

## Main workflow

**File:** `workflows/covfhir.nf`

Parses the CSV samplesheet via `nf-schema` (`assets/schema_input.json`) or scans legacy input
directories, validates sample id rules and FHIR id uniqueness, resolves primer schemes and ONT
length windows, and routes each sample into its platform branch.

## Reference preparation

**File:** `subworkflows/local/prepare_reference.nf`

Runs **once per pipeline execution**:
1. `SAMTOOLS_FAIDX`: indexes `--reference` (`data/MN908947.3.fasta`).
2. `BOWTIE2_BUILD`: builds Bowtie2 index when Illumina samples are present.
3. `SNPEFF_BUILD`: builds a `snpEff` database from `--reference` and `--gff` (`MN908947.3`)
   when VCF-generating inputs exist and neither `--snpeff_db` nor `--skip_snpeff` is set.

## Read QC and host removal

**File:** `subworkflows/local/read_qc.nf`

- **Illumina**: `FASTQC` on raw pairs, `FASTP` adapter/quality trimming (`--min_base_quality`,
  `--illumina_min_len`).
- **ONT**: `NANOPLOT` QC metrics, `CHOPPER` quality (`--nanopore_min_q`) and read-length filtering
  using per-scheme windows (`300–700 bp` for ARTIC/VarSkip Short, `1400–2300 bp` for VarSkip Long,
  or `--nanopore_min_l`–`--nanopore_max_l`, overridable per row via `min_len`/`max_len`).
- **Host depletion**: unless `--skip_host_removal true`, `HOSTILE_CLEAN` removes human reads
  against `--hostile_index_name` (`human-t2t-hla`, using `--aligner bowtie2` for Illumina and
  `--aligner minimap2` for ONT).

## Illumina branch

**File:** `subworkflows/local/consensus_illumina.nf`

1. **Alignment**: `BOWTIE2_ALIGN` + `SAMTOOLS_SORT` (`flagstat` and `stats` collected for MultiQC).
2. **Primer trimming**: for `amplicon` samples with a `primer_bed`, `IVAR_TRIM` (`-q`, `-m`, and
   optional `-e` from `--ivar_include_no_primer`) trims primer sequences and re-sorts/indexes the BAM.
3. **Duplicate marking (optional)**: `MARK_DUPLICATES` (Picard) runs only when
   `--skip_markduplicates false` (kept skipped by default for amplicon libraries).
4. **Coverage and masking**: `MOSDEPTH` computes per-base depth; `SUMMARIZE_COVERAGE`
   (`bin/summarize_coverage.py`) calculates mean depth, weighted median depth, breadth at `>= 1x`,
   `>= --consensus_min_depth` (10x), and `>= 30x`, and emits `<id>.mask.bed` covering every base
   below `--consensus_min_depth` including unsequenced 0x gaps.
5. **Variant calling**:
   - `bcftools` (default, `--variant_caller bcftools`): `bcftools mpileup` (with `-d`, `-Q`, `-q 20`)
     -> `bcftools call --ploidy 1` -> `bcftools norm`, producing both a minor/reported variant VCF
     (`--variant_min_af` 0.25) and a haploid consensus VCF (`--consensus_min_af` 0.50).
   - `ivar` (`--variant_caller ivar`): `samtools mpileup | ivar variants`, converted by
     `bin/ivar_variants_to_vcf.py` into both variant and consensus VCFs.
6. **Consensus reconstruction**: `BUILD_CONSENSUS` runs `bcftools consensus -f <ref> -m <mask.bed>`
   so uncovered or low-depth regions appear as `N`.

## Nanopore branch

**File:** `subworkflows/local/consensus_nanopore.nf`

1. **Alignment**: `MINIMAP2_ALIGN` (`-x map-ont`) sorted and indexed with `samtools`.
2. **Primer clipping**: for `amplicon` samples with a `primer_bed`, `AMPLICONCLIP` runs
   `samtools ampliconclip --both-ends --strand --filter-len 50 --hard-clip`.
3. **Coverage and masking**: `MOSDEPTH` + `SUMMARIZE_COVERAGE` (same per-base stats and `<id>.mask.bed`).
4. **Variant calling**: `MEDAKA_VARIANT` runs `medaka inference` with the sample's `medaka_model`
   or `--medaka_model`, `medaka vcf`, `medaka tools annotate --dpsp`, `bcftools norm`, and depth/quality
   filtering (`INFO/DP >= --consensus_min_depth` and `QUAL` or `FORMAT/GQ >= --variant_min_quality`).
5. **Consensus reconstruction**: `BUILD_CONSENSUS` applies the Medaka VCF and `mask.bed` to the
   reference genome.

## FASTA and VCF inputs

- **FASTA (`PREPARE_CONSENSUS`)**: normalizes sequence header to `sample_id` and records sequence
  completeness, `N%`, and `GC%` (`status: submitted_consensus`, `assessed: false`).
- **VCF (`subworkflows/local/vcf_input.nf`)**: `VCF_NORMALIZE` normalizes chromosome names against
  `MN908947.3`, splits multiallelic records, keeps SNPs/indels, and filters by `DP` when present;
  `VCF_COVERAGE_META` writes `status: submitted_vcf` (`assessed: false`).

## Variant annotation

**File:** `modules/local/snpeff_annotate.nf`

Unless `--skip_snpeff true`, `SNPEFF_ANNOTATE` annotates normalized VCFs with gene, HGVS nucleotide
(`HGVS.c`), amino acid (`HGVS.p`), Sequence Ontology effect, and predicted functional impact
(`HIGH`, `MODERATE`, `LOW`, `MODIFIER`), plus CSV stats for MultiQC.

## Lineage classification and QC gating

**File:** `subworkflows/local/lineage.nf`

1. **Dataset staging**: `NEXTCLADE_DATASET_GET` fetches `nextstrain/sars-cov-2` once per run
   (skipped when `--nextclade_dir` is given).
2. **Nextclade execution**: `NEXTCLADE_RUN` aligns each consensus FASTA and writes
   `<id>.nextclade.csv` and `<id>.nextclade.json`.
3. **QC gate and WHO mapping (`bin/parse_nextclade.py`)**:
   - Computes sequence length and non-`N` completeness.
   - Fails QC (`qc_status: FAIL`) if no consensus exists (e.g. VCF input), completeness `<
     --min_completeness` (default `0.80`), Nextclade `qc.overallStatus == bad`, or Nextclade
     reports errors, setting `lineage` and `clade` to `Indeterminate` and recording `qc_reasons`.
   - Applies optional external Pangolin overrides when `--pangolin_csv` is given.
   - Maps `clade_who` against `--who_variant_table` (`data/who_variant_classification.csv`).

## Opt-in de novo assembly

**File:** `subworkflows/local/assembly.nf`

Runs on Illumina reads only when `--skip_assembly false`:
1. `CUTADAPT`: trims primer sequences when `primers.fasta` exists for the scheme.
2. `MEGAHIT`: de novo metagenomic/viral contig assembly.
3. `BLAST_CONTIGS`: BLASTn against `--reference`.
4. `ABACAS`: orders contigs against `--reference` (unless `--skip_abacas true`).
5. `QUAST`: evaluates MEGAHIT contigs and consensus genomes against `--reference` and `--gff`
   (unless `--skip_quast true`).

## FHIR genomic, clinical and link steps

**Files:** `subworkflows/local/fhir.nf`, `bin/covfhir_genomic.py`, `bin/clinical_to_fhir.py`,
`bin/link_fhir_bundle.py`, `modules/local/fhir_validate.nf`, `bin/upload_fhir.py`

1. `FHIR_GENOMIC`: builds `fhir/genomic/<id>.genomic.fhir.json` with no patient data.
2. `SAMPLE_REPORT`: writes `reports/<id>.summary_report.txt`.
3. `FHIR_CLINICAL` + `FHIR_LINK` (when `--patient_metadata` is provided): creates clinical resources
   and links them into `fhir/bundle/<id>.bundle.fhir.json`.
4. `FHIR_VALIDATE` + `FHIR_VALIDATION_SUMMARY`: checks bundles in batches of
   `--fhir_validation_batch_size` (`50`) using HL7 `validator_cli.jar` against `--fhir_ig` and
   project CodeSystems in `assets/fhir/`, offline (`--fhir_tx_server n/a`) by default.
5. `FHIR_UPLOAD` (when `--fhir_server_url` is set): uploads validated linked `transaction` bundles
   with OAuth2 `client_credentials` tokens and Nextflow secrets.

## Run reports

- **MultiQC** aggregates FastQC, fastp, NanoPlot, Bowtie2, samtools stats/flagstat, mosdepth, Picard
  (when enabled), Hostile, and snpEff outputs into `qc/multiqc/multiqc_report.html`.
- **Nextflow reports** (execution report, timeline, trace, DAG) and `software_versions.yml` are
  saved under `pipeline_info/`.
