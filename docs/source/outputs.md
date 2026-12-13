# Outputs

## Output directory

```text
results/
├── pipeline_info/          execution report, timeline, trace, DAG, software_versions.yml
├── qc/
│   ├── fastqc/             FastQC reports (Illumina)
│   ├── fastp/              fastp JSON/HTML (Illumina)
│   ├── nanoplot/           NanoStats & NanoPlot HTML (ONT)
│   ├── chopper/            chopper logs (ONT)
│   ├── host_removal/       Hostile logs (when enabled)
│   ├── coverage/           <id>.coverage.json, <id>.mask.bed, mosdepth summary & per-base BEDs
│   └── multiqc/            multiqc_report.html
├── alignment/              sorted/trimmed BAMs, BAIs, and samtools stats/flagstat
├── variants/               <id>.filtered.vcf.gz(.tbi), <id>.annotated.vcf.gz, <id>.snpeff.csv
├── consensus/              <id>.consensus.fasta
├── lineage/                <id>.nextclade.csv, <id>.nextclade.json, <id>.lineage.json
├── assembly/               opt-in cutadapt, megahit, blast, abacas, quast outputs
├── reports/                <id>.summary_report.txt
└── fhir/
    ├── genomic/            <id>.genomic.fhir.json                      (no patient data)
    ├── clinical/           clinical resources, clinical_summary.tsv    (personal data)
    ├── bundle/             <id>.bundle.fhir.json, link_summary.tsv     (personal data)
    ├── validation/         validation_summary.tsv, validation_<n>.json
    └── upload/             <id>.bundle.upload.json
```

## FHIR output layers

| Step | Output | Contains |
| --- | --- | --- |
| genomic (always) | `fhir/genomic/<id>.genomic.fhir.json` | `DiagnosticReport`; Classification/Lineage, `region-studied`, optional Consensus Sequence, and `variant` Observations; `Device`; `Provenance`. **No patient data**: subject is `Patient/<fid>-patient`. |
| clinical (with `--patient_metadata`) | `fhir/clinical/` | `Patient`, `Specimen`, `Encounter`, `ServiceRequest` per sample; `Organization`, `Practitioner`, `PractitionerRole`. **Personal data.** |
| link (with `--patient_metadata`) | `fhir/bundle/<id>.bundle.fhir.json` | Self-contained FHIR `transaction` Bundle per sample with all references resolved inside the bundle. **Personal data.** |

The genomic bundle is a FHIR `collection`. Detailed profiles and terminologies are listed in
[FHIR standards](FHIR.md).

## Genomic bundle

### Classification / Lineage Observation

LOINC `96894-1` paired with `covfhir-observation-code` `sarscov2-classification`. When QC passes,
`valueCodeableConcept` carries the Pango lineage; when QC fails, it carries `"SARS-CoV-2 lineage
Indeterminate"`. Components:

- **SARS-CoV-2 variant [Type]** (LOINC `96741-4`): SNOMED `840533007` with WHO label text (e.g.
  `Omicron`) or `"No WHO-designated variant"`
- **SARS-CoV-2 lineage** (LOINC `96895-8`): Pango lineage (`Nextclade_pango` or external
  `--pangolin_csv`)
- **SARS-CoV-2 clade** (LOINC `96896-6`): Nextstrain clade (e.g. `24A`, `21J`)
- **WHO variant classification tier** (`who-variant-classification`): `VOC`, `VOI`, `VUM`,
  `previous_VOC`, `previous_VOI`, `not_designated`, or `unknown`
- **Classification confidence** (`classification-confidence`): `high`, `medium`, `low`, or `none`
- **Sequencing and consensus QC status** (`sequencing-qc`): `PASS` or `FAIL`
- **S gene mutations detected** (LOINC `96751-3`, omitted if none): comma-separated Spike changes
  (e.g. `S:D614G, S:P681R`)

Notes record whether lineage came from `Nextclade_pango` or external `pangolin`, the WHO table
status date, and any `qc_reasons`.

### Region-studied Observation

LOINC `53041-0` (`DNA region of interest panel`, profile `region-studied`), summarizing genome
coverage and consensus sequence quality:

- **Genomic reference sequence** (LOINC `48013-7`): RefSeq `NC_045512.2`
- **Sequence stats** (when a consensus sequence is present): `sequence-length` (`{bp}`),
  `sequence-completeness` (`%` non-N bases), `ambiguous-bases` (`%` N), and `gc-content` (`%`)
- **Sequencing QC status** (`sequencing-qc`): `PASS` or `FAIL`
- **Read coverage** (when read-assessed, i.e. Illumina or ONT): `coverage-breadth` (`%` bases at
  `>= --consensus_min_depth`) and Mean sequencing depth (LOINC `82121-5`, `{fold}`)

### Consensus Sequence Observation

When `--fhir_include_sequence true` (default) and a consensus FASTA exists, one Observation
(`LOINC 86206-0` / `viral-consensus-sequence`) stores the FASTA sequence string in `valueString`
together with `sequence-length`, `sequence-completeness`, `ambiguous-bases`, and `gc-content`
components. Pass `--fhir_include_sequence false` to omit the full nucleotide string from FHIR JSON.

### Variant Observations

One Observation per detected variant (LOINC `69548-6`, `valueCodeableConcept` `LA9633-4` Present,
profile `variant`). Components differ slightly between VCF-backed runs and FASTA-only runs:

- **Illumina, ONT, and VCF inputs**:
  - **Genomic DNA change (gHGVS)** (LOINC `81290-9`, e.g. `NC_045512.2:g.23403A>G`)
  - **Genomic reference sequence** (LOINC `48013-7`, `NC_045512.2`)
  - **Variant exact start-end** (LOINC `81254-5`, `valueRange`)
  - **Allelic read depth** (LOINC `82121-5`), **Allele frequency** (LOINC `81258-6`), and
    **Variant quality** (`variant-quality`) when present in the VCF
  - **Gene studied** (LOINC `48018-6`, NCBI GeneID when mapped), **DNA change type** (LOINC `48019-4`,
    Sequence Ontology term), **Amino acid change (pHGVS)** (LOINC `48005-3`, prefixed with NCBI
    protein accession from `MN908947.3.gff`), and **Functional impact** (LOINC `53037-8`) from
    `snpEff` annotations
- **FASTA inputs** (no read VCF): emitted from Nextclade `aaSubstitutions`, `aaDeletions`, and
  `aaInsertions` with **Gene studied** (`48018-6`), **Amino acid change** (`48005-3`), **Reference
  sequence** (`48013-7`), and **DNA change type** (`48019-4`, `missense_variant` / `inframe_deletion` /
  `inframe_insertion`).

### DiagnosticReport, Device and Provenance

- **DiagnosticReport**:
  - `generic`: `genomic-report`, LOINC `51969-4` + `81247-9`
  - `satusehat`: `genomics-report`, LOINC `81247-9`
  - Includes human-readable `conclusion`, `conclusionCode` (`SNOMED 840533007` plus the Pango
    lineage coding on QC `PASS`), base64 HTML summary in `presentedForm`, and `performer` when
    `--performer_org_id` is given.
- **Device**: `Device/covfhir-pipeline` recording the pipeline version, repository, and key
  thresholds (`variant-caller`, `consensus-min-depth`, `consensus-min-af`, `variant-min-af`,
  `variant-min-quality`, `min-completeness`, `host-removal`).
- **Provenance**: links `DiagnosticReport` and all Observations to the pipeline `Device` (as
  `assembler`) and performing `Organization` (as `performer`, when configured).

## Lineage QC gating

In `bin/parse_nextclade.py`:

- A sample **fails** QC (`qc_status: FAIL`, `lineage: Indeterminate`, `clade: Indeterminate`,
  `who_label: null`) when any of these holds:
  - no consensus sequence is available (e.g. VCF input) or consensus is empty;
  - non-N completeness `< --min_completeness` (default `0.80`);
  - Nextclade `qc.overallStatus` is `bad` or Nextclade reports `errors`.

Confidence tiers:

| Confidence | Rule |
| --- | --- |
| `high` | QC `PASS`, Nextclade `qc.overallStatus == good`, and completeness `>= 0.90` |
| `medium` | QC `PASS`, Nextclade `qc.overallStatus` in `{good, mediocre}`, and completeness `>= 0.80` |
| `low` | QC `PASS` below those thresholds, or QC `FAIL` when a non-empty consensus sequence exists |
| `none` | Missing or empty consensus sequence (including VCF-only inputs) |

## Clinical resources and linked bundle

When `--patient_metadata` is supplied, `FHIR_CLINICAL` and `FHIR_LINK` generate `fhir/clinical/`
and self-contained `transaction` bundles in `fhir/bundle/<id>.bundle.fhir.json`. See
[Clinical metadata](clinical_metadata.md#what-the-link-step-adds).
