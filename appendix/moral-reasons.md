# Post-specific moral reasons

## Data

The sample includes 100 AITA posts, 50 with more than 80% NA judgments and 50 with more than 80% YA judgments. Taxonomy construction covered 57,555 top-level comments and direct replies. The reply analysis retained 7,023 eligible pairs and their existing reply stance labels (support, challenge, clarification or information-seeking, or other).

## Process

The default model was DeepSeek Flash at temperature 0. Braces in the prompts mark inputs supplied for each post or comment. For each post, the model initialized a taxonomy from up to 50 sampled top-level comments, aiming for four to eight categories. It revised the taxonomy against the remaining comments and replies in batches of up to 50, allowing up to 16 categories. The final taxonomy was frozen before classification. [Initialization prompt (Figure 17)](prompts/taxonomy-initialization.md) · [Revision prompt (Figure 18)](prompts/taxonomy-revision.md)

## Annotation

The prompts use *perspective* for a post-specific reason someone gives for a judgment. The model scores each category for each target comment. Multiple categories can apply, or none. The parent supplies context for interpreting a reply. Comparing the two assignments identifies replies that add a reason absent from the parent. [Classification prompt (Figure 19)](prompts/reason-classification.md)

## Validation

Reviewers assessed 50 randomly selected model classifications against the corresponding post’s taxonomy. They rated 42 assignments reasonable (84%), six partly reasonable (12%), and two unreasonable (4%). This check assessed the quality of individual assignments. It did not measure how completely a taxonomy covered its discussion.

## Inference and worked examples

The analysis uses 7,023 eligible direct reply pairs from 100 AITA posts. For each post, parent group (majority, blaming minority, or defending minority), and reply subset (all, support, or challenge), we compute the proportion of replies assigned at least one moral-reason category absent from the parent. All eligible replies enter the denominator, including those with no assigned category; empty cells are omitted. Displayed means weight contributing posts equally. Pointwise 95% percentile confidence intervals use 20,000 whole-post bootstrap resamples, drawn separately from each cell's contributing posts.

Exploratory contrasts use two-sided, centered studentized bootstrap tests with 99,999 resamples of the full 100-post frame. Posts are sampled jointly across cells, preserving within-post dependence. The comparison family contains the three pairwise parent-group contrasts within each of the three reply subsets, plus challenge versus support within each parent group (12 contrasts in total); Holm adjustment is applied to this family. Each contrast compares marginal post-equal means over the respective cells' contributing posts, rather than restricting both cells to shared posts. Resampling uses seed 20261023. These analyses treat the taxonomy, reply stance, and moral-reason labels as fixed and do not propagate classification uncertainty or omitted category assignments.

### Figure 5b: Replies adding moral reasons

[Figure 5](images/aita_reply_orientation_perspectives.png)

Figure 5b compares these post-equal percentages across parent groups, for all replies and separately for support and challenge replies.

**Statistical analysis.** Whiskers show pointwise 95% confidence intervals from 20,000 whole-post bootstrap resamples. Exploratory contrasts use two-sided studentized bootstrap tests (99,999 resamples), with Holm correction across 12 comparisons.

### Table 5. College fund

Accepting a college fund while a half-sister is excluded. OP accepts college money from grandparents who exclude OP's half-sister, born from their mother's affair, and argues with the parents who had cut off contact with them. Parent certainty (1–4) is scored on the full comment.

| Comment or reply | Stance | Added category |
| --- | --- | --- |
| **Parent 1.1 (NTA; Majority; Certainty 3):** "So. Maybe apologize for the harsh language, and tell them that you respect their right to have no contact with your dads parents and expect the same courtesy when you choose to see your grandparents." |  |  |
| **Reply 1.1.1:** "Why wasn't that ok to say? It's absolutely the parents' fault for cutting the grandparents off. How is an 11 year old supposed to continue a relationship on their own? Do you really think the parents are going to permit that? OP was just telling the truth about how they feel." | Challenge | Adds: harm from the parents cutting off OP's relationship with the grandparents. |
| **Parent 1.2 (NTA; Majority; Certainty 3):** "NTA for taking the money, but you seriously could have worded things a lot kinder to your parents, and ultimately to your sister." |  |  |
| **Reply 1.2.1:** "Why should the burden of holding back and being kinder fall on the 18yo OP and not on his adult parents who literally deprived him of a relationship with his grandparents? Also, nowhere in the post is said that OP said/did anything unkind to his sister." | Challenge | Adds: OP's loss of a relationship with the grandparents. |
| **Reply 1.2.2:** "Same, NTA for taking the money, but, honestly, both OP and the grandparents sound like assholes." | Support | None: agrees about accepting money while criticizing the attitudes involved. |
| **Parent 1.3 (YTA; Minority; Certainty 4):** "YTA and your grandparents are too. Not for saying Kathy isn't their grandchild. Because technically that is true. She is related to them, so they don't have to consider Kathy a grandchild. However, that doesn't excuse your horrible attitudes. Kathy is the result of an affair, not the cause. She had no more say in how she came into this world than anyone else. Something that she shouldn't be blamed or punished for that. So if have an issue, then take it up with your mother and keep Kathy out of this mess." |  |  |
| **Reply 1.3.1:** "How is Kathy being punished? They aren't her grandparents, she isn't entitled to anything from them." | Challenge | None: challenges the punishment framing using the existing biological-relationship category. |
| **Reply 1.3.2:** "Kathy has a mom, a dad, and a bio-dad. If they can't take accountability between the three of them and come up with a viable plan to bridge that monetary gap, then that's entirely upon them." | Challenge | Adds: other adults' responsibility for Kathy's college funding. |

### Table 6. Inherited car

Requiring a son to share an inherited classic car. OP wants the son to sell an inherited classic car and share its value with the other grandchildren, who received much smaller cash gifts. Parent certainty (1–4) is scored on the full comment.

| Comment or reply | Stance | Added category |
| --- | --- | --- |
| **Parent 2.1 (YTA; Majority; Certainty 3):** "It's an unfair situation all around but forcing him to sell it could damage your relationship with your son. Is it worth doing that?" |  |  |
| **Reply 2.1.1:** "He probably gave it to the grandson because he is the only one that would NOT sell it." | Support | Adds: the grandson's appreciation of the car as a reason for the bequest. |
| **Parent 2.2 (YTA; Majority; Certainty 3):** "YTA - I'm guessing you're leaving out some reasons why he willed this to your son specifically. But the one thing you're not leaving out is his grandfather probably left it to the kid because he knew the rest of your clan would sell it for the money, but the grandson would use and enjoy it." |  |  |
| **Reply 2.2.1:** "I have a feeling grandson made more of an effort to build a relationship with grandpa than the granddaughters did." | Support | Adds: unequal effort in relationships with the grandfather. |
| **Parent 2.3 (NTA; Minority; Certainty 4):** "NTA - your father's last wish was sexist and that's the crux of the issue. If your son is like, "oh well, sucks to be them", then you haven't taught him well. How responsible would he be driving it anyways? Divide of the college fund and let him keep the car." |  |  |
| **Reply 2.3.1:** "Even if father was sexist, so what? That doesn't mean son should have to share out his money or try to make up for it. The car is the sons car now. Of course he's like its my car? Why should he share something that was given to him." | Challenge | Adds: the son's ownership and misplaced blame for the grandfather's decision. |
| **Reply 2.3.2:** "He wants to keep it. You know how much money goes in to keeping a classic car? Gas, insurance, and registration is just the basic. Parts for those cars are expensive and rare. The other kids got cash, he got a sentimental money pit." | Challenge | Adds: ownership and the financial burden of a classic car. |

[Digital appendix](../README.md)
