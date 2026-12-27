# Jack Dresner

I study computer science and cognitive science at Penn. I’m interested in how people learn and how much a measure of performance can tell us about what they’ve learned.

[Research notes on word order, county health, mortality and therapist choice](https://github.com/jdrez25/jdrez25/blob/main/RESEARCH.md)

### [Can a learner find the word in the middle?](https://github.com/jdrez25/word-segmentation-optimization)

Take *yellow toy wagon*. To pick out *toy*, a learner has to put a boundary on either side of it. The rule I studied in my linguistics paper can never do both, even if it knows every transition probability exactly.

In a Python follow-up, I tested what happened when I relaxed that constraint. Across 37,731 English and German utterances, two optimizers made the same number of cuts. Allowing adjacent cuts recovered **951 more whole words** with just **9 more correct boundaries**.

[How the paper and Python analysis differ](https://github.com/jdrez25/word-segmentation-optimization/blob/main/METHODS.md#paper-and-python-analysis) · [Python implementation](https://github.com/jdrez25/word-segmentation-optimization/blob/main/fixed_budget.py#L64-L88)

### Other research

| Project | What changed the answer |
| --- | --- |
| [Geographic validation](https://github.com/jdrez25/state-holdout) | Removing Kentucky from scoring flipped the winning model on the planned holdout. Across 51 geographic folds, reversing the ranking took at least six omissions. |
| [Therapist choice](https://github.com/jdrez25/choice-audit) | Changing the age and session length on one video profile explained **46%** of the drop in the model’s in-person coefficient at the default penalty. |
| [Mortality rates](https://github.com/jdrez25/mortality-gaps) | The gap in male and female alcohol-induced death rates grew while their ratio fell in 160 year pairs. Only **125** of those comparisons held for every rate consistent with the published precision. |

### [When is a losing trade worth taking?](https://github.com/jdrez25/quote-or-pass)

A dealer posts a bid. Nobody sells. What did the dealer learn?

In this model, customers are more likely to sell when the asset is worth less. A missed bid raises the probability of a high settlement from **50% to 71%**. With one round left, the best move at even odds is to pass. With two, it pays to quote one side. With ten, it pays to quote both.

[![Optimal opening quotes by horizon and prior for a dealer with zero inventory. The two-sided region first appears at ten rounds.](https://raw.githubusercontent.com/jdrez25/quote-or-pass/main/opening.svg)](https://github.com/jdrez25/quote-or-pass)

[Read the solver](https://github.com/jdrez25/quote-or-pass/blob/main/solver.py) · [Check it against a second implementation](https://github.com/jdrez25/quote-or-pass/blob/main/test_reference.py) · [Change the order flow](https://github.com/jdrez25/quote-or-pass/blob/main/stress.py)
