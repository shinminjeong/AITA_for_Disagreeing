# Expressed certainty

## Data

The high- and low-agreement samples include 935 AITA posts (659 high, 276 low) and 489 AITAH posts (291 high, 198 low). They yield 508,862 valid YA/NA certainty records in AITA and 321,425 in AITAH. Each annotation pairs a top-level verdict comment with its original post. High agreement means at least 80% of judgments favor one side. In low-agreement posts, each side accounts for 40–60% of judgments.

The certainty export preserves the original high/low membership and band assignments. Supplementary draws use seed 0 and exclude previously annotated posts within each community and agreement band.

## Process

Four authors experienced in annotation and AITA discourse independently scored 200 comments. Their majority-vote labels served as the reference for comparing model and prompt configurations. Ten repeated stratified 50:50 development/test splits preserved the distribution of certainty labels. The selected DeepSeek v4 Flash configuration used 14 few-shot examples without chain-of-thought prompting. Large-scale annotation used v4 Flash for the original batch and V4.1 Flash for later additions, with the same prompt and rubric. The version labels identify the batches but do not pin immutable model backends. The default annotation temperature was 0.

## Annotation

The model returns a score and rationale for the certainty expressed in the comment. The scale ranges from 1 (very uncertain, with no resolved judgment) to 4 (very certain, with a single confidently expressed judgment). It applies to both blaming and defending verdicts.

| Score | Interpretation |
| --- | --- |
| 1 · Very uncertain | The commenter cannot settle on a judgment. |
| 2 · Somewhat uncertain | The commenter leans toward one judgment but considers another plausible. |
| 3 · Somewhat certain | The commenter justifies one judgment in a mild or qualified tone. |
| 4 · Very certain | The commenter chooses one judgment and expresses it confidently or emphatically. |

[Full prompt and examples (Figure 15)](prompts/certainty.md)

## Validation

Agreement among the four authors was Krippendorff’s α = .69. Agreement between individual authors and the majority vote ranged from α = .75 to .85. Across the ten test splits, the selected model’s mean agreement with the majority vote was α = .811 (SD .042), and its mean Spearman correlation was ρ = .825 (SD .034).


## Figures and Statistical Analysis

### Figure 6: Certainty across discussion stages in AITA

![Figure 6: AITA certainty across discussion stages](images/fig3_certainty.png)

**Sample and analysis.** High-agreement AITA posts. First-day comments in each post are divided into ten chronological stages. We average certainty within each post and stage, then average across posts with equal post weight. Separate post fixed-effects regressions estimate trends for majority, blaming minority, and defending minority comments. Each group includes only posts with valid certainty annotations in all ten stages; the posts contributing to each group can differ.

**Statistical methods.** The stage-level bands are pointwise 95% confidence intervals from 2,000 whole-post sequence bootstrap resamples. The slope whiskers are 95% percentile intervals from 20,000 whole-post resamples. Two-sided slope tests use post-cluster standard errors with degrees of freedom equal to the number of posts minus one. Holm correction covers the six slopes across AITA and AITAH. The displayed confidence intervals are unadjusted. These tests assess each group's trend, not differences between groups.

### Appendix Figure 12: Certainty across discussion stages in AITAH

![Appendix Figure 12: AITAH certainty across discussion stages](images/aitah_certainty_progress_post_fe.png)

**Sample and analysis.** High-agreement AITAH posts, using the same first-day, ten-stage, equal-post-weight analysis as Figure 6. The defending minority trend is based on eight posts.

**Statistical methods.** Stage-level 95% confidence intervals use 2,000 whole-post sequence resamples. Slope 95% confidence intervals use 20,000 whole-post resamples. Two-sided post-cluster slope tests are included in the same six-test Holm correction as Figure 6; no AITAH slope survives that correction.

### Supplementary Figure 20: Full-period certainty distributions

![Supplementary Figure 20: Full-period certainty distributions](images/certainty_distribution_low_high_full_period.png)

**Sample and analysis.** Certainty-annotated minority comments from high- and low-agreement AITA and AITAH posts, across the full discussion period. Posts without eligible annotated minority comments are excluded. The figure compares post-equal certainty distributions and the difference in the proportion of score-4 comments between blaming and defending minorities.

**Statistical methods.** The difference estimates have 95% percentile confidence intervals from 10,000 independent whole-post bootstrap resamples within each community, agreement band, and judgment direction. These are descriptive contrasts; no interaction test is reported.

[Digital appendix](../README.md)

