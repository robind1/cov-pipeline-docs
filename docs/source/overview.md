# Overview

[COVtoFHIR](https://github.com/oucru-id/SARS-CoV-2-to-fhir-full) is a Nextflow pipeline for
SARS-CoV-2 whole-genome and amplicon sequencing analysis from Illumina paired-end reads, Oxford
Nanopore (ONT) reads, finished consensus FASTAs, or pre-called VCFs. It produces depth-masked
consensus genomes, annotated variants, Nextclade lineage and WHO classification calls with QC
gating, and HL7 FHIR R4 resources conforming to the
[Genomics Reporting IG 3.0.0](https://hl7.org/fhir/uv/genomics-reporting/STU3/).

## Key features

- **Four input types in one samplesheet**: Illumina paired-end reads, Oxford Nanopore reads, pre-built
  consensus FASTAs, and pre-called VCFs.
- **Amplicon and metagenomic protocols**: supports ARTIC v3, ARTIC v4.1, ARTIC v5.3.2, NEB
  VarSkip Short v2, NEB VarSkip Long v1, custom BED files, or
  untrimmed metagenomic runs.
- **Human host read depletion**: removes human reads with `Hostile` before viral alignment.
- **Depth-masked haploid consensus**: separates minor-allele variant reporting
from haploid consensus calling, and masks positions below `--consensus_min_depth` with `N` via `mosdepth`.
- **Variant annotation and lineage classification**: annotates VCFs with `snpEff`and classifies consensus sequences with `Nextclade`
  (`nextstrain/sars-cov-2`, optional external `--pangolin_csv`) plus WHO variant tier mapping
  (`VOC`, `VOI`, `VUM`, de-escalated).
- **QC-gated lineage calls**: samples below `--min_completeness` or flagged `bad`
  by Nextclade are reported as `Indeterminate` with explicit `qc_reasons`.
- **Opt-in de novo assembly**: pass `--skip_assembly false` on Illumina reads to run `cutadapt`,
  `MEGAHIT`, `BLAST`, `ABACAS`, and `QUAST`.
- **Genomic FHIR without patient data, by default**: the genomic bundle uses laboratory sample ids
  only. Clinical resources (`Patient`, `Specimen`, `Encounter`, `ServiceRequest`, `Organization`,
  `Practitioner`, `PractitionerRole`) are built in a separate, optional step and joined into a
  self-contained FHIR `transaction` bundle.

## What a run produces

For each sample:
- alignment and coverage summary.
- annotated VCF and masked consensus FASTA.
- Nextclade results, WHO tier, Spike mutations, and QC status.
- a plain-text sample report.
- a PHI-free FHIR genomic bundle.
- with clinical metadata, a FHIR `transaction` bundle that
  links the genomic report to the patient, specimen, encounter, and requesting organization/clinician

## Repository layout

```text
SARS-CoV-2-to-fhir-full
├── main.nf                  entry point
├── workflows/covfhir.nf     main workflow and samplesheet validation
├── subworkflows/local/      prepare_reference, read_qc, consensus_illumina, consensus_nanopore,
│                            vcf_input, lineage, assembly, fhir, utils_params
├── modules/local/           one process per tool or step
├── bin/                     Python steps (coverage, Nextclade parser, iVar TSV->VCF, report,
│                            genomic/clinical/link FHIR, validation summary, upload)
├── conf/                    resources, output layout, test profiles
├── assets/                  samplesheet schema, NO_FILE placeholder, FHIR CodeSystems,
│                            clinical metadata CSV templates
├── data/                    MN908947.3 FASTA/GFF3, WHO classification table, primer_schemes/
├── tools/                   detect_primer_scheme.py, fetch_dataset.sh, check_no_phi.py,
│                            SATUSEHAT token helper
├── tests/                   pytest suite, synthetic VCF/FASTA/stub data and metadata fixtures
├── templates/               upload shell wrapper
├── nextflow.config          parameters and execution profiles
└── nextflow_schema.json     parameter schema
```

COVtoFHIR is released under the MIT licence.
