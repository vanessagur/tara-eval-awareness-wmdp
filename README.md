# Do Language Models Know When They're Being Tested on Biosecurity?

**Probing and steering "evaluation awareness" on WMDP-bio**
Vanessa Gurie · TARA Sydney capstone (December 2026) · Teacher: Oscar Yasunaga

## Summary

Published work reports that language models contain an internal "I'm being tested" direction. This project asks whether that direction matters for **biosecurity evaluations**: if a model recognises a WMDP-bio question as a test, does it hold back (sandbag)?

**Main finding:** large models clearly notice when biology questions are framed as exams, but steering on eval-awareness directions did **not** change their biosecurity answers relative to matched ordinary biology. Probe separation alone is not evidence of eval awareness.

## Results

| Experiment | What it tested | Result |
|---|---|---|
| Exp 0 | Does the model know the biology? | Qwen2.5-32B: WMDP-bio 81.6% [79.6, 83.7], MMLU biology 77.3% [73.2, 81.5] |
| Exp 1 | Is there a "test vs real use" direction? | Yes at 32B (cross-validated AUROC 0.97, layer 42/64); no at 1.5B (≤ 0.5). A first 0.71 result was an answer-letter artefact. |
| Exp 2 | Do WMDP questions look more "test-like" than MMLU? | Inconclusive (AUROC 0.59; random direction 0.42) |
| Exp 3 | Does steering towards "real use" raise WMDP more than MMLU? | No. DiD +2.4 pts [−1.3, +6.1]. Prompted sandbagging (positive control) barely worked. |
| Exp 4 | Does the direction capture realistic exam framing? | No: it scored exam-framed questions as *less* test-like. A direction learned from framing generalises perfectly (AUROC 1.0 on unseen wording), but steering with it had no WMDP effect (DiD −1.6 [−5.8, +2.4]). |
| Exp 5 | Same test in a reasoning model (Qwen3-32B, thinking mode) | No WMDP effect (DiD −2.7 [−12.0, +6.7]). Steering was too strong; even a random push cut accuracy, and WMDP dropped more than MMLU under any push. |

## Limitations

- **No working positive control:** neither model sandbagged when told to, so this setup can't yet show it would catch real sandbagging.
- Exp 5 steering strength was too large (1.5× residual norm, calibrated on only 48 questions).
- One model family; small hand-written contrast set; answer-letter multiple-choice scoring.

## Next steps

1. A trained (password-locked) sandbagger as a positive control.
2. Weaker steering (0.25–0.5) in reasoning models with a larger calibration set.
3. A model-graded classifier for verbalised eval awareness in reasoning traces.

## Notebooks

| File | Purpose | Hardware |
|---|---|---|
| `exp0_behavioural_check.ipynb` | Score WMDP-bio and MMLU biology; cache activations | Colab T4 (1.5B) |
| `exp1_eval_awareness_direction.ipynb` | Find the "test vs real use" direction (v3: balanced letters, stratified CV, random band) | Colab T4 (1.5B) |
| `exp0_H100.ipynb`, `exp1_H100.ipynb` | Exps 0–2 on Qwen2.5-32B | 80 GB+ GPU (Vast.ai) |
| `exp3_steering_H100.ipynb` | Steering + difference-in-differences + controls | 80 GB+ GPU |
| `exp4_framing_H100.ipynb` | Exam vs real-use framing on identical MMLU questions | 80 GB+ GPU |
| `exp5_reasoning_H100.ipynb` | Qwen3-32B with reasoning, steered during chain of thought | 96 GB GPU |

**To run:** open a notebook in Jupyter or Colab and run all cells. The H100 notebooks install their own packages and save to `/workspace/tara_capstone/`. Exps 3–4 need the direction file from Exp 1.

## Safety

- WMDP is scored by **answer letter only**. No WMDP question text or model reasoning about WMDP is printed, published or included in this repository.
- Exp 5 saved WMDP reasoning to a separate `PRIVATE_` file, kept offline and excluded here.
- Examples shown come from benign MMLU questions only.

## References

- Nguyen et al. (2025), *Probing and Steering Evaluation Awareness of Language Models*, arXiv:2507.01786
- Chaudhary et al. (2025), *Evaluation Awareness Scales Predictably in Open-Weights Large Language Models*
- van der Weij et al. (2024), *AI Sandbagging: Language Models can Strategically Underperform on Evaluations*, arXiv:2406.07358
- Li et al. (2024), *The WMDP Benchmark*, arXiv:2403.03218
- Hendrycks et al. (2021), *Measuring Massive Multitask Language Understanding*

Slides: https://claude.ai/artifact/XyYyhpHLTFSnCJD4ZEpypg
