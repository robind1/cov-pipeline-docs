# Known limitations

## Medaka models in containers

The pinned `medaka:2.1.0` container bundles only four V5 models:

- `r1041_e82_400bps_sup_variant_v5.0.0`
- `r1041_e82_400bps_hac_variant_v5.0.0`
- `r1041_e82_400bps_sup_v5.2.0`
- `r1041_e82_400bps_hac_v5.2.0`

With `-profile docker`, `podman`, `singularity`, or `apptainer`, passing another model name (for
example an R9.4.1 model such as `r941_prom_sup_variant_g507`) fails if the model file is not already
inside the read-only container image. Download the model file beforehand, mount its directory into
the container (e.g. `docker.runOptions = '-v /path/to/models:/models'`), and give the mounted path
in `medaka_model` / `--medaka_model`, or use `-profile conda`.

## Nextclade Pango lineage vs Pangolin

By default, COVtoFHIR assigns Pango lineages using Nextclade phylogenetic tree placement
(`Nextclade_pango`), rather than running `pangolin` / UShER. Subtle sublineage assignments can
differ slightly from `pangolin`. Run `pangolin` separately and pass `--pangolin_csv` if exact
Pangolin output is required.

## Offline and HPC execution

- **Nextclade dataset**: if `--nextclade_dir` is omitted, `NEXTCLADE_DATASET_GET` requires internet
  access once per run. Pre-stage with `tools/nextclade/fetch_dataset.sh`.
- **Hostile index**: if `--skip_host_removal false` and `--hostile_index` is unset, `Hostile`
  attempts to download the `human-t2t-hla` index at runtime. Pre-stage the index cache or set
  `--skip_host_removal true`.
- **HL7 FHIR validator**: `FHIR_VALIDATE` downloads `validator_cli.jar` (`6.5.26`) and the
  `hl7.fhir.uv.genomics-reporting#3.0.0` IG package (~50 MB) unless pre-staged. Offline
  terminology validation (`--fhir_tx_server n/a`) checks structure and local `assets/fhir/`
  CodeSystems, while reporting external code-system checks as not performed.

## VCF-only and FASTA-only inputs

- **VCF inputs (`platform=vcf`)** lack read depth and consensus sequences, so `coverage.assessed` is
  `false`, consensus completeness cannot be computed, and the Classification Observation is always
  `Indeterminate` (`qc_status: FAIL`). Variant annotations and FHIR `variant` Observations are still
  produced.
- **FASTA inputs (`platform=fasta`)** do not have raw reads or VCF files, so FHIR `variant`
  Observations are derived from Nextclade amino acid changes and omit nucleotide `gHGVS`, depth (`DP`),
  allele fraction (`AF`), and variant quality (`QUAL`).

## Primer schemes and amplicon dropout

`--primer_scheme` defaults to `none`, so amplicon samples without a `primer_scheme` column or
`--primer_bed` will not be primer-clipped. Verify primer kits with
`tools/primers/detect_primer_scheme.py` before running amplicon cohorts, and adjust `min_len` /
`max_len` for short- vs long-amplicon ONT protocols (`neb_vsl1` uses `1400–2300 bp`).

## WHO classification snapshot

`data/who_variant_classification.csv` ships a dated WHO variant tracking table (`status_as_of`
`2023-03-16`). Update this file or pass a newer CSV with `--who_variant_table` when WHO adds or
de-escalates lineages.

## Opt-in assembly scope

De novo assembly (`--skip_assembly false`) currently consumes Illumina paired-end reads only
(`READ_QC.out.illumina_reads`) alongside consensus FASTAs for QUAST comparison. ONT-only runs skip
`MEGAHIT` / `BLAST` / `ABACAS`.

## Consensus sequence size in FHIR bundles

With `--fhir_include_sequence true` (default), the ~30 kb viral consensus genome string is embedded
inside each FHIR Bundle (`LOINC 86206-0`), increasing file sizes by roughly 30 KB per sample. Set
`--fhir_include_sequence false` to omit the full nucleotide sequence while retaining length,
completeness, N%, and GC% metrics.
