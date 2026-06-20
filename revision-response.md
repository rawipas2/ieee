# Revision Response — Paper ID 66
---

## Summary Table (Comment → Location of Change)

| # | Reviewer / Comment | Section Changed | Page (PDF) |
|---|--------------------|-----------------|:----------:|
| 1 | R5 — Table II notation/layout (`‡` misread as `+`, Acc/DR confusion) | Table II caption + column separators | **5** |
| 2 | R5 — Model-Specific main effect skewed toward NB only | VI-C Main Effects | **4** |
| 3 | R5 / R1 — SVM collapse unresolved (no α/C diagnosis or Platt scaling attempted) | VI-F SVM | **4–5** |
| 4 | R1-S2 / R4-Q4 — Why does Focal Loss affect MaxEnt more than other models? | VI-C Interaction | **4** |
| 5 | R4-Q4 — How can Focal Loss apply to a non-neural model (MaxEnt)? | III-C Focal Loss | **2** |
| 6 | R1-S1 / R4-W2 / R4-Q1 — No significance tests / multi-seed runs / std dev | VIII Threats | **6** |
| 7 | R4-Q2 / R4-W2 — Sentence-level leakage across splits | VIII Threats | **6** |
| 8 | R4-Q3 — How was the threshold chosen? Was it tuned on validation only? | V-C Threshold Selection | **3** |
| 9 | R4-Q5 — Request for code / scripts / vocabulary settings | Reproducibility | **6** |
| 10 | R1-S3 — Add lightweight adaptation references + cite IEEE 11050702 | II-D (new subsection) | **2** |
| — | Offset added content to hold page count at 6 | I Introduction (tightened) | **1** |

---

## Detailed Responses

### Reviewer #5

#### [1] Table II — notation/layout (Minor, "please strictly verify")
> *"...numbers appended with a plus sign (84.30+, 82.59+, 95.99+) ... seem to correspond to the Depression Recall entries rather than Accuracy, or there is a layout shift ... verify the layout alignments of Table II."*

**Why reviewers were confused:** The symbol ‡ (= best depression recall) was read as a `+` sign, and within the compressed table it was not visually clear which sub-column was Acc and which was DR.

**Change — Table II caption and column layout (page 5):**
- Expanded the caption to clarify: *"Within every condition, the **left** sub-column is Accuracy (Acc) and the **right** sub-column is Depression Recall (DR) ... the symbol ‡ **(not a plus sign)** marks the best depression recall per row."*
- Added vertical rules between each condition pair so each `Acc | DR` pair is visually grouped (directly resolves the "layout shift" concern).

> All numbers in the table are unchanged — 84.30 / 82.59 / 95.99 **were already correct** (they are Depression Recall values in the Shared+Focal column, exactly as the reviewer suspected). The issue was readability, not the values themselves.

#### [2] Model-Specific main effect skewed toward Naive Bayes
> *"...only Naive Bayes actually receives a structurally distinct representation ... the claimed 'Model-Specific' main effect is heavily skewed and dominated solely by the Naive Bayes model family."*

**Change — Section VI-C, page 4:** Added a sentence that explicitly acknowledges this as a single-model effect:
> *"The reported preprocessing 'main effect' therefore reduces to a single-model (Naive Bayes) effect and should not be read as a general advantage of model-specific routing: under both Factor A levels the remaining five models consume identical TF–IDF arrays, so their contribution to the contrast is zero by construction."*

(Consistent with statements already in the Abstract, Conclusion item (3), and the Threats "Partial ablation scope" note that the benefit is NB-specific.)

#### [3] SVM collapse — should diagnose α/C or apply inline Platt scaling rather than freezing
> *"...Instead of diagnosing the optimal regularization hyperparameter (α or C) or implementing an inline Platt calibration ... the authors froze the SVM ... This leaves a significant chunk of the technical framework broken."* (R5)
> *"...does not include actual calibration experiments such as Platt scaling or threshold optimization comparisons."* (R1)

**Change — Section VI-F, pages 4–5:** The paragraph was rewritten to provide a causal diagnosis and concrete remedies using existing numbers (AUC 0.7837):
> *"...an AUC–ROC of 0.7837 lies far above chance (0.50), so the decision function still **ranks** instances correctly; the collapse is a pure threshold/calibration artifact—the chi-squared+L2 rescaling shifts the score distribution so the default 0.5 cut falls below every score—rather than a loss of discriminative information. Two standard remedies follow directly: (i) tuning the SGDClassifier regularization strength (α) ... and (ii) inline Platt calibration or validation-set threshold tuning (Eq. 2)."*

> See [Limitations](#limitations-comments-addressed-through-analytical-explanation-not-new-experiments) — this comment is addressed by **diagnosing the root cause and proposing targeted remedies**, with re-calibration runs noted as future work. No new experiments were run.

---

### Reviewer #1

#### [4] Why does Focal Loss affect MaxEnt more than other models? (R1-S2 and R4-Q4 "why")
**Change — Section VI-C Interaction, page 4:** Added a mechanistic explanation:
> *"We attribute MaxEnt's outsized sensitivity to its being a single linear model with one convex optimum: down-weighting easy majority (non-depression) examples shifts its lone global decision boundary wholesale toward the minority class, whereas the over-parameterized neural networks absorb the same reweighting within redundant capacity and move their operating point far less."*

#### [10] Add lightweight adaptation / prompt-based optimization references + cite IEEE 11050702 (R1-S3)
**Change — new subsection II-D "Lightweight Adaptation under Constrained Learning", page 2:**
> *"...a complementary line of work studies lightweight adaptation and prompt-/optimization-based strategies that improve models under constrained learning settings without heavy retraining[footnote]. Our emphasis on shared, low-cost feature pipelines and a drop-in loss function is aligned with this resource-constrained perspective..."*
>
> Cited via footnote: `\url{https://ieeexplore.ieee.org/abstract/document/11050702}`

---

### Reviewer #4

#### [5] How can Focal Loss apply to a non-neural model (MaxEnt)? (R4-Q4 "how")
**Change — Section III-C Focal Loss, page 2:**
- Changed *"For neural models"* → *"For **all gradient-trained models—the neural networks and Maximum Entropy (logistic regression)**—we consider focal loss..."*
- Added *"Because the objective is optimized by gradient descent, the same substitution applies unchanged to logistic-regression MaxEnt; analytic learners such as Multinomial Naive Bayes have no loss term to replace and are therefore invariant to this factor."*

> This clarifies that MaxEnt is trained via gradient descent and therefore accepts the focal objective through the same optimizer as the neural models, while NB (an analytic learner) is unaffected — consistent with the table showing NB results invariant across BCE/Focal conditions.

#### [6] No significance tests / multi-seed runs / standard deviation (R1-S1, R4-W2, R4-Q1)
**Change — Section VIII Threats, page 6:** Added new threat "No multi-seed variance or significance tests":
> *"...we report single-run point estimates without standard deviations or hypothesis tests, so small gains (e.g., the +0.37 pp preprocessing effect) should be read as suggestive rather than significant. The convex/analytic learners (Naive Bayes, Maximum Entropy) are effectively seed-insensitive, so seed variance is confined to the stochastic neural models; characterizing it with multi-seed runs and a paired test (McNemar's test or bootstrap confidence intervals) is left to future work."*

#### [7] Sentence-level leakage across train/test splits (R4-Q2, R4-W2)
**Change — Section VIII Threats, page 6:** Added new threat "Possible sentence-level leakage":
> *"...to preserve direct comparability we reuse the original published sentence-level splits, so sentences from the same blog post or author may fall in both train and test, which can inflate absolute scores; post- or author-level splitting is recommended for future benchmarking."*

#### [8] How was the threshold chosen, and was it tuned on validation only? (R4-Q3)
**Change — Section V-C Decision Threshold Selection, page 3:**
> *"All thresholds are tuned **exclusively** on the validation split via Eq. 2 and then applied unchanged to the held-out test set; results reported at the default operating point use τ=0.5. **Test-set labels are never used for tuning.**"*

#### [9] Request for code / preprocessing scripts / exact vocabulary settings (R4-Q5)
**Change — Reproducibility, page 6:**
> *"To support exact reproduction we will release the preprocessing and training scripts together with the frozen vocabulary settings used throughout: a TF–IDF/count vocabulary of 5,000 features fit on the training split only, Multinomial NB smoothing α=0.5, and focal-loss parameters α=0.25, γ=2."*

---

## Page Budget Control (held at 6 pages)

Content added in items 1–10 is offset by tightening the Introduction without loss of substance:

| Location | Change |
|----------|--------|
| Introduction, paragraph 1 | Removed redundant phrasing ("major public-health concern affecting...", "before a formal consultation takes place", etc.) |
| Introduction, paragraph 2 | Merged sentences on Thai linguistic features and class imbalance into a shorter form |

**Result:** Compiled page count before revision = 6; after revision = 6 (identical). No new overfull boxes introduced. (The two pre-existing overfull boxes in Table I and Table V were present before the revision and are unchanged.)

---

## Limitations: Comments Addressed Through Analytical Explanation (Not New Experiments)

The following comments are addressed through **analysis, explanation, or framing** rather than additional experiments. Full empirical closure would require the actions listed in the right column and is deferred to future work:

| Comment | Current status | What would fully close it |
|---------|----------------|---------------------------|
| SVM Platt/threshold (R1, R5) | Root cause diagnosed + remedies proposed + flagged as future work (Section VI-F, p. 4–5) | Run SVM with model-specific preprocessing + Platt calibration / tune α + threshold; report new numbers |
| Significance tests / multi-seed (R1, R4) | Acknowledged in Threats + deterministic models identified (Section VIII, p. 6) | Run multiple seeds; report mean±std + McNemar test / bootstrap CI |
| Sentence-level leakage (R4-Q2) | Acknowledged + post/author-level splitting recommended (Section VIII, p. 6) | Re-split at post/author level; report comparison results |
| Modest novelty (R1, R4, R5) | Not changed — inherent to the empirical-study framing | (Policy decision) Emphasize diagnostic/empirical contribution in the rebuttal |

Comments fully closed by textual revision: **[1] Table II, [2] main-effect skew, [4]/[5] Focal+MaxEnt, [8] threshold protocol, [9] reproducibility settings, [10] related work** — these concern clarity, explanation, or citations and require no new experimental results.
