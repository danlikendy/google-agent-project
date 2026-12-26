# EditSlice · Function retrieval for coding agents

Given a bug report and a limited context window, which parts of a repository should an agent read first? EditSlice ranks Python functions with BM25 and packs whole functions into the available space.

## What changed at a 1,024-token budget?

| Evaluation on SWE-bench Lite | File prefix | Packed functions |
|---|---:|---:|
| Edited function fully visible when the top file is correct (62 tasks) | 21/62 | 48/62 |
| Gemma 4 12B QAT names the edited function (all 280 scored tasks) | 88/280 | 109/280 |

The model located the target in **21 more tasks** (+7.5 percentage points). The first row isolates context selection when file retrieval succeeds. The second includes file retrieval failures. Neither measure establishes that the model fixed the bug.

Of 300 tasks, 18 edits were outside functions, one commit was missing and one task raised an error. Budgets use a character-based token estimate. The development split is reported separately in the [study](paper/writeup.md).

[Evaluation summary](results/summary.json) · [Per-task results](results/per_task.jsonl) · [Ranker](editslice/rank.py)

The command ranks functions with BM25 over the path, signature, docstring and body, then packs whole spans until the budget is spent. A span that does not fit is skipped. The evaluation also reads files from the top, packs functions only inside the top one, three or five files, and scores a symbol graph (name, quoted string, raised exception, test-to-callee) that stays quiet when a signal is common. The graph does not beat the function text. It is built with the standard library parser.

## Run it on a checkout

The clones under `data/repos` have no working tree. Pass the commit.

```bash
python3 -m editslice data/repos/requests --commit 110048f9837f8441ea536804115e80b69f400277 --issue examples/requests-1963.txt
```

## Reproduce the numbers

The evaluation is the public test split of SWE-bench Lite, 300 instances from 12 Python repositories. Reference patches are used only to name the functions the fix edited. The ranker sees the issue text and the tree at `base_commit`.

```bash
# clones land in data/repos/<name>, about 1.7GB, no working-tree checkout
python experiments/run_eval.py --instances data/swebench_lite.jsonl --repos data/repos

# the 129 public development tasks; writes results/gemma4/
python experiments/fetch_devset.py
python experiments/run_eval.py --instances data/gemma4_tasks.jsonl --repos data/repos --out results/gemma4

# Gemma 4 12B QAT names the function inside each packing
python experiments/ask_model.py
```

`data/swebench_lite.jsonl` is that split with the fields this eval uses (`instance_id`, `repo`, `base_commit`, `problem_statement`, `patch`). It is derived from `princeton-nlp/SWE-bench_Lite` and is not a new labeling of the issues. The derived part is the function-level gold and the per-channel scores in `results/`.

Tokens are `len(text) // 4` for every method, so the budget comparison does not depend on a tokenizer. The graph channels also record a fanout of 4, 8 and 16.

## Layout

`editslice/rank.py` ranks. `pack.py` spends the budget. `graph.py` is the parser. `gold.py` reads a unified diff. `experiments/run_eval.py` writes `results/summary.json`, `results/per_task.jsonl` and `results/table.txt`. The note is `paper/writeup.md`.
