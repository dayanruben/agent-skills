# Blinded ablation protocol

## Lock the experiment before running

- Pick one or two recent or pending real tasks that cover important work in the repo. Freeze each task's starting point, task prompt, success criteria, and hidden probes. Include stress cases from actual risks such as old inputs, invalid inputs, or cross-module regressions. Keep reference fixes, probe fixtures, and evaluation notes outside the worker environment.
- Record a dated, versioned plan with the instruction files and exact edits under test, condition revisions, runner and model versions, judge model, tools, budgets, run order, scoring weights, hard gates, and treatment of missing or invalid runs. Freeze before seeing any outputs. Use the same task prompt, code, checks, and tooling for all conditions within a task.
- Set a fixed scoring rule on a stated scale. For example, give automated probes eight of ten points and the judge two, with required build and regression checks as hard gates. Take the median of the three replicate scores per task, then average task medians if there are two tasks. Start with the smallest condition that satisfies the gates. Consider larger conditions in ascending size and promote one only when it satisfies the gates and beats the current winner by at least two points. Specify which runs must pass each gate and how timeouts score. If no condition qualifies, keep the decision open.

## Prepare three clean conditions per task

Create the variants from a common commit with the new enforcement and identical dependencies, product code, tests, and CI. Use the original instruction snapshot captured before edits for A. Use the verified, pruned candidate text for B and C.

| Condition | Agent-facing text under test |
| --- | --- |
| A | Full original instructions, skills, and extra docs. |
| B | Concise domain-specific constraints and judgment calls, including only directly relevant skill or reference text. |
| C | Minimal root instructions and zero skills or extra docs under test. |

Retain mandatory policies and documentation with a functional role consistently. Record any exclusions from the treatment. If a file also drives the build or can expose withheld guidance, resolve that dependency before using the comparison. If the requested conditions cannot be isolated, record the limitation and leave the affected decision open.

Commit each variant and verify a clean working tree. Compare all three pairs with `git diff --name-status --no-renames <left> <right> --`. Check every path and hunk against the preregistered text changes. Use `git ls-tree -r -l -z <commit>` to record exact committed blob sizes. Record the results before giving any worker access.

## Run and audit exposure

- Randomize or interleave the order. Run three fresh replicates per task and condition, for nine or eighteen runs. Give each worker a clean checkout of only its assigned snapshot and a fresh session. Isolate ancestor and global instructions, inherited skills, memories, plugins, previous transcripts, git history, and other copies of the text. Apply the same required harness instructions in every run. Use an isolated build environment with no production credentials and only the approved model and tool access.
- Capture the effective injected context and tool transcripts. For each inventoried path record injected text or metadata, successful full or partial reads (including search excerpts), and unavailable evidence. A file name or a failed open is insufficient evidence of a read. Verify that the worker received only the assigned condition and shared baseline. Record skill discovery and `SKILL.md` body loads separately.
- Keep the condition mapping, original transcripts, and raw artifact metadata outside the judge's inputs. Record leaks, infrastructure failures, and missing telemetry. Rerun invalid replicates with fresh isolation according to the locked rule. Score legitimate task failures under the rubric. If required evidence remains missing, report incomplete coverage.

## Grade, unblind, and prune

1. Assign opaque IDs and build each candidate in the evaluator from its diff and assigned snapshot. Export its diff and built artifacts. Remove branch names, SHAs, run paths, condition labels, and session notes from the grading bundle, including diff headers and artifact metadata where applicable. Keep the candidate's behavior intact. Treat a bundle that cannot be blinded faithfully as invalid under the preregistered rule.
2. Give a separate judge model the task, fixed rubric, and blinded diffs and built artifacts only. Grade each candidate independently in a fresh context. Require evidence for rubric scores. Run the locked probes against the same candidates in a separate isolated evaluator, with the probes and build logs kept outside the worker's reach. Lock the judge scores and probe outcomes before revealing the condition mapping.
3. Report a scorecard per task with exact revisions, three scores per condition, medians, probe results, gate failures, and the locked comparison outcome. Include text bytes and measured input tokens when available. List files never opened on the observed runs and identify any prompt injection or discovery metadata for those files. Identify evidence gaps and failed replications.
4. Cite concrete diffs and probe failures to show where extra text helped or hurt. Apply the locked prune rule, remove the losing text from the delivery branch, and validate the final checkout. A bundle comparison can support the tested bundle decision. Test smaller text changes separately to attribute gains to individual files or claims. Restate the sampled tasks and model configuration with the decision.

If a recurring failure leads to a new check, verify that check and repeat affected comparisons if it changes the baseline. Keep local transcripts and evaluation artifacts within the authorized data boundary.

## Sources

- Repository-context experiments and task selection. [Gloaguen et al., Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988v3)
- Model-judge bias and evaluation design. [Zheng et al., Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685v4)
