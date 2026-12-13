# Clinical metadata

The clinical step is optional. It runs when `--patient_metadata` is supplied and converts up to three
tables into FHIR resources. Its outputs are stored separately from the genomic bundles, which
never contain patient data:

- **patient table** (`--patient_metadata`): one row per sample, producing `Patient`, `Specimen`,
  `Encounter`, and `ServiceRequest`.
- **organization table** (`--organization_metadata`): the performing laboratory, producing
  `Organization`.
- **practitioner table** (`--practitioner_metadata`): the responsible clinician or specimen
  collector, producing `Practitioner` and `PractitionerRole`.

```bash
nextflow run oucru-id/SARS-CoV-2-to-fhir-full -r v2.0.0 -profile docker \
  --input samplesheet.csv \
  --patient_metadata site/patients.csv \
  --organization_metadata site/organization.csv \
  --practitioner_metadata site/practitioner.csv \
  --performer_org_id 100000001 \
  --outdir results
```

Header-only templates are bundled in `assets/metadata_templates/`:
- `patient_clinical_metadata.csv`
- `organization_metadata.csv`
- `practitioner_metadata.csv`

A sample with no matching row in `--patient_metadata` receives a genomic bundle only and is recorded
as `missing_clinical` in `fhir/bundle/link_summary.tsv`. Pass `--require_clinical true` to turn
missing clinical rows into a pipeline failure.

## File format

- **CSV** (UTF-8, optional BOM) or **`.xlsx`** (`openpyxl` required; in container runs export as
  CSV or use `-profile conda` — see [Notes for container runs](installation.md#notes-for-container-runs)).
- Every cell is read as text so NIKs and Kemkes administrative codes keep leading zeros. In Excel,
  format code columns as **Text** before saving.
- Lines starting with `#` before the header row are treated as comments.
- Blank cells mean unknown; the corresponding FHIR field is omitted rather than fabricated
  (except SATUSEHAT specimen defaults described below).
- Invalid files fail loudly on: missing metadata file, missing `sample_id` column, duplicate
  `sample_id`, or two sample ids collapsing to the same normalized FHIR id (e.g. `COV_1` and
  `COV.1`).

## Patient table

`sample_id` is required; all other columns are optional. Unrecognised columns emit a warning and are
ignored.

| Column | Used for | Notes |
| --- | --- | --- |
| `sample_id` | links the row to the genomic sample | exact match, normalized FHIR id match, or match without `_ont` / `_illumina` suffix |
| `family_name`, `given_name` | `Patient.name` | omitted and flagged if both empty |
| `gender` | `Patient.gender` | accepts `laki-laki`/`pria`/`male`/`m` and `perempuan`/`wanita`/`female`/`f` |
| `birth_date` | `Patient.birthDate` | `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`; other formats omitted and flagged |
| `age`, `diagnosis_date`, `treatment_history`, `contact_number` | reserved metadata fields | retained in template schema; not mapped into FHIR |
| `nik` | `Patient.identifier` (`satusehat` only) | must be 16 digits; invalid values omitted and flagged |
| `address`, `city`, `state`, `country` | `Patient.address` | `satusehat` defaults `country` to `ID` |
| `province_code`, `city_code`, `district_code`, `village_code` | Kemkes `administrativeCode` extension (`satusehat` only) | attached to `Patient` and `Patient.address` |
| `latitude`, `longitude` | `geolocation` extension on address | both must parse as decimals |
| `citizenship_status` | Kemkes `citizenshipStatus` extension (`satusehat` only) | e.g. `WNI`, `WNA` |
| `specimen_type_code`, `specimen_type_display` | `Specimen.type` (SNOMED CT) | e.g. `258500001` `Nasopharyngeal swab` |
| `specimen_collection_method_code`, `_display`, `_text` | `Specimen.collection.method` (`v2-0488`) | e.g. `SWA` `Swab` |
| `specimen_quantity_value`, `specimen_quantity_unit` | `Specimen.collection.quantity` (UCUM) | numeric value and unit string |
| `specimen_collected_date` | `Specimen.collection.collectedDateTime`, `Encounter.period.start` | FHIR date or date-time with timezone |
| `specimen_received_date` | `Specimen.receivedTime` | FHIR date or date-time with timezone |
| `encounter_id` | reference an existing server `Encounter` | optional; skips generating a new `Encounter` |
| `location_id` | `Encounter.location` | references an existing server `Location` |

```{note}
In `--fhir_profile satusehat`, if specimen type or collection method columns are blank,
COVtoFHIR fills `258500001` (*Nasopharyngeal swab*, SNOMED CT) and `SWA` (*Swab*, HL7 `v2-0488`).
In `--fhir_profile generic`, blank specimen type fields are omitted and flagged as
`specimen_type_missing`.
```

## Organization table

The first row is used (unless empty).

| Column | Used for |
| --- | --- |
| `org_id` (required) | `Organization.id` and identifier (`satusehat`); `performer` on reports and Observations |
| `name`, `alias` | `Organization.name` and `alias` |
| `type_code`, `type_display`, `type_text` | `Organization.type` (Kemkes `organization-type` coding in `satusehat`) |
| `phone`, `email` | `Organization.telecom` |
| `address_line`, `city`, `state`, `country` | `Organization.address` (`satusehat` defaults `country` to `ID`) |
| `province_code`, `city_code`, `district_code` | Kemkes `administrativeCode` extension (`satusehat` only) |
| `latitude`, `longitude` | `geolocation` extension on `Organization.address` |

## Practitioner table

The first row is used (unless empty).

| Column | Used for |
| --- | --- |
| `practitioner_id` (required) | `Practitioner.id`; specimen collector, requester, encounter attender, report performer |
| `name`, `phone`, `gender`, `birth_date` | `Practitioner` demographics and telecom |
| `nik` | `Practitioner.identifier` (16 digits, `satusehat` only) |
| `str_kki_number`, `qualification_period_start` | STR-KKI qualification (`satusehat` only) |
| `role_id`, `role_code`, `role_display`, `role_text` | `PractitionerRole` linked to the Practitioner and Organization |

## What the link step adds

For each sample matched in `--patient_metadata`, `FHIR_LINK` (`bin/link_fhir_bundle.py`) writes
`fhir/bundle/<id>.bundle.fhir.json`, a FHIR `transaction` Bundle containing all genomic and clinical
entries with:

- `DiagnosticReport.basedOn` pointing to `ServiceRequest`
- `DiagnosticReport.encounter` pointing to `Encounter`
- `DiagnosticReport.performer` including `Organization` and `Practitioner`
- every internal `ResourceType/id` reference rewritten to its entry `urn:uuid:...` (or server id when
  `--external_refs` provides `Patient` / `Encounter` mappings); unresolved internal references fail
  the step

`fhir/clinical/clinical_summary.tsv` and `fhir/bundle/link_summary.tsv` record match statuses
(`matched`, `missing_clinical`, `orphan_row`, `linked`) and data-quality flags such as
`birth_date_missing` without exposing any personal values.
