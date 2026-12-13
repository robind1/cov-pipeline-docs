# Configuration

All parameters are defined in
[`nextflow_schema.json`](https://github.com/oucru-id/SARS-CoV-2-to-fhir-full/blob/main/nextflow_schema.json)
and displayed with `nextflow run . --help`.

## Most used parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `--input` | | CSV samplesheet (see [Inputs](inputs.md)) |
| `--outdir` | `results` | Output directory |
| `--primer_scheme` | `none` | Default scheme under `--primer_scheme_dir` when omitted in samplesheet (`artic_v3`, `artic_v4_1`, `artic_v5_3_2`, `neb_vss2`, `neb_vsl1`, `none`) |
| `--medaka_model` | | Default Medaka model for ONT samples lacking a per-sample model |
| `--skip_host_removal` | `false` | Skip human host read depletion with Hostile |
| `--variant_caller` | `bcftools` | Illumina variant caller (`bcftools` or `ivar`) |
| `--consensus_min_depth` | `10` | Minimum depth to call a consensus base; lower depths are masked with `N` |
| `--min_completeness` | `0.80` | Minimum non-N consensus completeness required for a definitive lineage call |
| `--skip_assembly` | `true` | Opt-in Illumina de novo assembly (`false` enables MEGAHIT + BLAST + ABACAS + QUAST) |
| `--fhir_profile` | `generic` | `generic` or `satusehat` (see [FHIR standards](FHIR.md)) |
| `--patient_metadata` | | Enables clinical resource generation and linked `transaction` bundles |
| `--skip_fhir_validation` | `false` | Skip the HL7 FHIR validator |

## All parameters

### Input and output

| Parameter | Default | Description |
| --- | --- | --- |
| `input` | | Samplesheet CSV (`sample,platform,protocol,primer_scheme,medaka_model,fastq_1,fastq_2,fasta,vcf,min_len,max_len`). |
| `reads_dir` | | Legacy folder input for `<id>_{1,2}_illumina.fastq.gz` and `<id>_ont.fastq.gz`. |
| `fasta_dir` | | Legacy folder input for `<id>.{fasta,fa,fna,fas}`. |
| `vcf_dir` | | Legacy folder input for `<id>.vcf(.gz)`. |
| `outdir` | `results` | Output directory (`--results_dir` is deprecated). |

### Reference data and primer schemes

| Parameter | Default | Description |
| --- | --- | --- |
| `reference` | `data/MN908947.3.fasta` | Reference genome FASTA (Wuhan-Hu-1). |
| `gff` | `data/MN908947.3.gff` | Reference GFF3 annotation (used for `snpEff` DB build and RefSeq protein accessions). |
| `contig` | `MN908947.3` | Contig name matching `--reference` and primer BED files. |
| `fhir_reference_accession` | `NC_045512.2` | RefSeq accession reported in FHIR resources. |
| `who_variant_table` | `data/who_variant_classification.csv` | CSV mapping WHO variant labels (`clade_who`) to WHO tracking tiers. |
| `primer_scheme_dir` | `data/primer_schemes` | Directory containing named primer scheme subdirectories (`primer.bed`, `primers.fasta`). |
| `primer_scheme` | `none` | Default scheme directory name under `primer_scheme_dir`, or `none`. |
| `primer_bed` | | Explicit primer BED path applied to all `amplicon` samples, overriding `primer_scheme`. |
| `protocol` | `amplicon` | Default sequencing protocol when omitted in samplesheet (`amplicon` or `metagenomic`). |

### Read QC and host removal

| Parameter | Default | Description |
| --- | --- | --- |
| `illumina_min_len` | `50` | Minimum read length retained by `fastp`. |
| `min_base_quality` | `20` | Minimum base Phred quality for `fastp`, `bcftools mpileup`, and `iVar variants`. |
| `nanopore_min_q` | `10` | Minimum mean read quality for `chopper`. |
| `nanopore_min_l` | `200` | Default `chopper` minimum read length (bp) when no primer scheme window applies. |
| `nanopore_max_l` | `3000` | Default `chopper` maximum read length (bp) when no primer scheme window applies. |
| `skip_host_removal` | `false` | Skip `Hostile` human read removal. |
| `hostile_index` | | Pre-staged `Hostile` index directory for offline/cached runs. |
| `hostile_index_name` | `human-t2t-hla` | `Hostile` reference index name. |

### Alignment, variant calling and consensus masking

| Parameter | Default | Description |
| --- | --- | --- |
| `ivar_min_quality` | `20` | Minimum base quality for `ivar trim` (`-q`). |
| `ivar_min_length` | `30` | Minimum read length after `ivar trim` (`-m`). |
| `ivar_include_no_primer` | `true` | Pass `-e` to `ivar trim` to retain reads with no detected primer match. |
| `skip_markduplicates` | `true` | Skip Picard `MarkDuplicates` (keep `true` for amplicon tiling libraries). |
| `variant_caller` | `bcftools` | Illumina variant caller: `bcftools` (haploid) or `ivar`. |
| `consensus_min_depth` | `10` | Minimum depth required for a variant to enter VCF/consensus and for a base not to be masked with `N`. |
| `consensus_min_af` | `0.5` | Minimum alternate allele fraction (`0.5`–`1.0`) to incorporate a variant into the haploid consensus. |
| `variant_min_af` | `0.25` | Minimum alternate allele fraction (`0.01`–`1.0`) retained in reported variant VCFs. |
| `variant_min_quality` | `20` | Minimum VCF `QUAL` (or `FORMAT/GQ` for Medaka) required for variant inclusion. |
| `mpileup_max_depth` | `10000` | Maximum per-site read depth passed to `bcftools` / `samtools mpileup`. |
| `medaka_model` | | Default Medaka model for ONT variant calling. |
| `medaka_batch_size` | `100` | Inference batch size for `medaka`. |

### Annotation, lineage and opt-in assembly

| Parameter | Default | Description |
| --- | --- | --- |
| `snpeff_db` | | Pre-built `snpEff` database directory (optional; built automatically per run if unset). |
| `skip_snpeff` | `false` | Skip `snpEff` VCF annotation. |
| `nextclade_dir` | | Pre-staged `nextstrain/sars-cov-2` dataset directory. If unset, fetched once per run. |
| `nextclade_dataset_tag` | | Pin a specific Nextclade dataset tag when downloading at runtime. |
| `pangolin_csv` | | External Pangolin CSV whose `lineage` column overrides `Nextclade_pango`. |
| `min_completeness` | `0.80` | Minimum fraction (`0.0`–`1.0`) of non-`N` consensus bases required for a `PASS` lineage call. |
| `skip_assembly` | `true` | Skip opt-in Illumina de novo assembly (`cutadapt`, `MEGAHIT`, `BLAST`, `ABACAS`, `QUAST`). |
| `skip_abacas` | `false` | Skip `ABACAS` contig ordering when `--skip_assembly false`. |
| `skip_quast` | `false` | Skip `QUAST` assembly assessment when `--skip_assembly false`. |

### FHIR output and clinical metadata

| Parameter | Default | Description |
| --- | --- | --- |
| `fhir_profile` | `generic` | `generic` (HL7 Genomics Reporting IG 3.0.0) or `satusehat` (Kemkes profiles/tags/extensions). |
| `fhir_include_sequence` | `true` | Embed the consensus genome sequence in a `Observation.valueString` (`LOINC 86206-0`). |
| `performer_org_id` | | FHIR id of the performing laboratory `Organization`. |
| `performer_org_name` | | Display name of the performing laboratory `Organization`. |
| `identifier_system_base` | | Base URI for business identifiers in the `generic` profile. |
| `patient_metadata` | | Patient clinical metadata CSV/XLSX; enables `FHIR_CLINICAL` and `FHIR_LINK`. |
| `organization_metadata` | | Organization metadata CSV/XLSX (first row used). |
| `practitioner_metadata` | | Practitioner metadata CSV/XLSX (first row used). |
| `external_refs` | | JSON `{fhir_id: {"Patient": "<server id>", "Encounter": "<server id>"}}` for pre-existing server resources. |
| `require_clinical` | `false` | Fail the run if any sequenced sample has no row in `--patient_metadata`. |
| `bundle_request_method` | `PUT` | Transaction entry HTTP method (`PUT` deterministic ids, or `POST` server-assigned ids). |
| `publish_clinical` | `true` | Publish intermediate resources to `<outdir>/fhir/clinical/`. |

### FHIR validation and upload

| Parameter | Default | Description |
| --- | --- | --- |
| `skip_fhir_validation` | `false` | Skip the HL7 FHIR validator. |
| `fhir_validator` | HAPI FHIR `6.5.26` `validator_cli.jar` URL | Local path or URL to HL7 `validator_cli.jar`. |
| `fhir_ig` | `hl7.fhir.uv.genomics-reporting#3.0.0` | HL7 FHIR Implementation Guide package identifier. |
| `fhir_tx_server` | `n/a` | Terminology server URL (`n/a` validates offline). |
| `fail_on_validation_error` | `true` (`generic`) / `false` (`satusehat`) | Stop the pipeline when any validated bundle has errors. |
| `fhir_validation_batch_size` | `50` | Number of FHIR JSON files checked per validator JVM invocation. |
| `fhir_server_url` | | Base FHIR server URL. Upload runs only when set (requires `--patient_metadata`). |
| `fhir_auth_url` | | OAuth2/OIDC realm URL for `client_credentials` token retrieval. |
| `fhir_upload_api_key` | `false` | Send `COVFHIR_API_KEY` secret as an `X-Api-Key` HTTP header. |

### Resource limits

| Parameter | Default | Description |
| --- | --- | --- |
| `max_cpus` | `min(8, host CPUs)` | Maximum CPUs any task may request. |
| `max_memory` | `16 GB` | Maximum memory any task may request. |
| `max_time` | `24h` | Maximum wall time any task may run. |
| `trace_report_suffix` | start timestamp | Timestamp suffix for `pipeline_info/` report filenames. |

## WHO variant classification table

`data/who_variant_classification.csv` maps Nextclade's WHO Greek-letter label (`clade_who`, e.g.
`Omicron`, `Delta`, `Alpha`) to a WHO tracking tier (`VOC`, `VOI`, `VUM`, `previous_VOC`,
`previous_VOI`) and `status_as_of` date. Supply an updated CSV with `--who_variant_table` when WHO
revises variant designations.
