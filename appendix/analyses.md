# Reception and community comparisons

## How does reception vary with agreement?

High-agreement posts account for 78.2% of analyzed AITA posts. Among the analyzed AITA posts, 80.6% of high-agreement posts are NA-dominant. Post frequency and discussion volume are distinct: NA-dominant posts are more numerous, whereas the average retained judgment count per post is higher toward the YA end, particularly near unanimous YA judgments. This distribution does not establish a community-wide aversion to blame. The stories are supplied by the people whose conduct is being judged. Research on authors' dual roles as characters and narrators [Giorgi et al., 2023](https://doi.org/10.1609/icwsm.v17i1.22141), and on selective retelling and possible validation-seeking [Haworth et al., 2021](https://doi.org/10.1609/icwsm.v15i1.18133), provides context for the imbalance without identifying the motives of individual posters.

Appendix Figure 8 uses one-percentage-point bins of stored final YA share, including exact ties and the endpoint 1. Bars count posts; the line divides stored judgment totals by posts per bin. Both communities concentrate near the NA end, while judgment volume per post is higher toward the YA end.

**Additional reception summaries.** Figure 3 tests majority–minority mean contrasts separately under low and high agreement, and blaming–defending contrasts under high agreement, for each of the three measures. Tests use equal-weight post/group means with CR1 cluster-robust standard errors by post, retaining available groups and their within-post dependence. Two-sided asymptotic Wald tests receive Holm correction across all nine comparisons. Eight contrasts have adjusted p<.001; the blaming–defending score contrast does not (p=.057). These are mean contrasts, not tests of distributional differences, agreement interactions, or causal effects.

In high-agreement AITA posts, majority comments average 39.16 score points in NA-dominant posts and 41.17 in YA-dominant posts. The main figure pools these majority contexts, whereas blaming and defending separate the minority judgments by context. Contributing post sets need not coincide. For supplementary group-mean summaries, marginal 95% confidence intervals resample whole posts within each group (4,000 percentile-bootstrap replicates); these are not tests of between-group contrasts. This interval procedure is distinct from the box-plot distributions in Figure 3 and the 2,000-replicate agreement-gradient procedure below.

**Continuous agreement gradient.** Appendix Figure 9 uses 0.05-wide YA-share bins and post-equal reception means, with 2,000 post-bootstrap replicates (seed 20261008). Agreement strengthens toward either endpoint. Gaps are generally larger there, but asymmetry and near-balanced reversals preclude a uniformly monotonic interpretation. Intermediate-post summaries were retrieved on October 8, 2026; high/low summaries reuse the October 2 cache after post-metadata checks. Source hashes are retained with the scripts.

### Figure 8. Judgment distributions

[<img src="images/verdict_distributions_aita_aitah.png" alt="Judgment distributions" width="720">](images/verdict_distributions_aita_aitah.png)

Final YA share in AITA (left) and AITAH (right). Bars show post counts (left axes); red lines show mean judgment comments per post (right axes).

### Figure 9. Reception across agreement

[<img src="images/aita_reception_by_ya_share_post_equal.png" alt="Reception across agreement" width="720">](images/aita_reception_by_ya_share_post_equal.png)

AITA post-equal score, reply count, and maximum reply depth across final YA share. Blue/red: majority/minority; bands: pointwise 95% bootstrap CIs. Dark/light shading marks high/low agreement.

### Reception in AITAH

The AITAH analyses use the AITA definitions and post-equal aggregation. Appendix Figure 10 combines the agreement and directional comparisons, using a common high-agreement majority baseline across NA- and YA-dominant posts. Blaming and defending partition the high-agreement minority; absent minority cells are excluded, not zero. Boxes show interquartile ranges of post-level means, with median lines and whiskers extending to observed values within 1.5 interquartile ranges. Outlier points are hidden but retained in the means. Axis ranges are adjusted to AITAH and differ from Figure 3.

Significance indicators use the same post-cluster Wald procedure as Figure 3, with Holm correction across the nine AITAH contrasts separately. All high-agreement contrasts and the low-agreement score contrast have adjusted p<.001; low-agreement reply-count and depth contrasts are not significant (p=.708 and .121). These within-community tests do not test differences between communities.

**Agreement and reception.** AITAH also combines lower minority scores with greater engagement under high agreement (Appendix Figure 10). Majority and minority equal-post mean scores are 16.14 and -1.89, respectively; reply counts are 0.14 and 0.48; and maximum reply depths are 0.15 and 0.79. Under low agreement, the reply-count difference remains small (0.233 versus 0.237), with depths of 0.37 and 0.39. As in AITA, the high-agreement minority therefore occupies a distinctive combination of lower evaluation and greater conversational engagement.

**Blaming and defending dissent.** Blaming dissent in AITAH receives a lower mean score than defending dissent (-2.02 versus -0.25), more replies (0.50 versus 0.28), and greater maximum reply depth (0.81 versus 0.51) (Appendix Figure 10). The ratio of mean replies for blaming versus defending dissent is 1.77, compared with 1.83 in AITA. Both minority directions have negative equal-post mean scores in both communities. These results show a shared directional ordering alongside differences in recorded magnitudes.

Raw cross-community differences do not, by themselves, establish greater tolerance, stronger normative pressure, or an effect of AITA's official judgment rule. The comparisons retain their analysis-specific observation frames and may differ in audience, story composition, and exposure.

### Figure 10. AITAH reception

[<img src="images/aitah_reception_agreement_direction_boxes_horizontal.png" alt="AITAH reception" width="720">](images/aitah_reception_agreement_direction_boxes_horizontal.png)

AITAH reception by (a) agreement and alignment and (b) minority direction within high-agreement posts. Boxes show post-level means; diamonds mark group means. Brackets: `***` indicates *p* < .001.

## Does arrival time matter?

Reception profiles group judgment comments arriving in the first 24 hours into one-hour bins. Means are computed within each post, hour, and high-agreement alignment group; low-agreement comments are pooled within post and hour before averaging. Nonempty post means receive equal weight. Missing scores affect only score summaries, and comments with zero replies remain included. Contributing posts vary by hour and group. Bands show empirical percentiles of post means, not confidence intervals. Scores and reply counts use all recorded activity, including replies arriving after the first day; they are not measured at a common follow-up age. Archived sequence-based alternatives retain fixed post sets across ten equal-count stages and therefore differ in post selection as well as scale.

Appendix Figure 11 applies the first-day hourly analysis in Figure 4 to AITAH. Each hour gives equal weight to contributing post means; post sets vary by hour and group. Percentile bands describe post-mean distributions, not confidence intervals. Symmetric-log axes are linear within ±1 score point and ±0.01 replies; ranges are fitted separately for each community.

### Figure 11. Reception by arrival hour

[<img src="images/aitah_arrival_reception_symlog.png" alt="Reception by arrival hour" width="720">](images/aitah_arrival_reception_symlog.png)

AITAH reception by arrival hour. Lines and percentile bands summarize post-level averages on symmetric-log axes.

## How does expressed certainty change?

**Directional contrasts and sensitivity.** Supplementary Figure 20 compares full-period certainty distributions with equal post weights, excluding posts without certainty-annotated minority comments. Blaming-minus-defending contrasts use 10,000 independent whole-post resamples within each community, agreement band, and direction to obtain 95% percentile intervals. These describe the annotated samples, not population estimates or interaction tests; the high-agreement AITAH defending sample contains only 15 posts.

In high-agreement AITA, the certainty-4 gap is 8.0 percentage points (CI [3.9,12.2]), versus 1.2 under low agreement ([-1.6,4.1]). Restricting high-agreement AITA to `v4` yields 5.0 points ([-0.7,10.5]); annotation version and post composition are confounded. Holding the set of posts contributing during the first 18 hours and final judgment classifications fixed, adding later comments reduces the high-agreement mean-certainty gap by 0.019 in AITA and 0.034 in AITAH. This comparison does not identify effects of disclosure of the official judgment.

**Discussion stages and trends.** First-day judgments are ordered by timestamp, breaking ties by comment ID, and divided into ten approximately equal-count stages within each post. Each group retains posts with comments that have valid certainty annotations in every stage and weights posts equally; contributing posts need not match across groups. Pointwise intervals resample complete post sequences (2,000 replicates). This selection favors discussions in which the judgment group remains represented throughout.

The analysis is restricted to high-agreement posts. Separately for majority, blaming minority, and defending minority comments in each community, we regress stage-level mean certainty on discussion progress, with post fixed effects and equal post weights. Progress is scaled from zero at the first stage to one at the last, so the slope estimates the linear change from the first to the last stage using all ten stages. Intervals use 20,000 whole-post percentile resamples; two-sided tests use post-cluster standard errors and degrees of freedom equal to the number of posts minus one, with Holm correction across six slopes. Displayed intervals are unadjusted. Figure 6 shows significant positive trends for AITA majority and blaming comments; defending does not survive Holm correction. No AITAH slope survives correction (Appendix Figure 12). The fixed set of AITAH defending posts contains only eight posts and requires caution. Separate slopes establish neither between-group differences nor monotonic or within-person change.

### Figure 12. Certainty across discussion stages

[<img src="images/aitah_certainty_progress_post_fe.png" alt="Certainty across discussion stages" width="720">](images/aitah_certainty_progress_post_fe.png)

Certainty in high-agreement AITAH posts: post-equal means across first-day comment stages (left) and estimated first-to-last-stage linear changes from post fixed-effects regressions (right). Bands/whiskers: 95% post-bootstrap CIs.

### Figure 20. Certainty distributions

[<img src="images/certainty_distribution_low_high_full_period.png" alt="Certainty distributions" width="720">](images/certainty_distribution_low_high_full_period.png)

Post-equal certainty distributions (left) and differences in certainty-4 proportions (blaming minus defending) with 95% bootstrap CIs (right). Hollow markers flag the small AITAH high-agreement defending sample; n denotes posts (blaming/defending).

## How similar are AITA and AITAH?

The aligned window for content and audience comparisons runs from 17 March 2021 through 23 December 2025. Reception analyses retain their own sampling frames.

We characterize post content with embeddings from `BAAI/bge-base-en-v1.5` (paper reference 45) and `intfloat/e5-base-v2` (paper reference 42), and audiences with user intersections and Jaccard overlap in the aligned calendar window.

Post-text embeddings overlap in UMAP (Figure 21), but source classification exceeds chance (ROC-AUC: BGE 0.613, E5 0.568). MMD and energy-distance tests reject equal distributions under both encoders (permutation p=.005). Topic distributions also differ (Jensen–Shannon distance: 0.187/0.206): AITAH emphasizes intimate relationships, whereas AITA includes more everyday disputes over resources and obligations. Shared stories therefore provide contextual comparisons, not equivalent audiences or a natural experiment.

**User overlap.**

Table 7 reports intersections and Jaccard overlap within the aligned calendar window. Audience overlap remains around a fifth under activity and tenure restrictions; overlap among post authors is lower.

### Figure 21. Community overlap

[<img src="images/embeddings.png" alt="Community overlap" width="720">](images/embeddings.png)

UMAP projection of BGE post-text embeddings by community. Interleaving indicates overlap, not identical topic distributions.

### Table 7. Shared users in the aligned window

Jaccard overlap divides the number of shared users by the number of distinct users across both communities in the same group.

| User group | Shared users | Jaccard overlap |
| --- | ---: | ---: |
| All users | 1,081,782 | 20.3% |
| Users who posted | 39,010 | 4.3% |
| At least 10 activities | 194,843 | 18.5% |
| At least 100 activities | 23,893 | 16.2% |
| Active for at least 30 days | 459,720 | 23.6% |
| Active for at least one year | 183,825 | 21.3% |

### Matched stories and exploratory annotations

We match combined post titles and bodies across AITA and AITAH after Unicode NFKC normalization, case folding, and whitespace normalization, excluding empty, deleted, or removed bodies. Matches require observed judgment shares in both communities, without imputation; contextual case selection additionally requires at least 20 retained judgments per post. Shared narratives provide context for comparison, while audiences, posting times, and exposure may differ. These comparisons are observational, and public narratives may remain identifiable after usernames are removed.

The four paired stories comprise eight posts. Classification covered 2,695 comments. The analysis retained the original 496 reply pairs and their stance labels. Replies without a mapped moral reason remain in the support and challenge denominators.

The same story can receive opposing dominant judgments across communities while eliciting different moral reasons. The matching pool contains 1,871 post pairs with observed YA shares in both communities; exploratory annotations cover four paired stories (Appendix C). Here we examine an identical narrative about a firearm in a bedside drawer during a family visit. The dominant judgment blames the OP (YA 70%) in AITA but defends the OP (NA 60%) in AITAH. Neither post meets our high-agreement threshold.

The annotations make the moral reasons surrounding this contrast concrete. Both distinguish firearm storage, parental supervision, household autonomy, and shared responsibility. The AITA taxonomy also distinguishes the priority of child safety and securing the weapon before guests arrive. The AITAH taxonomy includes objections to apologizing for private items, the mother's favoritism, and explicitly communicating one's need for time with the mother. These categories show how the moral dispute extends beyond choosing YA or NA into the responsibilities and relationships used to justify a judgment.

In both communities, supportive and challenging replies add moral reasons. Among 31 eligible AITA pairs, 8/10 challenging replies and 7/15 supportive replies add a moral reason category; among 96 AITAH pairs, the corresponding counts are 33/40 and 14/41. These stance-specific denominators retain unmapped replies and exclude information-seeking and other replies. Thus, each community's discussion can develop additional reasons through agreement as well as disagreement.

The shared narrative elicited opposing dominant judgments alongside different ways of framing responsibility. This observational case cannot isolate a community effect, but it shows why a prevailing judgment provides only a partial account of moral disagreement. Cross-posting makes alternative framings of the same conflict visible, highlighting the value of examining the reasons developed in comments and replies alongside the final YA/NA balance.

## When do participants enter?

**Comment timing.**

Among posts with at least 200 judgments, median times to 50%/90% of observed comments are 7.3/17.7 hours in AITA and 6.7/20.1 in AITAH. Including activity in reply threads, median times to the last contribution are 52.5 versus 158.0 days; for comments alone, they are 32.1 versus 31.3 days. These are archive-relative timings, not complete lifetime follow-up.

**Retrieval timing.**

Retrieval delay is `retrieved_on` minus `created_utc`. Both archives shift around June 2023 from retrospective retrieval, often after tens or hundreds of days, to near-immediate retrieval from July. Post-equal weighting does not standardize observation age; absolute reception values should not be interpreted as common-age or lifetime outcomes.

### Figure 22. Participation timing

[<img src="images/comment_timing.png" alt="Participation timing" width="720">](images/comment_timing.png)

Participation timing in AITA (top) and AITAH (bottom): distributions of arrival milestones (left) and cumulative proportions of posts reaching 90% or their last observed contribution (right), for comments alone and including reply threads. Time axes are nonlinear.

Author matching includes comments and all activity in reply threads regardless of judgment, excluding missing/deleted/removed OP identities and AutoModerator. Within 0.05-wide YA-share bins, presence is the fraction of posts with any OP contribution (pointwise 95% Wilson intervals). Timing of the first OP contribution is conditional on presence; each participating post contributes once.

OP presence is 81.0% in AITA and 77.0% in AITAH; among participating posts, 79.7% and 75.1% have an OP contribution within one hour. Lower presence near unanimous YA is an association, not evidence of blame-induced withdrawal: OP participation can precede the final judgment.

### Figure 23. Original-poster participation

[<img src="images/op_participation_aita_aitah.png" alt="Original-poster participation" width="720">](images/op_participation_aita_aitah.png)

OP participation in AITA (top) and AITAH (bottom): presence with 95% Wilson intervals (left) and timing of the first contribution conditional on participation (right), by final YA share.

### Cumulative minority participation

High-agreement posts with at least 200 judgments contribute judgment comments with valid nonnegative elapsed times below 24 hours. At each hourly checkpoint, cumulative minority counts are divided by cumulative judgment counts pooled across these posts, using final alignment. Empty hours add no counts. These are not post-equal or window-specific shares and have no uncertainty bands; cumulative aggregation can obscure later variation.

Both AITA directions initially decline; blaming recovers modestly and defending ends near its initial share. AITAH blaming rises modestly while defending declines early. These trajectories do not establish withdrawal by individuals, a regime change, or complete discussion follow-up.

[Data and measures](data.md) · [Digital appendix](../README.md)
