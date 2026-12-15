# Workgrade

**Can AI finish a job when the facts change halfway through?**

A guest changes rooms. The price changes too. An AI gets the final balance right, then tries to send the guest the wrong room and amount. Should the system let it close the books?

[Replay that decision](https://workgrade.org/shift/?model=gpt-6.2-astra&mode=handoff&turn=5&desk=hospitality&utm_source=github&utm_medium=referral&utm_campaign=profile#replay) · [Find a model](https://workgrade.org/results/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Compare two setups](https://huggingface.co/spaces/Cryptojim/Workgrade)

## What we measure

We test AI on simulated jobs in finance, construction, hospitality and operations. The checks cover which record it used, whether its math was right, whether it had approval and what happened after it acted.

In one simulated hotel renovation, 17 of 27 AI setups passed all 20 checks with the full work history. Four passed with a note of up to 160 characters and fresh records. Each setup ran once per condition on one property. The handoff also asked the model to write the note. [Read the study and its limits](https://workgradeai.substack.com/p/the-numbers-were-right-the-hotel).

## Try the same job two ways

We reversed the order of the records on 15 simulated jobs. Across 29 model setups, the score went from 396 to 395 correct out of 435. That small drop hides **12 decisions that went wrong and 11 that improved**. [Compare the replies on each job](https://openenv.workgrade.org/changes/?utm_source=github&utm_medium=referral&utm_campaign=profile), including the changes between identical runs.

A crew arrived at 9:12 a.m. A model correctly rebooked the visit but entered 552 minutes after 8 a.m. The answer was 72. [Check the time calculation and all 900 decisions from 12 local trials](https://openenv.workgrade.org/runs/?utm_source=github&utm_medium=referral&utm_campaign=profile).

## Which note still applies?

A hotel guest used to ask for an upper floor. On their latest visit they asked for garden level. [Pick the right note for each question](https://openenv.workgrade.org/notes/?q=eed63e86c10e8be930bf&utm_source=github&utm_medium=referral&utm_campaign=profile#exercise) and see which one the search models chose.

Across 90 fictional customer accounts, BGE Small got **317 of 360 searches right**. When we asked for both the current and the earlier instruction, it got **both right for 50 of 90 accounts**. [Read the study](https://workgrade.org/reports/paired-reranking/?utm_source=github&utm_medium=referral&utm_campaign=profile) or [replay the comparison in Python](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/studies/note-reranking/paper#check-the-saved-scores-offline).

## Work with the data

[Workgrade on Hugging Face](https://huggingface.co/Workgrade) introduces the tests. [Open the collection](https://huggingface.co/collections/Workgrade/try-the-workgrade-tests) for all five datasets and both practice tools.

| If you want to… | Start here |
| --- | --- |
| Try one decision yourself | [Order the gaskets in your browser](https://cryptojim-workgrade.static.hf.space/practice.html), [watch the 53-second walkthrough](https://www.youtube.com/watch?v=kUwdRlg9EQE) or [test five prompts on Codabench](https://www.codabench.org/competitions/18914/) |
| Check a model’s reply to all 15 work orders | [Try the grader](https://openenv.workgrade.org/) or [connect an assistant via MCP or OpenEnv](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/openenv) |
| Check the invoice and calculate the scores | [Get the tables on Kaggle](https://www.kaggle.com/datasets/utlyzestudio/workgrade-ai-benchmarks-on-simulated-jobs) and [open the worked example](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/kaggle) |
| Inspect or run the 72 open development cases | [GitHub release](https://github.com/WorkgradeAI/workgrade-benchmarks/releases/tag/v1.0.0) or [Hugging Face dataset](https://huggingface.co/datasets/Cryptojim/workgrade) |
| Understand the first 12 measured scenarios | [Core report](https://github.com/WorkgradeAI/workgrade-benchmarks/blob/v1.0.0/REPORT.md) |
| Find the approved quantity for a parts order | [Replay a model's decision](https://workgrade.org/research/?test=repeat&industry=manufacturing_logistics&model=gpt-5.6-luna&slot=history&utm_source=github&utm_medium=referral&utm_campaign=profile#order) and [check the 3,075 grades](https://huggingface.co/datasets/Cryptojim/workgrade-record-changes) |
| See what changed when we reversed the records | [Read the December report](https://doi.org/10.5281/zenodo.25171141) or [check all 435 pairs of decisions](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/report-2026-12-v1.0/reports/2026-12) |
| Replay six local trials without a model key | [Download the Inspect AI source archive](https://github.com/WorkgradeAI/workgrade-inspect/releases/tag/v1.0.1) and run `uv run --frozen python replay.py` in the extracted folder |
| Compare text replies with an agent’s final file | [Read three text trials in Exgentic](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/exgentic) or [inspect the file edits in NeMo Gym](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/nemo-gym) |
| Test a text model on the original five prompts | [Run the task with LM Evaluation Harness](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/lm-eval) and score 75 decisions |
| Run the five prompts in verifiers v1 | [Install the taskset from Prime Intellect](https://app.primeintellect.ai/dashboard/environments/workgrade/workgrade-record-changes) or [verify the reference answers locally](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/prime) |
| Test an agent with a local file and a terminal | [Run five conditions on Harbor](https://hub.harborframework.com/orgs/workgrade/datasets/changing-instructions/latest/readme) or [review the code](https://github.com/WorkgradeAI/workgrade-benchmarks/tree/main/integrations/harbor) |
| Verify a score | [Method](https://workgrade.org/methodology/) and [signed index](https://workgrade.org/api/v1/model-tests.json) |
| Report a grading error | [Open an issue](https://github.com/WorkgradeAI/workgrade-benchmarks/issues) with a case ID and a fictional example |

[Utlyze](https://www.utlyze.com/) founded and maintains Workgrade. Utlyze also builds ofONE, which appears in some experiments. Workgrade accepts no paid rankings.

[RSS](https://workgrade.org/results/feed.xml) · [X](https://x.com/WorkgradeAI) · [LinkedIn](https://www.linkedin.com/showcase/workgradeai/) · [Substack](https://workgradeai.substack.com/) · [YouTube](https://www.youtube.com/@WorkgradeBenchmarks)
