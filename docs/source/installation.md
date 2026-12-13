# Installation

## Requirements

- [Nextflow](https://www.nextflow.io/) **25.04 or later**, with Java 17 or later.
- **One** of the following to provide the bioinformatics and FHIR tools:

| Profile | Provides the tools via |
| --- | --- |
| `-profile docker` (or `podman`) | pinned [BioContainers](https://biocontainers.pro/) and official JRE/Python images |
| `-profile singularity` (or `apptainer`) | the same container images (recommended on HPC) |
| `-profile conda` (or `mamba`) | pinned `conda-forge` and `bioconda` packages |
| none | tools already on `PATH` (see [Running without a profile](#running-without-a-profile)) |

Container images and Conda environments are pulled only for processes that run. An Illumina-only
run with `--skip_assembly true` does not download Medaka, MEGAHIT, or QUAST.

Install Nextflow:

```bash
curl -s https://get.nextflow.io | bash
./nextflow -version
```

## Get the pipeline

Run directly from GitHub:

```bash
nextflow run oucru-id/SARS-CoV-2-to-fhir-full -r v2.0.0 -profile docker \
  --input samplesheet.csv --outdir results
```

Or clone it and run a local copy:

```bash
git clone https://github.com/oucru-id/SARS-CoV-2-to-fhir-full.git
cd SARS-CoV-2-to-fhir-full
nextflow run . -profile docker --input samplesheet.csv --outdir results
```

## Check the installation

Four test profiles use synthetic or lightweight data bundled with the repository:

```bash
nextflow run . -profile test_stub -stub-run      # process wiring only, no containers needed
nextflow run . -profile test_fasta,docker        # pre-assembled Omicron JN.1.7 FASTA end-to-end
nextflow run . -profile test_vcf,docker          # synthetic VCF + clinical metadata + FHIR validation
nextflow run . -profile test,docker              # minimal FASTA run skipping FHIR validator
```

The `test_fasta` run should produce lineage `JN.1.7` (clade `24A`, WHO label `Omicron`,
`qc=PASS`) for `EPI_ISL_19372861.1` in
`results_test_fasta/fhir/genomic/EPI-ISL-19372861-1.genomic.fhir.json` and a linked bundle in
`results_test_fasta/fhir/bundle/EPI-ISL-19372861-1.bundle.fhir.json`.

## Running without a profile

Without a container or Conda profile, these tools must be on `PATH`:

- **All runs**: `bcftools`, `samtools`, `tabix`/`bgzip`, `snpEff` (unless `--skip_snpeff true`),
  `nextclade` (`>= 3.x`), `multiqc`, Python 3 (`openpyxl` needed only for `.xlsx` metadata), and
  Java 17 or later (for the HL7 FHIR validator unless `--skip_fhir_validation true`).
- **Illumina input**: `fastqc`, `fastp`, `hostile` (unless `--skip_host_removal true`),
  `bowtie2`/`bowtie2-build`, `ivar`, `mosdepth`, and optionally `picard` (when
  `--skip_markduplicates false`).
- **ONT input**: `NanoPlot`, `chopper`, `hostile` (unless `--skip_host_removal true`),
  `minimap2`, `medaka`, `mosdepth`.
- **Opt-in assembly (`--skip_assembly false`)**: `cutadapt`, `megahit`, `blastn`/`makeblastdb`,
  `abacas.pl` (unless `--skip_abacas true`), `quast.py` (unless `--skip_quast true`).

## Offline and HPC datasets

Several steps download external reference data unless pre-staged locally:

1. **Nextclade dataset**: stage once and reuse across runs:

   ```bash
   bash tools/nextclade/fetch_dataset.sh db/nextclade
   # optional: pin a dataset release tag
   bash tools/nextclade/fetch_dataset.sh db/nextclade 2024-07-17--12-57-03Z
   ```

   Pass `--nextclade_dir db/nextclade` to skip `NEXTCLADE_DATASET_GET`.

2. **Hostile human index**: `Hostile` uses the `human-t2t-hla` index. Stage it beforehand with
   `hostile fetch --name human-t2t-hla` and pass its cache directory via `--hostile_index`, or
   disable host depletion with `--skip_host_removal true`.

3. **HL7 FHIR validator JAR**: defaults to downloading HAPI FHIR `validator_cli.jar` (`6.5.26`).
   On offline compute nodes, download the JAR once and pass `--fhir_validator /path/to/validator_cli.jar`.

4. **snpEff database**: built dynamically from `--reference` and `--gff` by default; pass
   `--snpeff_db /path/to/snpeff_data` to reuse a pre-built database.

## Notes for container runs

- **Excel metadata**: the `python:3.12.12` container used for `FHIR_CLINICAL` does not include
  `openpyxl`. Export `.xlsx` clinical metadata tables as UTF-8 CSV, or run with `-profile conda` /
  `mamba`.
- **FHIR IG package cache**: `FHIR_VALIDATE` downloads `hl7.fhir.uv.genomics-reporting#3.0.0`
  (about 50 MB) into `$HOME/.fhir` (or task-local `fhir_home` when `$HOME` is not writable). Use
  `--skip_fhir_validation true` when running completely offline without a pre-populated FHIR cache.
- **Medaka models**: `medaka:2.1.0` containers bundle only a small set of V5 models; see
  [Medaka models in containers](limitations.md#medaka-models-in-containers) if using R9.4.1 data.

## Uploading to a FHIR server

Upload is optional and runs only when `--fhir_server_url` is given. It sends only linked bundles
(which require [clinical metadata](clinical_metadata.md)) that passed validation. Credentials are
supplied through [Nextflow secrets](https://docs.seqera.io/nextflow/secrets/):

```bash
nextflow secrets set COVFHIR_CLIENT_ID     '<client id>'
nextflow secrets set COVFHIR_CLIENT_SECRET '<client secret>'

nextflow run oucru-id/SARS-CoV-2-to-fhir-full -profile docker \
  --input samplesheet.csv \
  --patient_metadata site/patients.csv \
  --organization_metadata site/organization.csv \
  --practitioner_metadata site/practitioner.csv \
  --performer_org_id 100000001 \
  --fhir_profile satusehat \
  --fhir_server_url https://<server>/fhir \
  --fhir_auth_url https://<sso>/realms/<realm>
```

- To send an `X-Api-Key` header as well, set the `COVFHIR_API_KEY` secret and add
  `--fhir_upload_api_key true`.
- `--bundle_request_method POST` uses server-assigned ids and `ifNoneExist` on NIK (SATUSEHAT).
  `--external_refs` maps samples to `Patient` or `Encounter` resources already on the server.
- For SATUSEHAT, always test against the Kemkes sandbox first.

The pipeline obtains its own OAuth2 `client_credentials` token from `--fhir_auth_url`. The
standalone helper `tools/satusehat/get_access_token.py` is only for manual checks and stores tokens
under `$COVFHIR_HOME` (default `~/.covfhir`).
