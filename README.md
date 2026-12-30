# Jack Dresner

I study computer science and cognitive science at Penn.

### [When is a losing trade worth taking?](https://github.com/jdrez25/quote-or-pass)

I post a bid and nobody sells. What have I learned?

In my model, customers sell more often when the asset is worth less. If I only post a bid and it goes unfilled, my estimate of the chance of a high settlement goes from **50% to 71%**.

I built a [simulator](https://github.com/jdrez25/quote-or-pass#try-it) to see when that information pays for the trade. Start with even odds and no inventory. With one round left, I pass. With two, I quote one side. With ten, I quote both.

[![Optimal opening quotes by horizon and prior for a dealer with zero inventory. The two-sided region first appears at ten rounds.](https://raw.githubusercontent.com/jdrez25/quote-or-pass/main/opening.svg)](https://github.com/jdrez25/quote-or-pass)

I then kept the dealer’s strategy fixed and changed how often customers got the direction right. At 95% accuracy the dealer still made money on average, but lost money **60% of the time** over ten rounds.

[Read the solver](https://github.com/jdrez25/quote-or-pass/blob/main/solver.py) · [Check it against a second implementation](https://github.com/jdrez25/quote-or-pass/blob/main/test_reference.py) · [Change the order flow](https://github.com/jdrez25/quote-or-pass/blob/main/stress.py)

### [Can a learner find the word in the middle?](https://github.com/jdrez25/word-segmentation-optimization)

Take *yellow toy wagon*. To pick out *toy*, a learner has to put a boundary on either side of it. The rule I studied in my linguistics paper can never do both, even if it knows every transition probability exactly.

I wrote two optimizers and gave them the same number of cuts in each utterance. Across 37,731 English and German utterances, the one that allowed adjacent cuts found **951 more whole words** in sample. The difference in correct boundaries was **9**. I checked which words changed. It gained 1,563 one-syllable words and lost 612 longer ones.

[How the paper and Python analysis differ](https://github.com/jdrez25/word-segmentation-optimization/blob/main/METHODS.md#paper-and-python-analysis) · [Python implementation](https://github.com/jdrez25/word-segmentation-optimization/blob/main/fixed_budget.py#L64-L91)

### Other research

| Project | What changed the answer |
| --- | --- |
| [Geographic validation](https://github.com/jdrez25/state-holdout) | Removing Kentucky from scoring flipped the winning model on the planned holdout. Across 51 geographic folds, reversing the ranking took at least six omissions. |
| [Therapist choice](https://github.com/jdrez25/choice-audit) | Changing the age and session length on one video profile accounted for **46%** of the drop in the model’s in-person coefficient at the default penalty. |
| [Mortality rates](https://github.com/jdrez25/mortality-gaps) | The gap in male and female alcohol-induced death rates grew while their ratio fell in 160 year pairs. Of those, **125** held for every rate consistent with the published precision. |

[Research notes on word order, county health, mortality and therapist choice](https://github.com/jdrez25/jdrez25/blob/main/RESEARCH.md)
