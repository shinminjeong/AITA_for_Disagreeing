# Data, measures, and ethics

## Table 4. Analytical samples

| Unit | AITA | AITAH |
| --- | ---: | ---: |
| Archived posts | 871,754 | 568,356 |
| Archived comments and replies, all levels | 112,328,464 | 36,123,353 |
| Reception posts with at least 200 judgments | 28,107 | 8,217 |
| High-agreement posts | 21,978 | 6,709 |
| Low-agreement posts | 1,838 | 388 |
| High-agreement posts sampled for certainty | 659 | 291 |
| Low-agreement posts sampled for certainty | 276 | 198 |
| Valid YA/NA certainty records | 508,862 | 321,425 |

Reception posts span 2018–2025. The reception total precedes tie exclusion. High- and low-agreement counts exclude ties and represent selected bands. Stored verdict metadata determine eligibility and alignment, and available comments determine reception. The broader archive begins earlier. Reception, certainty, and reply analyses each use their own sampling frame. Stage analyses reuse subsets of the annotation samples. 

## Table 1. Analytical dimensions and measures

| Variable | Levels or range | Definition |
| --- | --- | --- |
| Alignment | Majority / minority | Whether the comment agrees with the final observed majority judgment on its post. |
| Agreement | High / low | High means at least 80% favor one side. Low means 40–60% YA. Exact ties are excluded from alignment analyses. |
| Dissent direction | Blaming / defending | Blaming is a minority YA judgment on an NA-dominant post. Defending is a minority NA judgment on a YA-dominant post. |
| Community | AITA / AITAH | The source subreddit, r/AmItheAsshole or r/AITAH. |
| Comment score | Integer | Last available net score (upvotes minus downvotes). |
| Reply count | Nonnegative integer | Number of recorded direct replies to the comment. |
| Maximum reply depth | Nonnegative integer | Deepest recorded level in the reply thread, with zero for comments without replies. |
| Reply stance | Four categories | Support, challenge, information-seeking, or other relative to the parent. Reply annotation excludes participation by the original poster. |
| Moral reason | Presence / type | Argumentative reason introduced by a reply relative to its parent comment. |
| Expressed certainty | Ordinal, 1–4 | Very uncertain, somewhat uncertain, somewhat certain, or very certain. |

## Table 2. Judgment tags and hypothetical forms

| Tag | AITAH alias | Judgment group | Meaning |
| --- | --- | --- | --- |
| NTA | NTAH | NA | Not the Asshole |
| YWNBTA | YWNBTAH | NA | You Would Not Be the Asshole |
| NAH | — | NA | No Assholes Here |
| YTA | YTAH | YA | You're the Asshole |
| YWBTA | YWBTAH | YA | You Would Be the Asshole |
| ESH | — | YA | Everyone Sucks Here |
| INFO | — | Excluded | Not Enough Info |

Normalize H-suffixed aliases and map YWBTA to YTA and YWNBTA to NTA before grouping. Short codes require case-sensitive word boundaries, so lowercase `nah` and the substring `ESH` in `FRESH` do not match. Full phrases are case-insensitive.

## Ethics

The study uses public Reddit posts and comments, reports aggregate findings, and removes usernames from illustrative examples. An institutional human research ethics review body approved the survey, and all participants provided informed consent (paper Appendix A).

[Digital appendix](../README.md)
