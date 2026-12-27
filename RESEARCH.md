# Research notes

## Word order

In *Word Order and the Limits of Statistical Segmentation*, I expected shuffling words to help a learner find where one word ends and the next begins. I had it backwards.

Across 37,731 utterances from the CHILDES Brent and Caroline corpora, shuffling lowered boundary F1 by 2.13 percentage points in English and 2.78 in German. When I swapped only words with the same number of syllables, the losses fell to 1.05 and 0.29 points. That restriction also left more utterances unchanged.

The paper used 99 shuffles per language and condition. My [Python follow-up](https://github.com/jdrez25/word-segmentation-optimization/blob/main/METHODS.md#paper-and-python-analysis) used 999. In a separate test, I held the number of cuts per utterance fixed. Across both languages, the optimizer that allowed adjacent cuts found 951 more whole words than the one that required a gap between cuts. It found just nine more correct boundaries.

## County health

A six-leaf tree beat linear regression on 561 counties in 11 held-out jurisdictions. The smallest leaf had 94 counties. Setting the minimum to 1, 30, 60 or 90 made no practical difference. Leaving Kentucky out of the score did. Linear regression won.

I then held out each state and D.C. in turn. Giving each of the 2,715 counties equal weight, linear regression had a mean absolute error of 2.190 percentage points of the poor-health rate, against 2.367 for the tree. My [omission test](https://github.com/jdrez25/state-holdout) found that reversing that ranking took at least six jurisdictions.

## Mortality

From 1999 to 2020, the ratio of men’s to women’s age-adjusted alcohol-induced death rates fell 29% in the U.S. The gap grew from 8.30 to 11.72 deaths per 100,000. Women’s rates rose faster in percentage terms. Men’s rates rose more in deaths per 100,000.

I used the more precise CDC WONDER rates in the report. The [rounding analysis](https://github.com/jdrez25/mortality-gaps) asks which comparisons survive when the rates are available to only one decimal place.

## Therapist choice

Three records of a survey disagreed about four therapist profiles. I held 80 choices fixed and refit the model for each version. The coefficient for 30 versus 60 minutes changed sign. The in-person coefficient stayed positive across all three versions.

A [closer look at the four profiles](https://github.com/jdrez25/choice-audit) traced 46% of the drop in that coefficient between two versions to a video appointment. The appointment stayed on video. Its age and duration labels changed.
