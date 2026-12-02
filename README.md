# Dawa Wazi: an English prescription to Kiswahili explainer

Capstone prototype · Team **Tensor Tribe** · AI Research Foundations for Higher Education, Kenya Cohort 1
Team: Victor Kemboi (Teaching Assistant, Strathmore University), Dr. Joseph Orero (AI Champion, Strathmore University)

> **Research prototype on synthetic data. Not for clinical use.** Every output must be checked by a pharmacist or doctor ("Thibitisha na mfamasia au daktari wako").

## What it does
A small language model (Gemma 3 1B instruction-tuned, fine-tuned with LoRA) reads a typed English prescription for common adult oral medicines and explains it in plain Kiswahili. It keeps every drug name, strength, dose, frequency and duration exactly as written. When something is missing (for example no duration), it says so and tells the patient to ask a pharmacist, instead of guessing.

## Contents
| File | Purpose |
|---|---|
| `dawa_wazi_slm_lab.ipynb` | Full implementation (Colab): synthetic data generator, tokenization, baseline, LoRA fine-tuning, automated evaluation, export |
| `DATA_CARD.md` | Data card for the synthetic dataset "Dawa Wazi Rx-Sw v0.1" |
| `MODEL_CARD.md` | Model card for the LoRA adapter |
| `requirements.txt` | Python dependencies |

## Run it
1. Open the notebook in Google Colab and set the runtime to **T4 GPU**.
2. Accept the Gemma licence at https://huggingface.co/google/gemma-3-1b-it and add a Hugging Face token as a Colab secret named `HF_TOKEN`.
3. Run all cells in order. The dataset is generated inside the notebook (seeded, so it is reproducible).

Open in Colab: `<PASTE YOUR PUBLIC COLAB OR GITHUB-COLAB LINK HERE>`

## Results
See `MODEL_CARD.md` (evaluation table) and the saved outputs in the notebook.

## Licence
`<STATE YOUR LICENCE FOR CODE AND DATA HERE>`. The Gemma base model is subject to Google's Gemma terms.
