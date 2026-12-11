# Agent skills

Reusable agent skills maintained by Divyang Chauhan. Each skill lives in its own folder under `skills/` with a `SKILL.md` entrypoint.

## Available skills

| Skill | Purpose |
| --- | --- |
| [shruti-ui-council](skills/shruti-ui-council/SKILL.md) | Twenty Shruti UI improvement rounds with five independent visual reviewers, runtime checks, and recorded evidence. |

## Start the Shruti workflow in a new chat

Open the Shruti project and paste this prompt:

```text
Read and follow the complete skill at:
https://github.com/divyangchauhan/agent-skills/blob/main/skills/shruti-ui-council/SKILL.md

Run its 20-round UI improvement workflow on Shruti in an isolated worktree. Use the five specified subscription reviewers: Antigravity Neon, Opus 5.5, and Sonnet, plus OpenAI GPT-6.1 Sol and GPT-6.1 Astra. Resolve model identifiers before implementation and ask me only if a requested model is unavailable or ambiguous.

Preserve the skill's exact eight scoring categories and disclose its source-verification limitation. Complete the baseline review and then 20 implementation-and-review rounds, with actual app captures and interaction evidence. Keep a durable progress ledger so work can resume across turns.

Leave the result ready for review. Do not push, open a PR, install, or release unless I separately ask.
```

The linked `SKILL.md` contains the full prompt. If an agent cannot fetch GitHub files, attach that file or paste its contents into the chat.

To install locally in Codex, copy the `skills/shruti-ui-council` folder into your Codex skills directory, usually `~/.codex/skills/`. Then invoke `$shruti-ui-council` from the Shruti project.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with `name` and `description` YAML frontmatter. Keep instructions specific to that workflow. Add supporting files only when the skill needs them, link them from its entrypoint, and add the skill to the table above.

## Attribution

The first skill preserves categories from an earlier user-supplied Shruti prompt attributed to a Theo Browne video. Its provenance note distinguishes the recovered prompt from independently verified video content. The workflow is not an official Theo Browne skill.
