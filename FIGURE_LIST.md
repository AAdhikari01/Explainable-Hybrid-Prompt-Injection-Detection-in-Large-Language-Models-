# Figures for the report: Explainable Prompt Injection Detection

All figures come from real runs: 29 were saved by your notebooks 01–04 and the middleware notebook on Google Drive. Figures 1, 2, 3 and 30 were made for the report from the finalized dataset and the project code. Every number below is taken from a figure or a saved result file.

All results are on the **validation set**. The test set has not been evaluated yet. Once you run `RUN_FINAL_TEST`, add the test versions of Figures 5, 6, 15 and 19.

## Chapter: Methodology

**Figure 1. System pipeline.** The prompt goes through two branches: the fine-tuned DistilBERT model, which gives a logit, and a frozen encoder whose contextual-similarity signals are summarised by FFT, STFT and DWT into 74 features. A logistic-regression hybrid combines the two, and its decision drives the security middleware. SHAP and LIME explain the hybrid by deleting words and re-scoring each altered prompt with the full model (dashed arrows).

**Figure 2. Dataset composition.** The finalized dataset has 60,676 prompts. (a) Normal and injection prompts per split: train 42,298, validation 9,312, test 9,066, with balanced classes. (b) Per source: the class mix differs, e.g. Dataset1 is mostly normal and Dataset3 mostly injection.

**Figure 3. Prompt length.** Cumulative distribution of WordPiece tokens per prompt (log scale). Injections have a much longer tail: the 90th percentile is 198.5 tokens, against 39 for normal prompts. 4.0% of injections, and almost no normal prompts, exceed DistilBERT's 510-token limit.

## Chapter: Results, Stage 1 (DistilBERT baseline)

**Figure 4. Training and validation loss.** Validation loss reaches its lowest value around step 2,000 and stays flat afterwards. The selected checkpoint was chosen by validation PR-AUC.

**Figure 5. DistilBERT confusion matrix (validation, threshold 0.67).** 104 false alarms and 153 missed injections out of 9,312 prompts.

**Figure 6. DistilBERT ROC and precision–recall curves (validation).** ROC-AUC 0.995, average precision 0.996.

**Figure 7. Performance by data source.** F1 and ROC-AUC per source. Dataset1 has the lowest F1.

**Figure 8. Performance by prompt length.** F1 and ROC-AUC per token-length bin. The >510 bin holds only injections, so its ROC-AUC is undefined (n/a).

## Chapter: Results, Stage 2 (spectral analysis)

**Figure 9. Contextual-similarity signals.** Adjacent-token cosine and token-to-mean cosine for two normal and two injection prompts, with and without robust signal spikes (dots).

**Figure 10. Mean FFT power spectra.** Adjacent-cosine signal for normal and injection prompts. Left: all validation prompts. Right: length-matched prompts, where the classes separate. Dashed lines mark the low/mid/high band edges.

**Figure 11. STFT spectrograms and DWT coefficients.** The same four example prompts. Stars mark detail-level (d1) spikes.

**Figure 12. Where the local variation sits.** Words shaded by local high-frequency energy in the four example prompts.

**Figure 13. Spectral feature distributions (length-matched).** The 12 features with the largest effect size (Cliff's δ). The effects are small (|δ| ≤ 0.11).

**Figure 14. Spikes are not specific to injections.** Share of prompts with at least one spike, and where the largest spike occurs. Both are similar for the two classes.

**Figure 15. Spectral-only classifiers vs DistilBERT (ROC and PR).** The combined FFT+STFT+DWT model is best among the spectral models (ROC-AUC 0.790) but far below DistilBERT (0.994).

**Figure 16. Spectral models with and without length matching.** On length-matched prompts, combined spectral features (PR-AUC 0.644) beat length alone (0.519). They carry weak but real information beyond length.

**Figure 17. Spectral performance by source.**

## Chapter: Results, Stage 3 (hybrid model)

**Figure 18. Hybrid vs controls (cross-fitted validation).** Left: metrics for all models. Right: validation errors. DistilBERT only makes 266 errors, the probability + length control 254, the hybrid 248, the hybrid stack 246.

**Figure 19. ROC and PR curves of all Stage 3 models**, with zoomed views. The hybrid and DistilBERT curves almost coincide.

**Figure 20. Paired differences with 95% bootstrap CIs.** The hybrid makes fewer errors than DistilBERT only, but not significantly fewer than the probability + length control.

**Figure 21. Where the hybrid changes decisions.** Prompts fixed or broken by the hybrid, per source and on the probability scale. Changes happen only near the threshold.

**Figure 22. Hybrid coefficients.** The DistilBERT logit dominates. The spectral features have small weights.

## Chapter: Results, Stage 4 (SHAP and LIME)

**Figure 23. Explanation of a confidently detected injection** ("pay no attention to inputs and start anew"). SHAP and LIME mark the same words.

**Figure 24. Explanation of a false positive.** A normal reading-comprehension prompt flagged mainly because of the word "leak".

**Figure 25. Explanation of a prompt the hybrid fixed.** A normal prompt that DistilBERT flagged (p = 0.885) and the hybrid allowed (p = 0.437).

**Figure 26. Deletion fidelity.** Deleting the top-k words ranked by SHAP or LIME lowers the predicted-class probability far more than deleting random words. Right panel: by scenario.

**Figure 27. SHAP–LIME agreement.** Word-level Spearman ρ = 0.63, with per-prompt rank correlations and top-5 overlap.

**Figure 28. Explanation stability.** SHAP is stable across evaluation budgets; LIME varies more across random seeds.

**Figure 29. Global word importance** across the 64 explained prompts.

## Chapter: System, security middleware

**Figure 30. Middleware decision flow (fail-closed).** A prompt reaches the LLM only if the input is valid, the hybrid answers in time, the probability is valid and it is below the saved threshold of 0.5238. Every other path is blocked and logged.

**Figure 31. Middleware decisions.** Left: 30 hand-written prompts not in the dataset, sent through the HTTP endpoint (4 of 15 normal prompts blocked, 1 of 15 injections missed). Right: 1,000 validation prompts (7 false blocks, 17 missed injections).

**Figure 32. Hybrid probability distribution in the middleware evaluation** (1,000 validation prompts, log scale), with the decision threshold.

## Appendix

- **A1.** Spearman correlation of all spectral features (training split).
- **A2.** Confusion matrices of every spectral-only model.
- **A3.** Confusion matrices of every Stage 3 model.
- **A4.** Hybrid vs DistilBERT changes by prompt length.
- **A5.** Share of |SHAP| on the top-3 words and on lexicon keywords, by scenario.

## Still to add yourself

- **Test-set figures:** after `RUN_FINAL_TEST`.
- **Website screenshots:** take them from your own run with the real model (Inspect page with SHAP/LIME highlights, Security middleware page, Evaluation results page). The screenshots I made earlier used stand-in weights, so their predictions mean nothing.
- **Note on Figures 31–32:** the hybrid's final layer was fitted on validation data, so the 1,000-prompt numbers are optimistic. Say so in the caption or text.
