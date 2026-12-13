# Overview

[COVtoFHIR](https://github.com/oucru-id/SARS-CoV-2-to-fhir-full) is a Nextflow pipeline for
SARS-CoV-2 whole-genome and amplicon sequencing analysis from Illumina paired-end reads, Oxford
Nanopore (ONT) reads, finished consensus FASTAs, or pre-called VCFs. It produces depth-masked
consensus genomes, annotated variants, Nextclade lineage and WHO classification calls with QC
gating, and HL7 FHIR R4 resources conforming to the
[Genomics Reporting IG 3.0.0](https://hl7.org/fhir/uv/genomics-reporting/STU3/).

## Key features

- **Four input types in one samplesheet**: Illumina paired-end reads (`bowtie2` + `iVar` or
  `bcftools`), Oxford Nanopore reads (`minimap2` + `samtools ampliconclip` + `medaka`), pre-built
  consensus FASTAs, and pre-called VCFs.
- **Amplicon and metagenomic protocols**: supports ARTIC v3, ARTIC v4.1, ARTIC v5.3.2, NEB
  VarSkip Short v2 (`neb_vss2`), NEB VarSkip Long v1 (`neb_vsl1`), custom BED files, or
  untrimmed metagenomic runs. Includes `tools/primers/detect_primer_scheme.py` to infer the primer
  scheme when laboratory records are missing.
- **Human host read depletion**: removes human reads with `Hostile` (`human-t2t-hla`, optional via
  `--skip_host_removal`) before viral alignment.
- **Depth-masked haploid consensus**: separates minor-allele variant reporting
  (`--variant_min_af`, default `0.25`) from haploid consensus calling (`--consensus_min_af`,
  default `0.50`), and masks positions below `--consensus_min_depth` (default `10`, including 0x
  gaps) with `N` via `mosdepth`.
- **Variant annotation and lineage classification**: annotates VCFs with `snpEff` (buildable
  automatically per run from `MN908947.3`) and classifies consensus sequences with `Nextclade`
  (`nextstrain/sars-cov-2`, optional external `--pangolin_csv`) plus WHO variant tier mapping
  (`VOC`, `VOI`, `VUM`, de-escalated).
- **QC-gated lineage calls**: samples below `--min_completeness` (default `0.80`) or flagged `bad`
  by Nextclade are reported as `Indeterminate` with explicit `qc_reasons`, while preserving raw
  values in `lineage/<id>.lineage.json`.
- **Opt-in de novo assembly**: pass `--skip_assembly false` on Illumina reads to run `cutadapt`,
  `MEGAHIT`, `BLAST`, `ABACAS`, and `QUAST`.
- **Genomic FHIR without patient data, by default**: the genomic bundle uses laboratory sample ids
  only. Clinical resources (`Patient`, `Specimen`, `Encounter`, `ServiceRequest`, `Organization`,
  `Practitioner`, `PractitionerRole`) are built in a separate, optional step and joined into a
  self-contained FHIR `transaction` bundle.
- **Two FHIR profiles**:
  - `generic` (default): plain HL7 Genomics Reporting IG 3.0.0.
  - `satusehat`: conforming to the Indonesian Ministry of Health SATUSEHAT platform (Kemkes
    profiles, `genomics` meta tag, NIK identifiers, and Indonesian administrative/specimen defaults).

## What a run produces

For each sample:
- alignment and coverage summary (`mosdepth` beds, `<id>.coverage.json`, `<id>.mask.bed`)
- annotated VCF (`variants/<id>.annotated.vcf.gz`) and masked consensus FASTA
  (`consensus/<id>.consensus.fasta`)
- Nextclade results, WHO tier, Spike mutations, and QC status (`lineage/<id>.lineage.json`)
- a plain-text sample report (`reports/<id>.summary_report.txt`)
- a PHI-free FHIR genomic bundle (`fhir/genomic/<id>.genomic.fhir.json`)
- with clinical metadata, a FHIR `transaction` bundle (`fhir/bundle/<id>.bundle.fhir.json`) that
  links the genomic report to the patient, specimen, encounter, and requesting organization/clinician

For the whole run: `MultiQC` report, HL7 FHIR `validation_summary.tsv`, optional upload receipts, and
Nextflow execution reports (`pipeline_info/`).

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
