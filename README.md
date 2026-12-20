# judge-kappa

An LLM judge agreed with the human labels 70 percent of the time. That sounds like a grader. Corrected for the agreement two coin-flippers would reach on the same label mix, it is a kappa of 0.40, and this tool says no.

## Which five?

The [saved LLMBar run](examples/llmbar_natural/) disagreed with the human
on five pairs. Swapping the answers changed five choices. Only three pairs
appear on both lists. That leaves seven to read.

```bash
python -m judge_kappa examples/llmbar_natural/gold.csv examples/llmbar_natural/judge.csv --swapped examples/llmbar_natural/swapped.csv --review
```

Try `natural-046` first. The judge picked the same wrong answer in both orders.
On `natural-071` it started right and switched. Add `--json` to export the rows
for review. Missing labels stay separate from observed changes. The option
leaves the thresholds and exit code alone.

## What it does

Before a model grades anything, three questions decide whether its grades mean something:

- **Does it agree with people, beyond chance?** Cohen's kappa against a gold set of human labels.
- **Does it agree with itself?** Test-retest kappa between two runs of the same judge on the same items.
- **Does it care which answer came first?** The share of pairwise verdicts that change when the two answers swap positions.

Each check has a threshold. Every check passes, exit 0. Any check fails, exit 1. Bad input, exit 2. No check fails but a kappa is undefined, exit 3 (see below). One line in CI decides whether the judge is allowed to grade.

Standard library only. No model calls: you run the judge however you run it, save its verdicts as CSV, and point this at the files.

The [evidence-first reviewer fixture](examples/evidence_first/README.md) is a
constructed, eight-item example of comparing two review conditions: kappa 0.50
(exit 1) and 1.00 (exit 0, a copy of gold by construction) on the same balanced
gold set. At n=8 the failing condition's 95% interval is [0.00, 1.00], so the
fixture shows the arithmetic, not that one condition is better. Its README lists
what a real paired experiment would need, including keeping author claims out of
the human labels.

## Try it

On the 100 released LLMBar Natural pairs, the saved GPT-4 Vanilla judge agreed
with the published preference 95 times and changed its selection five times
when answer positions were reversed. This repository computes kappa 0.898
from the published item labels. The example explains the difference from the
upstream summary and includes the exact command. [LLMBar Natural results and sources](examples/llmbar_natural/README.md)

```bash
python -m pip install -e .
judge-kappa examples/textbook/gold.csv examples/textbook/judge.csv
```

```text
judge-kappa report
  [FAIL] kappa_vs_gold        0.400  (needs >= 0.6)  n=50  raw agreement=0.700
         95% CI [0.123, 0.639]  (n=50, percentile bootstrap, 2000 resamples, seed 0; the interval spans the threshold)
verdict: not fit to grade
```

The textbook fixture is the standard worked example: 50 items, 20 both-yes, 5 yes/no, 10 no/yes, 15 both-no. Raw agreement 0.70, chance agreement 0.50, kappa 0.40.

A pairwise judge with a retest run and a swapped-order run:

```bash
judge-kappa examples/pairwise/gold.csv examples/pairwise/run1.csv \
  --retest examples/pairwise/run2.csv --swapped examples/pairwise/swapped.csv
```

```text
judge-kappa report
  [PASS] kappa_vs_gold        0.833  (needs >= 0.6)  n=20  raw agreement=0.900
         95% CI [0.574, 1.000]  (n=20, percentile bootstrap, 2000 resamples, seed 0; the interval spans the threshold)
  [PASS] test_retest_kappa    0.913  (needs >= 0.8)  n=20  raw agreement=0.950
         95% CI [0.688, 1.000]  (n=20, percentile bootstrap, 2000 resamples, seed 0; the interval spans the threshold)
  [PASS] position_flip_rate   0.050  (needs <= 0.1)  n=20  flips=1
verdict: fit to grade
```

The position check uses every item in the first run. If just one of 20
items receives a swapped verdict and it agrees, the rate is still 19/20.
The report counts the 19 missing verdicts separately from observed flips.
The JSON fields `missing_items` and `flipped_items` identify each group.

## How sure the kappa is

Each kappa comes with a 95% confidence interval and its n: a percentile bootstrap over items, 2000 resamples, seed 0, so the same files give the same interval. Both examples above have intervals that span their threshold: the interval of the judge that failed reaches 0.639, above the 0.6 bar, and the interval of the judge that passed reaches down to 0.574, below it. The gate still reads the point estimate; the interval tells you how much a pass or fail on this gold set is worth. `--resamples N` and `--seed S` change the bootstrap, and `--resamples 0` turns it off ([DEC-JK-004](decisions/DEC-JK-004-bootstrap-interval-for-kappa.md)).

## How much noise is the judge's own

Give it five runs of the same judge and it reports how many verdicts change between runs, and the smallest score change it can distinguish from its own noise.

```bash
judge-kappa examples/pairwise/gold.csv examples/pairwise/run1.csv   --retest examples/pairwise/run2.csv --retest examples/pairwise/run3.csv   --retest examples/pairwise/run4.csv --retest examples/pairwise/run5.csv   --positive A --gate-margin 0.02
```

`verdict_move_rate` is the share of items whose label differs in any run. `detection_floor` is the largest gap in the `--positive` label's rate between any two runs: an observed lower bound, since a handful of runs understates the true spread. `--gate-margin` is the distance between your score and its gate threshold; the check fails when that margin is at or below the floor, because a gate set that close cannot tell a real change from the judge's noise. The floor needs `--positive` (a multi-class judge has no default score). Test-retest kappa still uses the first `--retest`; with a single `--retest` and no `--positive`, the report is unchanged.

## Inputs

Every file is a CSV with `item_id,label`. The swapped run records verdicts in its own terms (for A/B pairs, "A" means the answer shown first in that run); `--swap-map` translates them back and defaults to `A=B,B=A`. An item the judge skipped counts as a disagreement. Thresholds: `--min-kappa` (0.6), `--min-retest` (0.8), `--max-flip` (0.1). `--json` prints the full report, including which items flipped and each kappa's `ci`.

## What it does not do

It does not run the judge, and it does not tell you why a judge disagrees. Kappa also flatters nothing: on a gold set where one label dominates, a judge can agree 95 percent of the time and still score near zero, which is the point.

When the gold set and the judge both use one label throughout, chance agreement is 1 and kappa is 0/0. The check is reported as `[UNDEFINED]` and the run exits 3, so a judge that always answers `pass` cannot clear an all-`pass` gold set ([DEC-JK-003](decisions/DEC-JK-003-undefined-kappa-does-not-pass.md)). Add items the judge should label otherwise.

## License

MIT.
