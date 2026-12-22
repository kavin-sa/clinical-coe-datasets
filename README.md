# Clinical CoE — Synthetic Clinical Datasets

A collection of generated patient-record fixtures intended for software development and data integration exercises. All patient, encounter, organization and clinician records in this release are simulated; no real patient records were used.

## Dataset inventory

| File | Records |
| --- | ---: |
| `data/allergies.json` | 63 |
| `data/care_plans.json` | 500 |
| `data/clinical_notes.json` | 500 |
| `data/conditions.json` | 500 |
| `data/departments.json` | 1 |
| `data/encounters.json` | 500 |
| `data/family_history.json` | 500 |
| `data/fhir_observations.json` | 3,124 |
| `data/lab_results.json` | 3,124 |
| `data/medical_history.json` | 500 |
| `data/medication_requests.json` | 500 |
| `data/medications.json` | 500 |
| `data/mimic_labevents.csv` | 3,124 |
| `data/observations.json` | 3,124 |
| `data/omop_measurement.csv` | 3,124 |
| `data/organizations.json` | 1 |
| `data/patients.json` | 500 |
| `data/practitioners.json` | 1 |
| `data/social_history.json` | 500 |
| `data/vital_signs.json` | 10,000 |

## Notes

- Patients and encounters use synthetic identifiers. Several tables link records by patient and encounter ID.
- The observation, laboratory, FHIR-shaped JSON, MIMIC-shaped CSV and OMOP-shaped CSV files provide different representations of overlapping observations, not independent datasets.
- The FHIR-, MIMIC- and OMOP-shaped files are illustrative mappings for software testing, not official exports from those projects or a claim of standards compliance.
- Values, codes, missing fields and inconsistencies are generated fixtures. These data have not been clinically validated and must not be used for clinical decisions or patient care.
- `data/manifest.json` lists public files, record counts and SHA-256 checksums.
