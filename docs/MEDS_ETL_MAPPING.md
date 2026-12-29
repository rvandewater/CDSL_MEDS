# CDSL v1.0.0 to MEDS mapping

This ETL uses the CDSL files in a directory containing `patient_01.csv`. It does not
read, download, or represent files from `IMAGES/`.

## Identity and time

`patient_id` is the CDSL admission identifier and is the MEDS `subject_id`. CDSL documents
one admission per identifier, so it is also retained as `inpatient_stay_id` where the
source has an admission-level event. Dates are deidentified but preserve within-patient
chronology; direct source datetimes are emitted as supplied. An event for which the source gives
only a date is placed at 23:59:59 of that day, when it is surely known: the medication starts and
ends, laboratory results with `time_lab` 00:00:00 (the release gives the time "only for
emergency"), and the hospital discharge with every event placed at it, `MEDS_DEATH` included. The
hospital admission, also a date only, stays at 00:00 of its day.

The diagnosis, procedure, and neoplasm tables provide no event timestamp. Their codes are
the stay's coded diagnoses, final when the stay ends, so their events are placed at the
stay's hospital discharge: the end of `patient_01.discharge_date`, joined on `patient_id` (an
aggregated `max` join, so a repeated `patient_id` in `patient_01` cannot duplicate rows).
This is how MIMIC-IV and SICdb time coded diagnoses, and it keeps them out of the history
of predictions made during the stay. A stay without a discharge date produces no events
from these tables; MEDS-Extract logs the number of dropped rows per event. Earlier
versions used the fixed time `1970-01-01 00:00:00`.

## Tables

| Source                          | MEDS events                                                                                                                                                         | Time                                                          | Notes                                                                                                                                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `patient_01.csv`                | Hospital/ICU/ED visits, demographics, inpatient and ED diagnoses, mechanical ventilation, first/last ED vital measurements, `MEDS_DEATH` for a discharge to `Death` | Documented admission, discharge, ICU, ED, or measurement time | Missing times drop their event.                                                                                                                                                                           |
| `diagnosis_er_02.csv`           | ICD-10 diagnosis slots and ICD-10-PCS procedure slots                                                                                                               | 23:59:59 of `patient_01.discharge_date` (hospital discharge)  | Every populated wide slot is emitted; a stay without a discharge date drops its rows.                                                                                                                     |
| `diagnosis_hosp_03.csv`         | ICD-10 diagnosis slots, ICD-10-PCS procedure slots, ICD-O-3 neoplasm slots                                                                                          | 23:59:59 of `patient_01.discharge_date` (hospital discharge)  | Every populated wide slot is emitted; a stay without a discharge date drops its rows; POA flags have no MEDS mapping.                                                                                     |
| `vital_signs_04.csv`            | Systolic/diastolic pressure, temperature, heart rate, oxygen saturation, glucose                                                                                    | `constants_ing_date` + `constants_ing_time`                   | `vital_sign_id` prevents loss of repeated identical measurements. Values, including zero, are retained because the release documentation does not define a missing-value sentinel. No units are asserted. |
| `medication_05.csv`             | Medication start and end                                                                                                                                            | `drug_start_date`, `drug_end_date`, at 23:59:59 of the day    | `medication_id` preserves source-row identity. Code preserves ATC5 and ATC7 identifiers; commercial name is text. `daily_avrg_dose` is the end's value, without an invented unit.                         |
| `atc7.csv`                      | Medication code metadata                                                                                                                                            | N/A                                                           | Supplies the ATC7 description of `MEDICATION` and `MEDICATION_END` codes.                                                                                                                                 |
| `icd10_codes_dict.txt`          | Diagnosis code metadata                                                                                                                                             | N/A                                                           | ICD-10-CM long titles for `DIAGNOSIS//ICD//10CM` codes, read after the pipeline (see the README's Code metadata section).                                                                                 |
| `lab_06.csv`                    | Laboratory results                                                                                                                                                  | `lab_date` + `time_lab`; 23:59:59 if that is 00:00:00         | `lab_id` prevents de-duplication of otherwise equal results. Code includes source item and unit (or `UNK`); numeric and textual results plus reference range are retained.                                |
| `CDSL-1.0.0-dicom-metadata.csv` | Imaging metadata events                                                                                                                                             | `StudyDate` + `StudyTime`                                     | Preserves study/image identifiers and supplied modality metadata; it does not require image files.                                                                                                        |

## Input preparation and validation

`atc7.csv`, `medication_05.csv`, and `vital_signs_04.csv` contain Latin-1 bytes. The
config declares their codec in `etl.encoding`, and MEDS-Extract decodes them without
modifying the downloaded files.

Validate both the configuration and emitted artifacts:

```bash
uv run pytest
uv run meds-extract-run spec=CDSL output_dir=cdsl_meds \
	do_download=false input_dir=raw_cdsl/raw_cdsl
```

A successful run produces `cdsl_meds/data/**/*.parquet` and
`cdsl_meds/metadata/{dataset.json,codes.parquet,subject_splits.parquet}`.
