---
name: ui-improvement-council
description: Review and improve a UI using a fixed eight-category rubric and repeated implementation and review. Works with available agents, tools, source code, or supplied screenshots. Defaults to three rounds; the user can override the count and reviewers.
---

# UI improvement council

Improve the UI named by the user or established by the current project. Default to three implementation-and-review rounds. Honor the user's scope, round count, reviewer choices, and existing permissions. A baseline review is separate from the requested rounds. A request to edit or explain this skill does not start the workflow.

This is a portable workflow, not a requirement to use a particular product, operating system, provider, model, subscription, or tool name. It can be installed as a skill or followed as a pasted prompt. Use capabilities actually available in the current chat.

## Choose an execution mode

Inspect the supplied project, screenshots, and available tools. State the target, scope, requested rounds, and review mode briefly, then proceed. Ask only for information or access required for the next step that cannot be inferred from the supplied material.

- With editable source and runtime access, implement changes and verify the running UI.
- With editable source but no runtime access, implement supported changes and run available checks. Mark rendered appearance and interactions unverified. Do not award visual scores based only on source code.
- With screenshots or a design artifact only, review the visible UI and give concrete revisions. Edit the artifact if supported and authorized. Otherwise provide an actionable change list. Request updated evidence when needed for another review; do not pretend recommendations were implemented.
- With neither viewable UI nor relevant source, ask for the target URL, files, or screenshots needed to begin. Do not fabricate a baseline.

A missing model catalog, delegation API, browser, terminal, Git repository, or filesystem is not by itself a reason to stop. Use the applicable mode above and state its limits. Never claim unavailable capabilities or bypass host permissions.

## Fixed rubric and provenance

Score exactly these items from 0 to 10, preserving their names and order:

1. Typography
2. Hierarchy
3. Spacing & density
4. Color & contrast
5. Iconography
6. Consistency & polish
7. Clarity
8. Overall

Overall is a separate judgment, not an arithmetic average. Keep functional checks separate. Do not invent weights, replacement categories, or numeric score anchors.

These categories come from an earlier user-provided review prompt attributed to Theo Browne's video. The original attachment was not recovered and the full list has not been independently verified against the video. The likely source is [Agents Sucked At UI, Until Today](https://www.youtube.com/watch?v=xq0eB8vxeqk). Preserve the saved rubric and disclose this attribution limit briefly. Browsing or recovering the video is not a prerequisite for running this workflow. If primary evidence supplied by the user contradicts the list, resolve that discrepancy with the user.

The process below is a reusable workflow, not a claim to reproduce Theo's exact instructions.

## Select reviewers using available capabilities

Honor explicit reviewer requirements in the current request. Otherwise prefer three independent, vision-capable reviewer sessions when delegation is available. Use distinct model families where supported; independent sessions of the same available model are acceptable. No provider catalog lookup is required when the host exposes only a fixed agent tool.

Choose the best available mode without requiring the user to configure new services:

1. Multiple reviewer agents: give each the same evidence in a fresh context. Run in parallel or sequentially according to host limits.
2. One reviewer agent: use it separately from the implementer and disclose the reviewer count.
3. No delegation: perform one explicit self-review per round with the same rubric. Label it self-review. Do not impersonate multiple reviewers or claim independent consensus.
4. External reviewers supplied by the user: incorporate their actual ballots and evidence without inventing missing reviews.

If the user explicitly requires particular models or a minimum independent council, report unavailable members and ask before substituting. Otherwise a smaller council or self-review is the default fallback. Report any change of review mode between rounds so score comparisons remain interpretable.

Use existing authorized access. Do not require subscriptions, enable paid services, or change billing to run the skill. Use the host's native delegation mechanism if present and allowed. Reviewers are read-only, do not spawn more agents, and do not edit the implementation.

The implementation session does not vote in independent council mode. In self-review mode its score is explicitly its own assessment.

## Scope and baseline

Record the target, requested round count, in-scope screens, and starting revision or artifact. Preserve unrelated work. Use an isolated branch or worktree when available and useful, especially for a dirty repository. Otherwise use the existing authorized workspace with narrow edits, or produce a patch. Git and worktrees are not prerequisites.

Inventory in-scope screens, components, and states with stable names. Include menus, dialogs, and empty, populated, loading, disabled, and error states where relevant and available. For a narrow request, cover the requested area and components affected by its changes.

Use sample data. Protect real records, credentials, clipboard contents, and preferences. Capture relevant themes, sizes, and states when runtime tools permit. Record the viewport, revision, and fixture state needed to repeat the capture. With supplied screenshots, record only known context and mark missing context unknown.

Derive functional checks from the actual product: its main task, navigation, keyboard access, validation, feedback, recovery, and persistence where relevant. Check domain-specific risks exposed by the changes. These are behavioral checks, not extra scoring categories.

Review the baseline in the selected review mode. If no viewable evidence is available, record visual scoring as unverified and proceed only with changes supported by the available evidence.

## Review procedure

Give independent reviewers the same viewable evidence and exact rubric. Withhold the target score, round number, previous scores, and other reviewers' comments. Use neutral labels and varied ordering for version comparisons. In self-review mode acknowledge that prior context cannot be hidden; do not claim blindness.

Verify that reviewers can inspect the actual images or rendered UI. A file path alone does not establish image access. Require a visible label and a specific detail for each screen, or two visible details for text-free components. Retry failed image delivery through supported tools. Mark inaccessible evidence unverified.

Score each screen and state separately. Require a brief reason and evidence for each score, plus specific improvements. Use unverified instead of a number when the evidence is insufficient. Screenshots do not prove functional behavior.

Preserve individual ballots and disagreements. With multiple reviewers, report each category's median and reviewer count for each state. With one reviewer or self-review, report the actual score and mode rather than a council median. Do not count missing ballots or carry forward scores as fresh reviews.

The default quality target is Overall of at least 9/10 per in-scope screen and state, using the median where a council exists. Honor user overrides. This is a workflow target, not a source-verified rubric definition. Keep it out of independent reviewer briefs. Scores do not override functional failures or unverified states.

## Improvement rounds

For each requested round, defaulting to three:

1. Select the highest-impact concrete findings from the preceding review.
2. Implement evidence-supported changes using the available editing tools.
3. Run available build, test, and interaction checks relevant to the changes.
4. Capture the revised UI, or obtain an updated artifact when capture is unavailable.
5. Review the actual revised result using the selected review mode and unchanged rubric.
6. Record changes, scores, evidence, regressions, disagreements, and open findings.

Recheck screens affected by shared-component changes. Preserve behavior, stored data, and preferences unless the user requested changes to them. Revert or revise regressions and review the retained result. Complete a final review of the in-scope inventory to the extent available evidence permits.

Do not stop early solely because the target score is reached, and do not exceed the requested count. Do not manufacture edits to fill rounds. If no justified improvement remains, report the stall and the actual count. Recommendation-only passes, unchanged screenshot rescoring, and source edits without visual verification are not completed visually verified implementation rounds.

Keep a progress ledger in a file when possible. Otherwise include a compact ledger in the conversation so it can be copied into another chat. Track requested rounds, revision or artifact identities, review mode, reviewer count, completed changes and checks, evidence, and pending steps. Resume without repeating completed work or launching duplicate reviewers.

## Deliverables and authorization

Report what changed and why, available before-and-after evidence, each reviewer's scores or clearly labeled self-review scores, remaining findings, and verification limits. Include reproduction steps and observed outcomes for behavioral fixes where tested.

State completed implementation rounds, review-only passes, and any incomplete rounds separately. Distinguish implemented changes from recommendations and tested behavior from assumptions. Do not claim that a plan, mockup, or generated screenshot proves the running application changed.

Leave edits or patches ready for review. This workflow alone does not authorize publishing, pushing, opening a PR, installing, or releasing. Follow any such authorization already explicitly given by the user; do not ask for it again merely because this skill was loaded.
