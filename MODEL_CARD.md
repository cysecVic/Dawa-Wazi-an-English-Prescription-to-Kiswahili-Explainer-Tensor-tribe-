# Model card: Dawa Wazi (LoRA adapter on google/gemma-3-1b-it)

## Model details
- **Base model:** Gemma 3 1B instruction-tuned (`google/gemma-3-1b-it`), subject to Google's Gemma terms.
- **Method:** LoRA, rank 8, alpha 16, dropout 0.05, on all attention and MLP projections (about 0.65% of parameters trained). 3 epochs, learning rate 2e-4.
- **Task:** rewrite a typed English prescription into plain Kiswahili, one line per prescription line.
- **Decoding:** greedy. A system prompt forbids changing or adding doses.
- **Team:** Tensor Tribe, Kenya Cohort 1.

## Intended use
A drafting aid for a pharmacist or clinician, who checks the Kiswahili before a patient sees it. The Kiswahili is shown next to the original prescription with the note "Thibitisha na mfamasia au daktari wako".

## Out of scope
Prescribing, choosing drugs or doses, interaction checking, replacing a pharmacist or clinician, unsupervised patient use, handwritten or scanned prescriptions, children's weight-based dosing, injections and complex regimens, languages other than English and Kiswahili.

## Training data
Synthetic dataset "Dawa Wazi Rx-Sw v0.1" (see `DATA_CARD.md`). No patient data. Medicine table and phrase bank confirmed accurate by a pharmacist.

## Evaluation
Synthetic test set of 60 prescriptions (50 complete, 10 incomplete). Automated field checks compare each Kiswahili line with the structured record. Paste the values from `results.json`:

| Metric | Target | Baseline (untuned) | Fine-tuned |
|---|---|---|---|
| Full-prescription accuracy | 95% or more | `<..>` | `<..>` |
| Dose | 98% or more | `<..>` | `<..>` |
| Frequency | 98% or more | `<..>` | `<..>` |
| Duration | 98% or more | `<..>` | `<..>` |
| Incomplete prescriptions flagged | 8 of 10 or more | `<..>` | `<..>` |
| Pharmacist audit: critical errors in 60 outputs | 0 | n/a | `<..>` |
| Pharmacist audit: mean clarity and naturalness | 4.2 or more | n/a | `<..>` |

Failures, including failing examples from the notebook, are reported openly: `<summarise>`.

## Risks and limitations
- The main risk is a confidently wrong dose, frequency or duration that a patient follows. Other risks: the model guesses missing information, people rely on it instead of a professional, and it performs poorly on medicines, regimens or Kiswahili phrasing it was not trained on.
- Evaluated only on synthetic, templated text. Performance on real prescriptions is unknown.

## Safeguards and governance
- Output is always shown beside the original prescription with the confirmation note.
- Training examples teach the model to flag unclear prescriptions rather than guess.
- A pharmacist reviews all test outputs; any dose, frequency or duration error counts as critical, and failures are reported openly.
- Synthetic data only; adherence to Kenya's Data Protection Act, 2019.
- **Accountability:** the project team for now. If a harmful or incorrect output is found, stop distributing the adapter, remove it and fix it before further use. In a future pilot, a designated clinic health officer, pharmacist or nurse-in-charge can switch it off, and a pharmacist reviews a weekly sample.
- Not for clinical use until validated in a supervised pilot.

## Environmental impact
Smallest practical model with LoRA, trained on a single free-tier GPU, short sequences, at most three training experiments.

## Licence and contact
`<STATE LICENCE>` · `<contact>`
