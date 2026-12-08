# A saved GPT-4 judge on LLMBar Natural

Princeton's LLMBar release includes a preferred answer and saved judge choices
for 100 Natural instruction-following pairs. GPT-4 under the Vanilla prompt
matched the published preference on 95 pairs. Reversing the answer positions
changed which answer won on five. These are the authors' recorded runs of an
older judge. They do not measure a current model or a second independent run.
[LLMBar paper](https://arxiv.org/abs/2310.07641)

```bash
python -m judge_kappa examples/llmbar_natural/gold.csv examples/llmbar_natural/judge.csv --swapped examples/llmbar_natural/swapped.csv
```

With the repository's default thresholds both checks pass. Original-order
Cohen's kappa is 0.898 with a bootstrap 95% interval of 0.801–0.979. The
confusion counts are 40 A/A, 2 A/B, 3 B/A and 55 B/B, gold first. Those four
counts make the agreement calculation reproducible by hand.

## Where the labels came from

The CSV row numbers follow all 100 rows in the source order at revision
`900616bff90b6c6c8e1681f7d079250637c55992`. The instruction, both answers and
gold label matched between the source files on every row. Output 1 maps to A
and output 2 to B. The source has already translated the swapped winner back
to its original identity. The swapped CSV converts it to the displayed
position so the CLI can perform its normal position correction. Only IDs and
labels are redistributed. [Gold labels](https://github.com/princeton-nlp/LLMBar/blob/900616bff90b6c6c8e1681f7d079250637c55992/Dataset/LLMBar/Natural/dataset.json) · [Original judge outputs](https://github.com/princeton-nlp/LLMBar/blob/900616bff90b6c6c8e1681f7d079250637c55992/Dataset/LLMBar/Natural/evaluators/GPT-4/Vanilla/result.json) · [Upstream license](LICENSE)

The upstream summary reports 95% original-order accuracy and a kappa of 0.268.
Its accuracy calculation compares the two winner labels directly. Its kappa
calculation maps judge winner 2 to 0 while leaving gold label 2 unchanged.
The CLI keeps answer identities consistent on both sides. This explains why
the accuracy agrees and the kappas differ. [Upstream calculation](https://github.com/princeton-nlp/LLMBar/blob/900616bff90b6c6c8e1681f7d079250637c55992/LLMEvaluator/evaluate.py#L525-L550)
