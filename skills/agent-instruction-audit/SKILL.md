---
name: agent-instruction-audit
description: Audit and prune repository instructions for coding agents. Use when asked to shrink AGENTS.md, skills, agent rules, or architecture and spec docs by enforcing claims in code and measuring the remaining text with a blinded ablation.
license: MIT
---

# Audit agent instructions

Capture the original instruction text and Git revision before editing. Preserve unrelated work. For a read-only audit, keep changes as proposals and use only authorized evaluation environments.

1. **Inventory files and claims.** List every agent-facing doc, rule, and skill file with its path and byte size. Start with tracked files and relevant untracked instructions. Check nested `AGENTS.md`, `.cursor/rules/`, `.cursorrules`, other agents' rules and prompts, skill manifests and references, and architecture and spec docs. Follow links within the repo and record inaccessible or excluded material. Split mixed paragraphs into claims and give each claim a `path:line` citation and one disposition.

   | Claim | Disposition |
   | --- | --- |
   | Restates code or types | Cite the source of truth and delete the duplicate. |
   | Mechanically enforceable | Add or reuse a typed API, compiler check, linter, or test in the normal validation path. Prove it rejects a violation before deleting the prose. |
   | Irreducible judgment call | Write a concise candidate and test its effect. |

2. **Enforce before pruning.** Verify the checks with compliant and violating inputs and run relevant regression checks. Remove the prose those checks cover. Retain required policies, licenses, human-facing contracts, and files that builds or packaging consume. Reduce the root instructions to concise guidance that requires judgment or conveys a constraint the repo cannot enforce.
3. **Test the remaining text.** Follow the [ablation protocol](references/ablation.md). Select one or two real tasks with hidden stress tests and preregister the prune rule. Compare the full original text, domain-only text, and minimal root instructions with zero skills or extra agent-facing docs under test. Run three fresh replicates per task and condition on clean commits with identical code and checks. Audit actual context exposure and grade anonymized diffs and built artifacts with a separate judge model and automated probes.
4. **Apply and report the decision.** Delete the text that fails the locked rule, rerun validation, and record raw scores, medians, context costs, unopened files, and task-specific wins and regressions. Turn recurring failures into checks. If a clean, blinded comparison is blocked, report the missing evidence and defer cuts that depend on it.

**Example request**

> Audit this repo's agent instructions, enforce what you can, and prune the rest based on the ablation.

A rule about permitted imports should become a checked import boundary with a regression case. Any remaining domain guidance must earn its place on representative tasks.
