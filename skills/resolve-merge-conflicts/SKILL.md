---
name: resolve-merge-conflicts
description: Plan Git conflict resolutions, score each proposal, and wait for approval before applying it during a merge, rebase, or cherry-pick, including conflicts on pull requests and stacked branches. Use when asked to fix conflicting changes, reconcile branch behavior, or finish an interrupted integration.
---

# Resolve merge conflicts

## Establish the operation

Read repository instructions and run `git status` and `git ls-files -u`. Record the operation in progress, relevant commit IDs, and any pre-existing staged or unstaged work. Preserve partial resolutions. If starting from a PR, confirm its head and actual base from PR metadata and fetch the relevant refs. A stacked PR may target another feature branch. Follow the requested integration method or the repository convention. During planning, leave the user’s working tree, index, and branch tip intact. If no operation is active, preview a merge with git merge-tree or reproduce the requested operation in a disposable detached worktree with rerere disabled. For a rebase, identify the current conflict stop and disclose that later commits may reveal more.

## Reconcile intent

For each conflicted path, inspect the working copy and the available index stages before staging. Use `git show ":1:path"` for the base, `:2:path` for the current side, and `:3:path` for the incoming side. Missing stages can indicate an addition or deletion. During a rebase, stage 2 is the history built so far on the new base and stage 3 is the commit being replayed. Use `git rebase --show-current-patch` to identify its purpose.

Compare each side with the base. Trace the affected behavior through callers, tests, and relevant commit or PR descriptions. Identify how to preserve compatible behavior, accounting for renamed or deleted code and cleanly merged callers. For generated files, identify the source and pinned regeneration command.

## Present the plan and wait

Make the first deliverable a plan. Name the operation and branches or commits examined. Give each independent conflict a numbered row, splitting a file into multiple rows when its hunks need different decisions. Include the path and symbol, what each side changed, the proposed resolution and resulting behavior, a confidence score with its reason, and the check that would verify it. If two choices remain plausible, explain their consequences and ask which behavior the user wants.

Score confidence in each individual proposal on a 1–5 scale. Use 5 for a mechanical or directly specified resolution, 4 for strong evidence from callers, tests or history, 3 for a plausible interpretation with a material assumption, 2 for competing interpretations with weak evidence, and 1 when the intended behavior is unknown. Name the evidence or missing fact behind the score. Distinguish planned checks from checks already run.

End the plan by asking which numbered resolutions to apply. Wait for an explicit reply after presenting the plan, even for a 5/5 proposal or an initial request to resolve and push. Until approval, leave all resolutions unapplied and the active operation at its original stop. If no conflicts are found, report the refs and preview result and stop.

## Apply approved resolutions and verify

Recheck the refs and working state against the plan. Apply only approved items, preserving existing partial resolutions. If the evidence changes a proposal, or a later rebase stop exposes a new conflict, present the affected rows and wait for approval again. Keep partially approved files unstaged while unresolved hunks remain. Resolve source files before regenerating derived files and review the generated diff for churn.

Stage resolved paths individually, including intended removals. Review the staged diff, run `git diff --cached --check`, and confirm `git ls-files -u` is empty before continuing. Check that completing the operation will preserve unrelated staged work. Continue the active merge, rebase, or cherry-pick to the endpoint the user requested. Before skipping an empty replayed commit, verify that its intended changes already exist.

Review the final branch diff against its actual base. For a rebase, compare the old and new feature commit series with `git range-diff` when useful. Run focused tests covering the behavior introduced by each side, plus applicable repository checks. Report the behavioral decisions, checks and results, and final operation state. Leave the verified result local. Push only upon a separate explicit request to push the reviewed result. Approval to apply resolutions authorizes local work only.
