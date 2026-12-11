# Agent skills

Reusable agent skills maintained by Divyang Chauhan. Each skill has its own folder under `skills/` and a `SKILL.md` entrypoint.

## Available skills

| Skill | Purpose |
| --- | --- |
| [ui-improvement-council](skills/ui-improvement-council/SKILL.md) | Review and improve any UI using eight fixed categories. Defaults to three rounds and available reviewers, with an honest self-review fallback. |

## Use in any agent chat

Attach or paste [SKILL.md](skills/ui-improvement-council/SKILL.md), or ask the agent to read its raw URL if it has web access:

```text
Read and follow:
https://raw.githubusercontent.com/divyangchauhan/agent-skills/main/skills/ui-improvement-council/SKILL.md

Apply this workflow to the application in this project for three rounds. Use the reviewers and tools available in this environment. If delegation is unavailable, use clearly labeled self-review. Preserve the eight rubric categories. Implement changes where you have editing access and report verification limits honestly.
```

The skill needs no particular provider, model, operating system, terminal, browser tool, or Git workflow. It can work with source code, a running UI, editable design artifacts, or supplied screenshots. A chat without editing or runtime access can provide reviews and proposed revisions, but cannot complete verified implementation rounds on its own.

To override the count or scope, append instructions such as:

```text
Use 20 rounds instead of three. The target is Shruti. Cover the whole app, including dictation, foreground insertion, the floating microphone bar, Settings, shortcut capture, and tray controls. Protect my real data and settings.
```

## Optional preferred council

When the environment supports these subscriptions and model names, you can request:

```text
Prefer Antigravity Neon, Opus 5.5, and Sonnet, plus OpenAI GPT-6.1 Sol and GPT-6 Astra. Resolve their actual identifiers using the available host tools. If unavailable, use available reviewers and disclose the change. Do not enable paid services or change billing.
```

For a strict council, replace the fallback sentence with: "If a requested reviewer is unavailable, ask me before substituting." These model names are preferences, not portable dependencies or a guarantee of availability.

## Install as a skill

Copy `skills/ui-improvement-council` into the skill directory supported by your agent. For Codex, this is usually `~/.codex/skills/`. Where supported, invoke `$ui-improvement-council`. If your host does not support skills, attach or paste `SKILL.md` as ordinary instructions.

## Validation

See the [UI council execution trials](validation/ui-improvement-council.md) for tested behaviors, the correction they exposed, and remaining limits.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with `name` and `description` YAML frontmatter. Add supporting files only when needed and link them from the entrypoint. Add the skill to the table above.

## Attribution

The council skill preserves categories from an earlier user-supplied prompt attributed to a Theo Browne video. Its provenance note distinguishes the recovered prompt from independently verified video content. This is not an official Theo Browne skill.
