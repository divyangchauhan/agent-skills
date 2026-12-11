---
name: shruti-ui-council
description: Run a 20-round UI improvement process for the Shruti Windows dictation app, with five independent visual reviewers and the eight scoring categories preserved from the user's earlier review prompt. Use when asked to run this council workflow, not for an ordinary UI edit.
---

# Shruti UI improvement council

Build and run Shruti, improve its UI through 20 complete implementation-and-review rounds, and retain evidence from each round. This skill authorizes independent reviewer subagents when invoked to execute the workflow. A request to edit or explain the skill does not start the workflow.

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

These categories were recovered from the user's November 26, 2026 Shruti prompt. In an earlier conversation, the user supplied an attachment described as the rubric from Theo Browne's video. The attachment was not recovered, and the complete category list has not been independently verified against the video. The likely video is [Agents Sucked At UI, Until Today](https://www.youtube.com/watch?v=xq0eB8vxeqk).

Preserve the recovered categories. Describe them as the user's saved rubric unless primary evidence verifies the attribution. If the original screenshot or video frames are available, compare the wording and report any discrepancy before running reviews. If unavailable, disclose the limitation and continue with this saved rubric. The Shruti checks, reviewer selection, 20 rounds, and aggregation rules below are the user's workflow requirements, not claims about Theo's exact instructions.

## Council and access

Use these five independent reviewers in every review round:

| Requested model | Connection |
| --- | --- |
| Neon | User's Antigravity subscription |
| Opus 5.5 | User's Antigravity subscription |
| Sonnet | User's Antigravity subscription |
| GPT-6.1 Sol | User's OpenAI subscription |
| GPT-6.1 Astra | User's OpenAI subscription |

Inspect the environment's provider catalogs before starting implementation. Resolve each requested name to its exact provider and model identifier. Report the selected Sonnet version. Catalog presence alone does not prove successful model execution or image access.

If a requested model is missing or ambiguous, ask the user to resolve that specific choice. Do not silently substitute a model, provider, or a smaller council. Use subscription connections, not separately billed API access. Save progress if rate limits block reviews, and identify the outstanding reviewers.

Use the current implementation agent unless the user selects another. Name it and all reviewers. The implementation session does not vote. A separate reviewer session may use the same model as the implementer, but receives only the review brief and evidence.

Follow the host environment's delegation tools and lifecycle rules. Each reviewer is read-only and works in a fresh, independent context. Each new review or recheck is a new reviewer task. Reviewers must not spawn further agents. Respect concurrency limits while completing all five ballots.

## Starting point

Fetch origin/main, release branches, and tags. Identify the latest shipped version and compare its commit with origin/main. Inspect relevant newer floating-bar sizing, focus, and fullscreen fixes in the workspace.

Record the exact base SHA and explain the choice. Use a clean, isolated worktree and preserve existing work. Report any relevant fix absent from the chosen base. Use the host's worktree mechanism when required.

## Inventory and baseline

Inventory every screen and shared component in the running build. Give screens, components, and states stable identifiers. Cover the main window, floating microphone bar, tray menu, Settings, shortcut capture, and any History, Dictionary, Insights, onboarding, microphone, or model-management views present in the chosen build.

Include menus, dialogs, and empty, populated, loading, disabled, and error states wherever they exist. Mark unavailable states explicitly rather than inventing them.

Use isolated sample settings, transcripts, and dictionary entries. Protect the user's real history, recordings, clipboard contents, and preferences. Give reviewers only captures made with sample data.

Capture every supported theme at compact and normal window sizes. Record window dimensions, Windows display scale, build identity, and fixture state so captures can be repeated. Check another display scale where available without changing the user's preferences unnecessarily.

Capture the floating bar at its actual on-screen size and position, with enough surrounding context to judge what it covers.

Have all five reviewers score the baseline before implementation. The baseline does not count as one of the 20 rounds.

## Interaction checks

1. Put the caret between two words in a sample editor. Use the configured dictation shortcut, speak or supply a known sample, and finish recording. Capture idle, listening, processing, and completion in sequence. Verify that text lands at the original caret exactly once and typing can continue there.
2. Check whether the floating bar changes size unexpectedly, takes focus, covers controls, or dismisses too early. Repeat dictation through the floating bar and tray where supported. Exercise cancel, empty audio, and clipboard fallback where reproducible.
3. Show and hide the bar, switch foreground apps, and open and close Settings. Check fullscreen behavior. Distinguish a fullscreen test window from an actual fullscreen game and report which was exercised.
4. Open Settings from the tray. Capture a shortcut, cancel, and confirm the old trigger still works. Save a different shortcut, reopen Settings, and verify both its displayed value and actual trigger. Close and reopen the main window to verify saved preferences.
5. Resize dialogs and inspect keyboard focus, clipping, and layout movement. Keep Save and Cancel stationary in compact editors and verify their bounds while suggestions or validation messages appear.
6. Exercise available transcript actions with empty history, short text, and long text. Check search, copy, deletion, wrapping, and selection feedback where supported. Verify Dictionary edits persist. Check Insights with empty and populated sample data.

Use ordered screenshots or short recordings for transitions. Measure bounds when controls move. Verify focus, insertion, shortcuts, and persistence through actual interaction. Label simulated audio or model states separately from physical microphone tests. A screenshot is not proof of functional behavior.

## Independent visual review

Give all five reviewers the same image evidence and rubric. Hide the target score, round number, previous scores, and other reviewers' comments. When comparing versions, randomize their order and use neutral labels. Keep the mapping outside reviewer context.

Deliver actual image pixels for every assigned screen and state, including ordered transition frames. A path alone is not proof that an image was seen. Require a quoted visible label and a specific visual detail for each group. For text-free components, require two visible details. Repair image delivery before counting the review.

Score each screen and state separately using all eight categories. Require evidence and a reason for every score. Use unverified with an explanation when evidence cannot support a judgment. Do not convert unverified into a numeric score.

Preserve each reviewer's complete ballot and disagreements. Calculate the median of each category across all five reviewers for each screen and state. An incomplete set is provisional and cannot complete a round. Report group results without hiding weak states behind an average. A group reaches the Overall target only when all its verified states reach it and no required state remains unverified.

## Twenty-round process

Complete implementation-and-review rounds 1 through 20. Scores of 9 or 10 do not end the process early. Stop after round 20 and report remaining weaknesses rather than starting an unrequested round 21.

Each complete round includes:

1. Select concrete issues supported by the preceding review.
2. Implement improvements with a traceable diff.
3. Build and run the revised app.
4. Repeat affected interactions and relevant regression checks.
5. Recapture matching screens and states.
6. Obtain fresh independent reviews from all five council members.
7. Record all eight scores, evidence, changes, regressions, disagreements, and unresolved issues.

Recheck every screen affected by shared-component changes. Keep an inventory of which states were recaptured and reviewed in each round. Never label carried-forward scores as fresh reviews. Complete a full inventory review after the final revision.

Preserve dictation behavior, local data, saved settings, shortcut semantics, and foreground text insertion. Keep changes that improve the app. Revert or revise regressions and review the actual retained result.

Do not manufacture cosmetic changes to fill a round. If there is no evidence-supported improvement, inspect the remaining inventory and unresolved findings. If none is justified, document a review-only pass and explain the stall to the user. Do not count it as an implementation round or claim all 20 rounds are complete.

Keep a durable round ledger in the worktree. Record the base and revision identities, completed steps, reviewer task identifiers, evidence paths, and pending work. Resume interrupted work from that ledger without launching duplicate reviewers.

The retained target is a median reviewer Overall of at least 9/10 for every screen and component group. Calculate each screen and state separately. A repeatable focus, sizing, insertion, or persistence failure remains open regardless of visual scores. Report everything that could not be rendered, exercised, or independently reviewed as unverified.

## Deliverables and boundary

Provide baseline and final captures, meaningful intermediate changes, and a dictation sequence from trigger through insertion. Include each reviewer's eight scores for every reviewed screen, state, and round, final medians, disagreements, regressions, and unresolved findings.

For interaction fixes, give the original reproduction steps and the observed result when repeated after the fix. Report the base commit, final commit or working-tree state, build and test results, physical microphone coverage, fullscreen coverage, and unverified behavior.

State the exact count of completed implementation-and-review rounds and review-only passes. Explain any interruption or incomplete council. Do not claim execution based on a plan or generated evidence.

Leave changes ready for review in the isolated worktree. A push, PR, installation, or release requires a separate user instruction. Invoking this workflow alone does not authorize those actions.
