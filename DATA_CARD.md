# Data card: Dawa Wazi Rx-Sw v0.1

## Summary
Synthetic pairs of an English prescription (input) and a plain Kiswahili explanation (output), for training and testing a model that explains typed prescriptions for common adult oral medicines. **No real patient data or personal data were used.**

## Languages
English (input), Kiswahili (output).

## How the data were made
1. Each prescription line starts as a structured record: drug, form (tablet, capsule or syrup), strength, dose, frequency (OD, BD, TDS, QID or PRN), duration or daily maximum (for "as needed" medicines), timing (before or after food, at night) and whether to complete the course.
2. The records come from a table of 24 common adult oral medicines. The table and the Kiswahili phrase bank were **confirmed accurate by a pharmacist** (add reviewer name and date: `<...>`).
3. The English text is rendered with deliberate variation (for example `TDS` or "three times daily", "Take 1 tablet" or "1 tab").
4. The Kiswahili text is rendered from the same record with a fixed phrase bank, so it is the single correct answer and can be checked field by field.
5. **Incomplete prescriptions** are complete lines with one field removed (duration, frequency, dose or daily maximum). Their target states what is missing and refers the patient to a pharmacist or doctor.
6. A prescription has 1 to 3 lines, one drug per line. The generator is seeded, and all code is in the notebook.

## Size and splits
Fill in from the notebook output: train `<n>`, validation `<n>`, test `<n>` prescriptions. The test set has 60 prescriptions: 50 complete and 10 deliberately incomplete (3 missing duration, 2 missing frequency, 2 missing dose, 3 missing daily maximum).
Unique prescription lines were split into train, validation and test **before** prescriptions were composed, stratified by drug. A test line never appears in training; a check in the notebook enforces this. Test lines do share drugs with the training lines.

## Intended use
Training and evaluating research prototypes that explain prescriptions in Kiswahili, and teaching examples of dataset construction.

## Not intended for
Clinical use, prescribing, dose selection, interaction checking, or training systems that run on real patients without a supervised, pharmacist-validated pilot.

## Limitations and who is missing
- Templated language: models can score highly by learning the format. This does not show they will cope with real prescriptions.
- Out of scope: children and weight-based dosing, pregnancy, kidney-adjusted doses, injections, inhalers, creams, tapering or alternate-day regimens, brand names, medicines outside the table, handwritten or scanned prescriptions.
- Kiswahili follows one phrase bank; other varieties and phrasings are not covered.

## Privacy, ethics and legal
Synthetic only; no names or identifiers. The project follows Kenya's Data Protection Act, 2019 in its design. Any future use with real prescriptions needs ethics review and consent.

## Licence
`<STATE LICENCE>`

## Contact and maintenance
Team Tensor Tribe, `<contact email or repository issues page>`. Version 0.1.
