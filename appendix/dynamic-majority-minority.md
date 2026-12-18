# Dynamic majority/minority classification

The paper classifies comments relative to the final verdict on each post. How early does the running lead agree with that verdict, and how long can it still change? We examine the arrival sequence of top-level verdict comments in r/AmItheAsshole (AITA).

## 1. Early lead agreement

[<img src="images/reddit_early_lead_agreement.png" alt="Early lead agreement rises rapidly for high-agreement posts and more gradually for low-agreement posts." width="660">](images/reddit_early_lead_agreement.png)

Each point shows the percentage of posts whose leading verdict after the first *k* comments matches the final verdict used by the analysis. Each post that reaches *k* contributes once. The dotted line marks the 50% chance reference. In high-agreement posts, the first comment already matches the final verdict in **86.5%** of cases, rising to **98.7%** after 11 comments. In low-agreement posts, agreement starts at **52.1%** and reaches **83.5%** after 201 comments (1,536 of the 1,839 posts reaching that checkpoint). [Download figure (PDF)](images/reddit_early_lead_agreement.pdf)

## 4. Position of the last lead change

[<img src="images/reddit_last_lead_change.png" alt="The cumulative proportion of settled posts reaches 99.2% in the first bin for high-agreement posts and 38.0% for low-agreement posts." width="660">](images/reddit_last_lead_change.png)

For each post, we find the last comment position at which the running lead differed from the final verdict, counting a running tie as a disagreement. We divide this position by the total number of verdict comments in the post and plot cumulative shares in 5% bins. Posts whose lead agreed throughout enter at position zero. **99.2%** of high-agreement posts fall in the first bin (below 5% of the sequence), compared with **38.0%** of low-agreement posts. In **24.2%** of low-agreement posts, the last disagreement occurs at or after the halfway point. [Download figure (PDF)](images/reddit_last_lead_change.pdf)

## Sample and tie handling

Posts had at least 200 judgments in the stored metadata. We ordered timestamped, labeled top-level comments by arrival and recomputed each post’s final YA share from that sequence. High agreement means at least 80% on one side (21,978 posts). Low agreement means a YA share of 40–60% (1,848 posts). All checkpoints in the first figure are odd, so the running count cannot tie there.

The trajectory analysis retains exact final ties and uses NA as the reference verdict for them. The paper’s reception analysis uses stored verdict metadata and excludes exact ties from its agreement groups (1,838 low-agreement AITA posts in Table 4). [Reception sample definitions](data.md)

[Digital appendix](../README.md)
