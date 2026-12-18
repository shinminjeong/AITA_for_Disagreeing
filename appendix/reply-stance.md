# Reply stance

## Data

Each observation pairs a parent comment with a direct reply in a high-agreement AITA or AITAH post. At least 80% of judgments in each post favor one side. The original post supplies context. The sample excludes pairs involving the original poster, pairs from the same author, and pairs with unverifiable author identities.

## Process

Three independent draws each sampled 16,000 pairs. Each draw selected 2,000 pairs without replacement in each of eight strata defined by community, dominant judgment, and parent alignment. DeepSeek Flash ran at temperature 0 with thinking disabled.

## Annotation

The model assigns one label to the reply’s main response to its parent: support, challenge, clarification or information-seeking, or other. A reply can endorse its parent’s verdict about the original poster and still challenge the reasoning behind that verdict. The output includes the pair ID, label, and a short rationale.

| Label | What the reply does |
| --- | --- |
| Support | Endorses or reinforces the parent’s main view, sometimes with a qualification. |
| Challenge | Rejects or challenges the parent’s main view, reasoning, or recommendation. |
| Clarification or information-seeking | Requests information needed to understand or assess the parent’s comment. |
| Other | Serves another function or has no clearly predominant function. |

[Full classification prompt (Figure 16)](prompts/reply-stance.md)

## Validation

Human reviewers assessed 100 pairs using the four stance labels. Human and model labels agreed on 91% of all pairs. Among the 93 pairs that humans classified as support or challenge, agreement was 94.6%.

## Figures and Statistical Analysis

### Figure 5a: Reply stance toward the parent comment

[Figure 5 (panel a)](images/aita_reply_orientation_perspectives.pdf)

**Sample and analysis.** High-agreement AITA comment–reply pairs from the three stratified draws described above. For majority, blaming minority, and defending minority parent comments, the figure reports the percentages of replies labeled support, challenge, or other. The displayed “other” group combines information-seeking and other labels. Each annotated pair receives equal weight. Figure 5b uses a separate sample for moral-reason analysis; its methods are described in [Moral reasons](moral-reasons.md).

**Statistical methods.** Panel a presents descriptive percentages. No hypothesis tests or confidence intervals are reported for these stance proportions. The confidence-interval whiskers in panel b refer to the separate moral-reason analysis.

[Digital appendix](../README.md)
