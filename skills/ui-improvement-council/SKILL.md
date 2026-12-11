---
name: ui-improvement-council
description: Run repeated UI review and improvement with a fixed eight-category rubric. Use for council-driven UI refinement of source code, running apps, or supplied screenshots. Defaults to three rounds and adapts to available reviewers and tools.
---

# UI improvement council

Follow the steps below for the target named by the user or established by the current project. Default to three implementation-and-review rounds; honor user overrides. Reviewing the baseline does not count as a round. Requests to edit or explain this skill do not execute it.

Use the current host's tools and permissions. This file also works as pasted instructions; installation, a particular provider, and Git are optional.

## 1. Establish the execution contract

Inspect the supplied material and available capabilities. State the target, scope, requested rounds, editing access, visual evidence, and reviewer mode in a short progress update. Then proceed. Ask only for missing information required for the next dependent step.

| Available material and access | Work to perform | Completion limit |
| --- | --- | --- |
| Editable app and runtime | Implement, render, exercise, and review changes | Complete verified rounds when all evidence exists |
| Source with no runtime or rendering | Make supported source changes or return a patch; run available checks | Visual scores and visual completion remain unverified |
| Screenshots or a viewable design | Score visible states and give concrete revisions; edit the design if authorized and supported | Recommendations are not implementation; a design revision does not verify app behavior |
| No relevant source or viewable UI | Ask for the target URL, files, or screenshots | No fabricated baseline or scores |

A missing optional tool does not block useful work in another mode. Once available work is exhausted, report the specific missing evidence or access. Do not repeatedly rescore the same artifact to fill the requested count.

Select reviewers separately from execution access:

- Prefer three independent vision-capable sessions when delegation is available and allowed. Different model families are useful but not required. Run sequentially if concurrency is limited.
- Use one independent reviewer if that is all the host provides. Report the count.
- With no delegation, perform one clearly labeled self-review per round. It is neither blind nor independent consensus.
- Use real external ballots supplied by the user without inventing missing reviews.

Honor explicitly required models or council sizes. If they are unavailable, ask before substituting. Otherwise choose available reviewers without requiring catalogs, new subscriptions, or service configuration. Use existing authorized access; do not change billing. Record any reviewer-mode changes between rounds.

Done when the execution and review modes are known, or the concrete prerequisite is identified.

## 2. Establish the baseline

Preserve unrelated work and real user data. Use sample fixtures. Use a branch or isolated checkout when available and useful; otherwise make narrow edits in the authorized workspace or return a patch. Honor the user's selected base.

Inventory in-scope screens and states with stable names. Include relevant menus, dialogs, empty, populated, loading, disabled, and error states. Capture supported themes and sizes where possible, recording the revision, viewport, and fixture state. With supplied images, mark unknown context as unknown.

Derive behavioral checks from the actual product and changes: main task, navigation, keyboard access, validation, feedback, recovery, and persistence where applicable. Keep these separate from visual scores.

Review the baseline using the rubric and review protocol below. Without viewable evidence, mark visual scoring unverified and proceed only with source-supported work.

Done when the inventory, baseline evidence or explicit gaps, and initial findings are recorded.

## Rubric and review protocol

Score each screen and state separately from 0 to 10 using exactly:

1. Typography
2. Hierarchy
3. Spacing & density
4. Color & contrast
5. Iconography
6. Consistency & polish
7. Clarity
8. Overall

Overall is its own judgment, not an average. Preserve these names and order. Do not introduce weights, replacement categories, or numeric score anchors. Use unverified instead of a number when evidence is insufficient. Use not applicable with a reason when the category has no relevant element, such as Iconography in an intentionally text-only UI. Keep that category in the ballot, exclude it from numeric aggregation, and do not add decorative elements merely to obtain a score.

Give independent reviewers fresh contexts with the same viewable evidence and rubric. They are read-only and do not spawn further agents. Withhold round numbers, targets, earlier scores, and other ballots. Use neutral labels and varied order for version comparisons. The implementation session does not vote in independent mode. In self-review mode, acknowledge that earlier context remains visible.

Verify image access through a quoted visible label and specific visual detail per screen, or two details for text-free components. A path alone is not image access. Repair delivery through supported tools or mark evidence unverified. Require a brief reason and evidence for every score and concrete next changes.

Preserve individual ballots and disagreements. For multiple reviewers, calculate category medians per state and report the actual reviewer count. For one reviewer, report that reviewer's score. Treat missing required ballots as incomplete, never as a zero or a carried-forward review.

The default workflow target is Overall of at least 9/10 for every required state, using the median with multiple reviewers. Honor user overrides. Keep the target out of independent briefs. High scores cannot close functional failures or evidence gaps.

Provenance: these categories were recovered from a user-provided prompt attributed to Theo Browne's video. The original attachment and full video category list have not been independently verified. The likely source is [Agents Sucked At UI, Until Today](https://www.youtube.com/watch?v=xq0eB8vxeqk). Disclose this limit briefly. Source recovery is not a prerequisite. If supplied primary evidence conflicts with the saved rubric, resolve the discrepancy with the user. The surrounding workflow is not claimed as Theo's exact instructions.

## 3. Improve and review

For each requested round:

1. Select concrete findings from the preceding review.
2. Implement supported changes or, when editing is unavailable, provide an actionable patch or revision list.
3. Run relevant available build, test, and interaction checks.
4. Capture the changed UI or obtain updated evidence.
5. Review that revised result using the selected mode and unchanged rubric.
6. Record changes, scores, checks, regressions, disagreements, and pending work.

Recheck states affected by shared-component changes. Preserve behavior, data, and preferences unless their change was requested. Revise or revert regressions and review the retained result. Finish with coverage of the entire in-scope inventory.

A verified implementation round requires an actual implemented revision, viewable post-change evidence, its review, and recorded behavioral check results or specific gaps. Report behavioral gaps even when visual review is complete. A design-only revision must be labeled as such. Source changes without rendering are implemented but visually unverified. Proposed patches and recommendations are not implemented changes.

Continue to the requested count even if the target score is reached, provided justified improvements remain. Stop at that count. If remaining work needs unavailable access or no supported improvement remains, report the actual progress and the reason. Never manufacture edits or reviews to claim completion.

## 4. Record and hand off

Keep a ledger in a file, or in the conversation when filesystem access is unavailable. Record the requested count, revision or artifact identities, review mode, reviewer count, changes, evidence, checks, and next step. Resume from it without repeating completed work or launching duplicate reviewers.

Report before-and-after evidence, changes and reasons, individual scores and applicable medians, remaining findings, and verification limits. For tested behavioral fixes, provide reproduction steps and observed outcomes.

Separate verified implementation rounds, visually unverified source revisions, design-only revisions, proposed changes, and review-only passes. Do not count one revision under multiple statuses to inflate progress.

Leave edits or patches ready for review. This skill alone does not authorize pushes, PRs, publishing, installation, or release. Honor explicit authorization already supplied by the user without asking for it again.
