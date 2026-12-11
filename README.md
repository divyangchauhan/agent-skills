# Agent skills

Reusable agent skills maintained by Divyang Chauhan. Each skill lives in its own folder under `skills/` with a `SKILL.md` entrypoint.

## Available skills

| Skill | Purpose |
| --- | --- |
| [ui-improvement-council](skills/ui-improvement-council/SKILL.md) | Improve an app through five independent visual reviews per round. Defaults to three rounds; users can override the count. |

## Use in a new chat

Open the target application's project and paste:

```text
Read and follow the complete skill at:
https://github.com/divyangchauhan/agent-skills/blob/main/skills/ui-improvement-council/SKILL.md

Run this UI improvement council on the application in the current project. Use the default three rounds and the five specified subscription reviewers. Preserve the exact eight-category rubric. Build and run the actual app, implement improvements, and retain the review and interaction evidence. Leave changes ready for review in an isolated checkout.
```

To run 20 rounds on Shruti instead:

```text
Read and follow the complete skill at:
https://github.com/divyangchauhan/agent-skills/blob/main/skills/ui-improvement-council/SKILL.md

Run this workflow on Shruti for 20 complete implementation-and-review rounds, overriding the three-round default. Cover the whole app, including the floating microphone bar, dictation and foreground insertion, Settings, shortcut capture, tray controls, and other screens present in the build.

Use Antigravity Neon, Opus 5.5, and Sonnet, plus OpenAI GPT-6.1 Sol and GPT-6.1 Astra, through my subscriptions. Resolve model identifiers before implementation and ask me if a requested model is unavailable or ambiguous.

Preserve the exact eight-category rubric and disclose its source-verification limitation. Capture the baseline, run the actual app, verify interactions, and keep a durable round ledger. Protect my real data and settings. Leave changes ready for review in an isolated worktree. Do not push, open a PR, install, or release unless I separately ask.
```

The linked `SKILL.md` contains the full workflow. If an agent cannot fetch GitHub files, attach that file or paste its contents into the chat.

To install locally in Codex, copy `skills/ui-improvement-council` into the Codex skills directory, usually `~/.codex/skills/`. Invoke `$ui-improvement-council` from the target project and specify a round count if different from three.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with `name` and `description` YAML frontmatter. Keep instructions specific to that workflow. Add supporting files only when needed, link them from the entrypoint, and add the skill to the table above.

## Attribution

The council skill preserves categories from an earlier user-supplied prompt attributed to a Theo Browne video. Its provenance note distinguishes the recovered prompt from independently verified video content. This is not an official Theo Browne skill.
