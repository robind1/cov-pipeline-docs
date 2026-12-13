# FHIR standards

COVtoFHIR writes HL7 FHIR R4 conforming to the
[Genomics Reporting IG 3.0.0](https://hl7.org/fhir/uv/genomics-reporting/STU3/). Select the output
profile with `--fhir_profile`:

- **`generic`** (default): HL7 Genomics Reporting IG 3.0.0.
- **`satusehat`**: Indonesian Ministry of Health SATUSEHAT conventions (Kemkes profiles,
  `genomics` meta tag, NIK identifiers, and Kemkes extensions).

## Profiles

Genomics Reporting StructureDefinitions live under
`http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/`, and Kemkes StructureDefinitions
under `https://fhir.kemkes.go.id/r4/StructureDefinition/`.

| Resource | `generic` | `satusehat` |
| --- | --- | --- |
| Variant Observation | Genomics Reporting `variant` | same (+ `genomics` meta tag) |
| Region-studied Observation | Genomics Reporting `region-studied` | same (+ `genomics` meta tag) |
| Classification & Consensus Observations | base FHIR `Observation` | same (+ `genomics` meta tag) |
| DiagnosticReport | Genomics Reporting `genomic-report` | Genomics Reporting `genomics-report` (+ `genomics` meta tag) |
| Device, Provenance | base FHIR R4 | same (+ `genomics` meta tag) |
| Patient, Specimen, Encounter, ServiceRequest, Organization, Practitioner, PractitionerRole | base FHIR R4 | Kemkes profile of the same resource type |
| Bundle (linked transaction) | base FHIR R4 | Kemkes `Bundle` |

## LOINC codes

| Code | Display | Used in |
| --- | --- | --- |
| `96894-1` | SARS-CoV-2 (COVID-19) sequencing and identification panel | Classification Observation (`code`) |
| `96741-4` | SARS-CoV-2 (COVID-19) variant [Type] | Classification component (SNOMED `840533007` + WHO label) |
| `96895-8` | SARS-CoV-2 (COVID-19) lineage [Identifier] | Classification component (Pango lineage) |
| `96896-6` | SARS-CoV-2 (COVID-19) clade [Type] | Classification component (Nextstrain clade) |
| `96751-3` | SARS-CoV-2 (COVID-19) S gene mutation detected | Classification component (Spike changes) |
| `53041-0` | DNA region of interest panel | Region-studied Observation (`code`) |
| `86206-0` | Whole genome sequence analysis | Consensus Sequence Observation (`code`) |
| `69548-6` | Genetic variant assessment | Variant Observation (`code`, value `LA9633-4` Present) |
| `51969-4` | Genetic analysis report | DiagnosticReport (`generic`) |
| `81247-9` | Master HL7 genetic variant reporting panel | DiagnosticReport (`satusehat`; second coding in `generic`) |
| `81290-9` | Genomic DNA change (gHGVS) | Variant component (VCF path) |
| `48013-7` | Genomic reference sequence [ID] | Region-studied and Variant component (`NC_045512.2`) |
| `82121-5` | Allelic read depth | Variant component (DP); mean depth in Region-studied |
| `81258-6` | Sample variant allelic frequency | Variant component (AF) |
| `48018-6` | Gene studied [ID] | Variant component (NCBI GeneID) |
| `48019-4` | DNA change type | Variant component (Sequence Ontology) |
| `48005-3` | Amino acid change (pHGVS) | Variant component |
| `53037-8` | Genetic variation clinical significance [Imp] | Variant component (snpEff impact description) |
| `81254-5` | Variant exact start-end | Variant component (`valueRange`, VCF path) |

## SARS-CoV-2 gene identifiers

Gene studied (`LOINC 48018-6`) maps SARS-CoV-2 loci to NCBI GeneIDs (`https://www.ncbi.nlm.nih.gov/gene`):

| Gene | NCBI GeneID | Display |
| --- | --- | --- |
| `orf1ab` / `orf1a` | `43740578` | ORF1ab / ORF1a polyprotein |
| `S` | `43740568` | Surface glycoprotein (spike) |
| `ORF3a` | `43740569` | ORF3a protein |
| `E` | `43740570` | Envelope protein |
| `M` | `43740571` | Membrane glycoprotein |
| `ORF6` | `43740572` | ORF6 protein |
| `ORF7a` | `43740573` | ORF7a protein |
| `ORF7b` | `43740574` | ORF7b protein |
| `N` | `43740575` | Nucleocapsid phosphoprotein |
| `ORF10` | `43740576` | ORF10 protein |
| `ORF8` | `43740577` | ORF8 protein |

## Sequence Ontology terms

DNA change type (`LOINC 48019-4`) translates `snpEff` effect names and Nextclade mutation types to
Sequence Ontology (`http://www.sequenceontology.org`) codes:

| Code | Term | Code | Term |
| --- | --- | --- | --- |
| `SO:0001583` | `missense_variant` | `SO:0001631` | `upstream_gene_variant` |
| `SO:0001819` | `synonymous_variant` | `SO:0001632` | `downstream_gene_variant` |
| `SO:0001587` | `stop_gained` | `SO:0001628` | `intergenic_variant` |
| `SO:0001578` | `stop_lost` | `SO:0000605` | `intergenic_region` |
| `SO:0002012` | `start_lost` | `SO:0001627` | `intron_variant` |
| `SO:0001589` | `frameshift_variant` | `SO:0001623` | `5_prime_utr_variant` |
| `SO:0001821` | `inframe_insertion` | `SO:0001624` | `3_prime_utr_variant` |
| `SO:0001822` | `inframe_deletion` | `SO:0001818` | `protein_altering_variant` |
| `SO:0001823` | `conservative_inframe_insertion` | `SO:0001580` | `coding_sequence_variant` |
| `SO:0001824` | `disruptive_inframe_insertion` | `SO:0001619` | `non_coding_transcript_variant` |
| `SO:0001825` | `conservative_inframe_deletion` | `SO:0001566` | `regulatory_region_variant` |
| `SO:0001826` | `disruptive_inframe_deletion` | `SO:0001630` | `splice_region_variant` |
| `SO:0001582` | `initiator_codon_variant` | `SO:0001629` | `splice_site_variant` |
| `SO:0001567` | `stop_retained_variant` | | |

## Project CodeSystems

Concepts not covered by LOINC or SNOMED CT use five CodeSystems shipped in `assets/fhir/` under
`http://terminology.spheres.id/CodeSystem/` and passed to the HL7 validator via `-ig`:

| CodeSystem | Purpose & codes |
| --- | --- |
| `covfhir-observation-code` | `sarscov2-classification`, `who-variant-classification`, `classification-confidence`, `sequencing-qc`, `viral-consensus-sequence`, `sequence-length`, `sequence-completeness`, `ambiguous-bases`, `gc-content`, `coverage-breadth`, `variant-quality`, `lineage-source`, `nextclade-qc-score` |
| `who-variant-classification` | `VOC`, `VOI`, `VUM`, `previous_VOC`, `previous_VOI`, `not_designated`, `unknown` |
| `sars-cov-2-pango-lineage` | Pango lineage designations (e.g. `JN.1.7`, `AY.103`) |
| `sars-cov-2-nextstrain-clade` | Nextstrain clade designations (e.g. `24A`, `21J`) |
| `pipeline-property` | `Device.property` codes (`source-repository`, `variant-caller`, `consensus-min-depth`, `consensus-min-af`, `variant-min-af`, `variant-min-quality`, `min-completeness`, `host-removal`) |

## SATUSEHAT conventions

When `--fhir_profile satusehat` is selected:

- **Genomic tags**: `Observation`, `DiagnosticReport`, `Device`, and `Provenance` carry tag
  `http://terminology.kemkes.go.id/sp` code `genomics`.
- **DiagnosticReport**: uses profile `genomics-report` and LOINC `81247-9` (`Master HL7 genetic
  variant reporting panel`).
- **Clinical identifiers and extensions**: `Patient` and `Practitioner` carry 16-digit NIKs
  (`https://fhir.kemkes.go.id/id/nik`); organization-scoped identifiers use
  `http://sys-ids.kemkes.go.id/<resource>/<org_id>`; addresses and patients support Kemkes
  `administrativeCode` and `citizenshipStatus` extensions; blank `Specimen` type/method default to
  SNOMED `258500001` (*Nasopharyngeal swab*) and `v2-0488` `SWA` (*Swab*).
- **Validation**: Kemkes StructureDefinitions are not resolvable offline, so
  `--fail_on_validation_error` defaults to `false` for `satusehat` (override with `true` if using
  a custom IG package / terminology server).
