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

[Digital appendix](../README.md)

## Results and Statistical Analysis

### Figure 6: Certainty across discussion stages in AITA

[View Figure 6](../figures/fig3_certainty.pdf)

This figure shows mean expressed certainty across ten stages of the first-day discussion. Stage-level confidence intervals use 2,000 whole-post resamples; post fixed-effects trend intervals use 20,000 whole-post resamples.
