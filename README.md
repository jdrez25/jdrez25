# Jack Dresner

I study computer science and cognitive science at the University of Pennsylvania. I’m interested in market making and in what you can learn from the choices other people make.

### [When is a losing trade worth taking?](https://github.com/jdrez25/quote-or-pass)

A dealer posts a bid. Nobody sells. What did the dealer learn?

In this model, customers are more likely to sell when the asset is worth less. A missed bid raises the probability of a high settlement from **50% to 71%**. With one round left, the best move at even odds is to pass. With two, it pays to quote one side. With ten, it pays to quote both.

[![Optimal opening quotes by horizon and prior for a dealer with zero inventory. The two-sided region first appears at ten rounds.](https://raw.githubusercontent.com/jdrez25/quote-or-pass/main/opening.svg)](https://github.com/jdrez25/quote-or-pass)

[Read the solver](https://github.com/jdrez25/quote-or-pass/blob/main/solver.py) · [Check it against a second implementation](https://github.com/jdrez25/quote-or-pass/blob/main/test_reference.py) · [Change the order flow](https://github.com/jdrez25/quote-or-pass/blob/main/stress.py)

### Research projects

| Project | What changed the answer |
| --- | --- |
| [Word segmentation](https://github.com/jdrez25/word-segmentation-optimization) | Allowing adjacent cuts recovered **951 more words** with just **9 more correct boundaries** across 37,731 utterances. |
| [Geographic validation](https://github.com/jdrez25/state-holdout) | Removing Kentucky from scoring flipped the winning model on the planned holdout. Across 51 geographic folds, reversing the ranking took at least six omissions. |
| [Therapist choice](https://github.com/jdrez25/choice-audit) | Changing the age and session length on one video profile explained **46%** of the drop in the model’s in-person coefficient at the default penalty. |
| [Mortality rates](https://github.com/jdrez25/mortality-gaps) | The gap in male and female alcohol-induced death rates grew while their ratio fell in 160 year pairs. Only **125** of those comparisons held for every rate consistent with the published precision. |
