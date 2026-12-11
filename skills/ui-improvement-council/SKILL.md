---
name: ui-improvement-council
description: Improve an application's UI through independent visual reviews from a five-model council, using a fixed eight-category rubric. Use when asked for a council-driven UI improvement loop. Defaults to three implementation-and-review rounds, with a user-overridable count.
---

# UI improvement council

Run the target application, obtain independent council reviews, implement improvements, and repeat. Default to three complete implementation-and-review rounds. Use the user's requested count when supplied. A baseline review is separate and does not count as an implementation round.

Invoking this workflow authorizes reviewer subagents. A request to edit or explain the skill does not start the workflow. Use the application named by the user or established by the current project. Ask only when the target is ambiguous.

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

Overall is a separate judgment, not an arithmetic average. Keep functional checks separate from the eight scores. Do not add weights, replacement categories, or agent-written numeric score anchors.

These categories were recovered from the user's earlier UI review prompt, following an attachment the user described as the rubric from Theo Browne's video. The attachment was not recovered, and the complete category list has not been independently verified against the video. The likely video is [Agents Sucked At UI, Until Today](https://www.youtube.com/watch?v=xq0eB8vxeqk).

Preserve the recovered categories. Describe them as the user's saved rubric unless primary evidence verifies the attribution. If the original screenshot or video frames are available, compare the wording and report any discrepancy before running reviews. If unavailable, disclose the limitation and continue with the saved rubric. The council selection, round count, runtime checks, and aggregation rules below are workflow requirements, not claims about Theo's exact instructions.

## Council and access

Use these five independent reviewers in every review round:

| Requested model | Connection |
| --- | --- |
| Neon | User's Antigravity subscription |
| Opus 5.5 | User's Antigravity subscription |
| Sonnet | User's Antigravity subscription |
| GPT-6.1 Sol | User's OpenAI subscription |
| GPT-6.1 Astra | User's OpenAI subscription |

Inspect the environment's provider catalogs before implementation. Resolve each requested name to its exact provider and model identifier. Report the selected Sonnet version. Catalog presence alone does not prove successful execution or image access.

If a model is missing or ambiguous, ask the user to resolve that choice. Do not silently substitute a model, provider, or smaller council. Honor an explicit user override. Use subscription connections, not separately billed API access. If rate limits block reviews, save progress and identify the outstanding reviewers.

Use the current implementation agent unless the user selects another. Name it and all reviewers. The implementation session does not vote. A separate reviewer session may use the same model as the implementer, but receives only the review brief and evidence.

Follow the host environment's delegation tools and lifecycle rules. Each reviewer is read-only and works in a fresh, independent context. Each new review or recheck is a new reviewer task. Reviewers must not spawn further agents. Respect concurrency limits while completing all five ballots.

## Scope and baseline

Record the target application, requested round count, in-scope screens, and base revision. Follow the user's branch choice. Otherwise inspect the repository and its current default branch before selecting a base. Use a clean isolated worktree or equivalent checkout and preserve existing work. Follow the host's worktree mechanism when required.

Build and run the actual application. Inventory in-scope screens, shared components, and states with stable identifiers. Include menus, dialogs, and empty, populated, loading, disabled, and error states where they exist. For an app-wide request, cover the whole application. For a narrow request, cover the specified area and components affected by its changes.

Use isolated sample data and preferences. Protect real user records, credentials, clipboard contents, and settings. Give reviewers captures made with sample data.

Capture supported themes and relevant compact and normal sizes. Record viewport or window dimensions, display scale, revision identity, and fixture state. Check additional supported sizes or scales where available. Mark unavailable states explicitly.

Derive a short interaction checklist from the product's actual workflows. Exercise the main task, navigation, keyboard operation, validation, feedback, recovery, and persistence where relevant. Include domain-specific risks such as lost input, duplicate submission, focus theft, or incorrect financial actions when the product exposes them. These checks are functional evidence, not additional rubric categories.

Use ordered screenshots or short recordings for transitions. Measure bounds when controls move unexpectedly. Verify behavior through actual interaction and appropriate tests. Label simulated inputs and mocked states. A screenshot alone does not prove that an operation succeeded.

Have all five reviewers score the baseline before implementation.

## Independent visual review

Give reviewers the same evidence and rubric. Hide the target score, round number, previous scores, and other reviewers' comments. When comparing versions, randomize their order and use neutral labels. Keep the label mapping outside reviewer context.

Deliver actual image pixels for every assigned screen and state, including ordered transition frames. A path alone is not proof that an image was seen. Require a quoted visible label and a specific visual detail for each group. For text-free components, require two visible details. Repair image delivery before counting the review.

Score each screen and state separately using all eight categories. Require evidence and a reason for every score, plus concrete findings the implementer can act on. Mark unsupported judgments as unverified with an explanation. Do not turn unverified judgments into numeric scores.

Preserve individual ballots and disagreements. Calculate the median for each category across the complete council for each screen and state. An incomplete council is provisional and cannot complete a round. Report group results without hiding weak states behind an average.

The default quality target is median Overall of at least 9/10 for each screen and state. Honor a user-specified target. Keep the target private from reviewers. A group reaches it only when all required states reach it and none remains unverified. Scores do not override functional failures.

## Improvement rounds

Complete the requested number of rounds, defaulting to three. Reaching the quality target does not end the process early. Stop at the requested count and report remaining weaknesses rather than starting unrequested rounds.

Each complete round includes:

1. Select concrete issues supported by the preceding review.
2. Implement improvements with a traceable diff.
3. Build and run the revised application.
4. Repeat affected interactions and relevant regression checks.
5. Recapture matching screens and states.
6. Obtain fresh independent reviews from all five council members, or the council explicitly overridden by the user.
7. Record scores, evidence, changes, regressions, disagreements, and unresolved issues.

Recheck every screen affected by shared-component changes. Record which states were recaptured and reviewed in each round. Never label carried-forward scores as fresh reviews. Complete a full in-scope inventory review after the final revision.

Preserve product behavior, stored data, and user preferences unless the requested improvement explicitly changes them. Keep changes that improve the app. Revert or revise regressions and review the actual retained result.

Do not manufacture cosmetic changes to fill a round. If no evidence-supported improvement remains, inspect unresolved findings and uncovered states. If none is justified, document a review-only pass and explain the stall to the user. Do not count it as an implementation round or claim the requested count is complete.

Maintain a durable round ledger in the checkout. Record the target, requested count, base and revision identities, completed steps, reviewer task identifiers, evidence paths, and pending work. Resume from that ledger without launching duplicate reviewers.

## Deliverables and boundary

Provide baseline and final captures, meaningful intermediate changes, and interaction evidence. Include each reviewer's eight scores for every reviewed screen, state, and round, final medians, disagreements, regressions, and unresolved findings.

For behavioral fixes, give the original reproduction steps and the observed result after repeating them on the revised build. Report the base revision, final revision or working-tree state, build and test results, and unverified behavior.

State the exact count of completed implementation-and-review rounds and review-only passes. Explain incomplete council reviews or other interruptions. Do not claim execution based on a plan or generated evidence.

Leave changes ready for review in the isolated checkout. A push, PR, installation, or release requires a separate user instruction. Invoking this workflow alone does not authorize those actions.
