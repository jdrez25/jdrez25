# Research notes

## Word order

In *Word Order and the Limits of Statistical Segmentation*, I thought shuffling words would help a learner find word boundaries. I had it backwards.

I shuffled words within 37,731 utterances from the CHILDES Brent and Caroline corpora. Boundary F1 fell by an average of 2.13 percentage points in English and 2.78 in German. Swapping only words of equal syllable length narrowed the losses to 1.05 and 0.29 points, but fewer utterances changed.

For each language and condition, I ran 99 shuffles in the paper and 999 in [Python](https://github.com/jdrez25/word-segmentation-optimization/blob/main/METHODS.md#paper-and-python-analysis).

The learner also has a problem that no amount of shuffling can fix. Isolating *toy* in *yellow toy wagon* requires adjacent cuts. The rule in my paper forbids them. In the follow-up I gave two optimizers the same number of cuts per utterance. Across both languages, allowing adjacent cuts recovered 951 more whole words but only nine more correct boundaries in sample.

## County health

A six-leaf tree beat linear regression on 561 counties in 11 held-out jurisdictions. Its smallest leaf held 94 counties whether I set the minimum to 1, 30, 60 or 90. The predictions barely changed. Then I left Kentucky’s 115 counties out of the score. Linear regression won, even though I’d kept every prediction the same.

I held out each state and D.C. in turn. Across 2,715 equally weighted counties, mean absolute error for poor-health rates was 2.190 percentage points for linear regression and 2.367 for the tree. I [had to omit at least six jurisdictions](https://github.com/jdrez25/state-holdout) from scoring to put the tree ahead.

## Mortality

From 1999 to 2020, the U.S. male-to-female ratio of age-adjusted alcohol-induced death rates fell 29%. The gap grew from 8.30 to 11.72 deaths per 100,000. Women’s rates rose faster in percentage terms. Men’s rose more in absolute terms.

I used the more precise CDC WONDER rates in my report. With [rates rounded to one decimal place](https://github.com/jdrez25/mortality-gaps), 160 year pairs showed both changes. Only 125 held for every set of rates consistent with the printed figures.

## Therapist choice

When I went back to my therapist survey, I found three records that disagreed on four profiles. I refit conditional logit models to the same 80 choices. At the default penalty of 1, the coefficient for 30 versus 60 minutes changed sign across versions. The in-person coefficient stayed positive.

A [video appointment](https://github.com/jdrez25/choice-audit) accounted for 46% of that coefficient’s drop from the final table to the suggested design, averaged across 24 edit orders. Only its age and duration labels changed. At a penalty of 0.1, the in-person coefficient turned negative under the suggested design.
